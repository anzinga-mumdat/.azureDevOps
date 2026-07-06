# Fix: MachineCenterNo Parameter zu OpenView hinzufügen

## Problem

Das Interface `"MuM PD PDA View Handler"` wurde um einen neuen Parameter `MachineCenterNo` erweitert. Die Implementierung im Package PDA Modul muss entsprechend angepasst werden.

## Betroffene Dateien

### 1. `app/src/codeunit/PackageViewHandler.Codeunit.al`

**Zeile 10 - Signatur von `OpenView` anpassen:**

**Vorher:**
```al
procedure OpenView(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20]): Boolean
```

**Nachher:**
```al
procedure OpenView(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20]; MachineCenterNo: Code[20]): Boolean
```

**Zeile 14 - Aufruf von `SetContext` anpassen:**

**Vorher:**
```al
PackageTerminal.SetContext(EmployeeNo, ProdOrderNo, ProdOrderLineNo, RoutingRefNo, OperationNo, WorkCenterNo);
```

**Nachher:**
```al
PackageTerminal.SetContext(EmployeeNo, ProdOrderNo, ProdOrderLineNo, RoutingRefNo, OperationNo, WorkCenterNo, MachineCenterNo);
```

---

### 2. `app/src/page/PackagePDATerminal.Page.al`

**Zeile 197 - Neue Variable hinzufügen:**

Nach `CurrentWorkCenterNo: Code[20];` (Zeile 197) hinzufügen:
```al
CurrentMachineCenterNo: Code[20];
```

**Zeile 205-212 - Signatur und Body von `SetContext` anpassen:**

**Vorher:**
```al
procedure SetContext(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20])
begin
    CurrentEmployeeNo := EmployeeNo;
    CurrentProdOrderNo := ProdOrderNo;
    CurrentProdOrderLineNo := ProdOrderLineNo;
    CurrentRoutingRefNo := RoutingRefNo;
    CurrentOperationNo := OperationNo;
    CurrentWorkCenterNo := WorkCenterNo;
end;
```

**Nachher:**
```al
procedure SetContext(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20]; MachineCenterNo: Code[20])
begin
    CurrentEmployeeNo := EmployeeNo;
    CurrentProdOrderNo := ProdOrderNo;
    CurrentProdOrderLineNo := ProdOrderLineNo;
    CurrentRoutingRefNo := RoutingRefNo;
    CurrentOperationNo := OperationNo;
    CurrentWorkCenterNo := WorkCenterNo;
    CurrentMachineCenterNo := MachineCenterNo;
end;
```

---

## Vollständige Dateien nach Änderung

### PackageViewHandler.Codeunit.al (komplett)

```al
/// <summary>
/// View handler for the Package PDA view.
/// When the work center is configured with PDA View Type = Package, this handler
/// opens the Package PDA Terminal page instead of the standard inline view.
/// </summary>
codeunit 74001 "MuM PP Package View Handler" implements "MuM PD PDA View Handler"
{
    Access = Internal;

    procedure OpenView(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20]; MachineCenterNo: Code[20]): Boolean
    var
        PackageTerminal: Page "MuM PP Package PDA Terminal";
    begin
        PackageTerminal.SetContext(EmployeeNo, ProdOrderNo, ProdOrderLineNo, RoutingRefNo, OperationNo, WorkCenterNo, MachineCenterNo);
        PackageTerminal.Run();
        exit(true);
    end;
}
```

### PackagePDATerminal.Page.al - Variablen-Abschnitt (Zeile 187-199)

```al
    var
        PackagePDAMgt: Codeunit "MuM PP Package PDA Management";
        PDAMgt: Codeunit "MuM PD PDA Management";
#pragma warning disable AA0206
        IsAddinReady: Boolean;
        CurrentEmployeeNo: Code[20];
        CurrentProdOrderNo: Code[20];
        CurrentProdOrderLineNo: Integer;
        CurrentRoutingRefNo: Integer;
        CurrentOperationNo: Code[10];
        CurrentWorkCenterNo: Code[20];
        CurrentMachineCenterNo: Code[20];
        CurrentEntryNo: Integer;
#pragma warning restore AA0206
```

### PackagePDATerminal.Page.al - SetContext Prozedur (Zeile 201-213)

```al
    /// <summary>
    /// Sets the context for this terminal page. Called by the view handler
    /// before running the page.
    /// </summary>
    procedure SetContext(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20]; MachineCenterNo: Code[20])
    begin
        CurrentEmployeeNo := EmployeeNo;
        CurrentProdOrderNo := ProdOrderNo;
        CurrentProdOrderLineNo := ProdOrderLineNo;
        CurrentRoutingRefNo := RoutingRefNo;
        CurrentOperationNo := OperationNo;
        CurrentWorkCenterNo := WorkCenterNo;
        CurrentMachineCenterNo := MachineCenterNo;
    end;
```

---

## Validierung

Nach der Implementierung:
1. Projekt kompilieren - sollte ohne Fehler durchlaufen
2. Interface-Implementierung ist vollständig
3. Die `MachineCenterNo` Variable ist verfügbar für zukünftige Verwendung (z.B. in Timer-Operationen)

---

## Hinweise

- Die Variable `CurrentMachineCenterNo` wird aktuell noch nicht aktiv verwendet, aber sie ist jetzt für zukünftige Erweiterungen verfügbar
- Falls die `MachineCenterNo` an andere Stellen weitergereicht werden soll (z.B. `GetInitialConfig`, `OnStartOperation`), müssen diese ebenfalls angepasst werden
