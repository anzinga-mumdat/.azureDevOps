# Plan: SetContext um MachineCenterNo erweitern

## Problem

Die Funktion `SetContext` in `PackagePDATerminal.Page.al` hat **6 Parameter**, aber der Aufruf in `PackageViewHandler.Codeunit.al` übergibt **7 Parameter** (inkl. `MachineCenterNo`).

**Aktueller Aufruf (Zeile 14):**
```al
PackageTerminal.SetContext(EmployeeNo, ProdOrderNo, ProdOrderLineNo, RoutingRefNo, OperationNo, WorkCenterNo, MachineCenterNo);
```

**Aktuelle Signatur (Zeile 205):**
```al
procedure SetContext(EmployeeNo: Code[20]; ProdOrderNo: Code[20]; ProdOrderLineNo: Integer; RoutingRefNo: Integer; OperationNo: Code[10]; WorkCenterNo: Code[20])
```

## Lösung

### Aufgabe 1: Variable hinzufügen

**Datei:** `C:\BDE\bde-package\app\src\page\PackagePDATerminal.Page.al`

In der `var`-Sektion (nach Zeile 197) hinzufügen:
```al
CurrentMachineCenterNo: Code[20];
```

### Aufgabe 2: SetContext Signatur erweitern

**Datei:** `C:\BDE\bde-package\app\src\page\PackagePDATerminal.Page.al`

Die Prozedur `SetContext` (Zeile 205-213) erweitern:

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

## Betroffene Dateien

| Datei | Änderung |
|-------|----------|
| `app\src\page\PackagePDATerminal.Page.al` | Variable + Parameter hinzufügen |

## Validierung

1. Build ohne Compiler-Fehler
2. Aufruf in `PackageViewHandler.Codeunit.al:14` matcht die neue Signatur

## Hinweis

Die Variable `CurrentMachineCenterNo` wird aktuell nur gespeichert. Falls sie später in der Page-Logik benötigt wird (z.B. für `GetInitialConfig` oder `StartOperation`), kann sie dort verwendet werden.
