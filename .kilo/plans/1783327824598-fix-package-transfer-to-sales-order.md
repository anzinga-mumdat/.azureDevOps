# Fix: Packmittel werden nicht an Sales Order übertragen

## Problem-Analyse

Beim Beenden eines Arbeitsgangs mit Packmitteln werden die Packmittel nicht an die Sales Order/Sales Line übertragen.

### Ursache

Das Problem liegt in der Prozedur `TransferProdOrderReservToItemLedgerEntry` in `PackagePDASubscribers.Codeunit.al` (Zeile 191-236).

**Problematischer Code (Zeile 201-206):**
```al
if not ProdOrderLine.Get(
    ProdOrderLine.Status::Released,
    ItemLedgerEntry."Order No.",
    ItemLedgerEntry."Order Line No.")
then
    exit;
```

**Das Problem:**
1. Der Event `OnBeforeAssignPackageReservedSalesOrder` wird gefeuert, **nachdem** der Fertigungsauftrag automatisch auf `Finished` gesetzt wurde
2. Die Prozedur sucht nach einer Prod Order Line mit Status `Released`
3. Da der FA bereits `Finished` ist, wird die Prod Order Line nicht gefunden
4. Die Prozedur macht ein frühzeitiges `exit`
5. Die Reservierung wird nicht von der Prod Order Line auf den Item Ledger Entry übertragen
6. `AssignPackageReservedSalesOrder` (im al-packmittel Modul) kann keine Verbindung zur Sales Line herstellen
7. **Ergebnis:** Die Packmittel werden nicht zur Sales Order übertragen

### Beweis

Der Flow ist:
1. Output wird gepostet → Item Ledger Entry wird erstellt
2. FA wird automatisch auf `Finished` gesetzt (bei vollständiger Buchung)
3. `PostPackageLines` wird aufgerufen
4. `OnBeforeAssignPackageReservedSalesOrder` Event wird gefeuert
5. `TransferProdOrderReservToItemLedgerEntry` wird aufgerufen
6. **Hier scheitert es:** `ProdOrderLine.Get(Status::Released, ...)` findet nichts

---

## Lösung

Die Prozedur `TransferProdOrderReservToItemLedgerEntry` muss so angepasst werden, dass sie auch `Finished` Fertigungsaufträge findet.

### Änderung in `PackagePDASubscribers.Codeunit.al`

**Datei:** `app/src/codeunit/PackagePDASubscribers.Codeunit.al`

**Ersetze Zeile 191-218:**

**Vorher:**
```al
local procedure TransferProdOrderReservToItemLedgerEntry(ItemLedgerEntry: Record "Item Ledger Entry")
var
    ProdOrderLine: Record "Prod. Order Line";
    OldReservEntry: Record "Reservation Entry";
    CreateReservEntry: Codeunit "Create Reserv. Entry";
    TransferQty: Decimal;
begin
    if ItemLedgerEntry."Order Type" <> ItemLedgerEntry."Order Type"::Production then
        exit;

    if not ProdOrderLine.Get(
        ProdOrderLine.Status::Released,
        ItemLedgerEntry."Order No.",
        ItemLedgerEntry."Order Line No.")
    then
        exit;

    OldReservEntry.SetCurrentKey(
        "Source ID", "Source Ref. No.", "Source Type", "Source Subtype",
        "Source Batch Name", "Source Prod. Order Line");
    OldReservEntry.SetRange("Source Type", Database::"Prod. Order Line");
    OldReservEntry.SetRange("Source Subtype", ProdOrderLine.Status.AsInteger());
    OldReservEntry.SetRange("Source ID", ProdOrderLine."Prod. Order No.");
    OldReservEntry.SetRange("Source Prod. Order Line", ProdOrderLine."Line No.");
    OldReservEntry.SetRange("Reservation Status", OldReservEntry."Reservation Status"::Reservation);
    OldReservEntry.LockTable();
    if not OldReservEntry.FindSet() then
        exit;

    TransferQty := Abs(ItemLedgerEntry.Quantity);
```

**Nachher:**
```al
local procedure TransferProdOrderReservToItemLedgerEntry(ItemLedgerEntry: Record "Item Ledger Entry")
var
    ProdOrderLine: Record "Prod. Order Line";
    OldReservEntry: Record "Reservation Entry";
    CreateReservEntry: Codeunit "Create Reserv. Entry";
    TransferQty: Decimal;
    ProdOrderStatus: Enum "Production Order Status";
begin
    if ItemLedgerEntry."Order Type" <> ItemLedgerEntry."Order Type"::Production then
        exit;

    // Try to find the Prod Order Line - it might still be Released or already Finished
    // (the FA is automatically finished after posting the last output in some configurations)
    ProdOrderStatus := ProdOrderStatus::Released;
    if not ProdOrderLine.Get(
        ProdOrderStatus,
        ItemLedgerEntry."Order No.",
        ItemLedgerEntry."Order Line No.")
    then begin
        // FA might already be Finished - try that status
        ProdOrderStatus := ProdOrderStatus::Finished;
        if not ProdOrderLine.Get(
            ProdOrderStatus,
            ItemLedgerEntry."Order No.",
            ItemLedgerEntry."Order Line No.")
        then
            exit;
    end;

    // Look for reservations on BOTH Released and Finished status, as the
    // reservation entries might not have been updated yet or might be on either status
    OldReservEntry.SetCurrentKey(
        "Source ID", "Source Ref. No.", "Source Type", "Source Subtype",
        "Source Batch Name", "Source Prod. Order Line");
    OldReservEntry.SetRange("Source Type", Database::"Prod. Order Line");
    OldReservEntry.SetFilter("Source Subtype", '%1|%2',
        "Production Order Status"::Released.AsInteger(),
        "Production Order Status"::Finished.AsInteger());
    OldReservEntry.SetRange("Source ID", ProdOrderLine."Prod. Order No.");
    OldReservEntry.SetRange("Source Prod. Order Line", ProdOrderLine."Line No.");
    OldReservEntry.SetRange("Reservation Status", OldReservEntry."Reservation Status"::Reservation);
    OldReservEntry.LockTable();
    if not OldReservEntry.FindSet() then
        exit;

    TransferQty := Abs(ItemLedgerEntry.Quantity);
```

### Zusammenfassung der Änderungen

1. **Variable hinzugefügt:** `ProdOrderStatus: Enum "Production Order Status"` für klarere Statusbehandlung
2. **Fallback für Finished FA:** Wenn die Prod Order Line mit `Released` nicht gefunden wird, wird mit `Finished` versucht
3. **Reservierungsfilter erweitert:** Der Filter auf `OldReservEntry."Source Subtype"` wurde von einem festen Wert auf einen Filter mit BEIDEN Status (`Released` und `Finished`) geändert

---

## Validierung

Nach der Implementierung testen:

1. **Test-Szenario erstellen:**
   - Verkaufsauftrag mit Make-to-Order Artikel erstellen
   - Fertigungsauftrag wird automatisch erstellt (mit Reservierung)
   - Im PDA Terminal den Verpackungs-Arbeitsgang durchführen
   - Packmittel erstellen und Artikel einpacken
   - "Verpackung buchen" klicken

2. **Erwartetes Ergebnis:**
   - Packmittel erscheinen auf der Sales Order Line
   - Package Ledger Entries werden erstellt
   - Die Reservierungsverbindung zwischen ILE und Sales Line ist vorhanden

3. **Debugging falls nötig:**
   - Prüfe `Reservation Entry` Tabelle für `Source Type = 32 (Prod. Order Line)`
   - Prüfe ob nach dem Posting Reservierungen auf `Source Type = 21 (Sales Line)` existieren
   - Prüfe Package Ledger Entries für die erstellten Packmittel

---

## Risiken

| Risiko | Auswirkung | Mitigation |
|--------|------------|------------|
| Reservierung existiert nicht | Packmittel werden nicht übertragen | Nur bei Make-to-Order relevant; manuell erstellte FAs haben keine Reservierung |
| Timing noch falsch | Transfer funktioniert immer noch nicht | Weitere Analyse der Event-Reihenfolge notwendig |
