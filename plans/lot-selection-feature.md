# Lot Number Selection Feature — Architecture Plan

## Requirements
- User can **select an existing lot** from reservation entries linked to the prod order line
- When selecting a lot, the **quantity is pre-filled** from the reservation entry
- User can **enter a new lot number** manually (scan or type) for cases where this is the last operation
- User can **adjust the quantity** for the selected lot
- The lot number and quantity are passed to the output posting

## Data Source
Reservation entries for the prod order line output:
- `Source Type` = `Prod. Order Line` (5406)
- `Source Subtype` = 3 (Released)
- `Source ID` = Prod. Order No.
- `Source Prod. Order Line` = Prod. Order Line No.
- Filter: `Lot No.` <> ''

## UI Design

The Post Packaging card will be redesigned:

```
+--------------------------------------------------+
| ✓ Post Packaging                                  |
+--------------------------------------------------+
| LOT NO. / CHARGENNR.                             |
| [Scan or enter lot number...        ]            |
|                                                   |
| Available Lots:                                   |
| +----------------------------------------------+ |
| | ● LOT-2024-001    Qty: 5                     | |  ← selected, highlighted
| +----------------------------------------------+ |
| | ○ LOT-2024-002    Qty: 7                     | |
| +----------------------------------------------+ |
|                                                   |
| QUANTITY / MENGE                                  |
| [ 5              ] Stk                            |
|                                                   |
| [====== Post Packaging / Verpackung buchen ======]|
+--------------------------------------------------+
```

**Behavior:**
- On page load, available lots are loaded from AL
- Clicking a lot card selects it, fills the lot input and quantity
- Typing/scanning in the input field allows entering a new lot
- If user types a lot that matches an existing one, it auto-selects
- Quantity defaults to total packed items but can be overridden
- The lot number and quantity are sent to AL on post

## Data Flow

```mermaid
sequenceDiagram
    participant JS as JavaScript
    participant AL as AL Page
    participant Mgt as PackagePDAMgt
    participant DB as Reservation Entry

    AL->>Mgt: GetAvailableLotNos
    Mgt->>DB: Query Reservation Entries for prod order line
    DB-->>Mgt: Lot No. + Quantity list
    Mgt-->>AL: JSON array
    AL->>JS: LoadAvailableLots - JSON

    Note over JS: User selects lot or enters new one

    JS->>AL: OnPostPackaging - lotNo, quantity
    AL->>Mgt: PostPackaging with lotNo + qty
    Mgt->>AL: PDAMgt.PostOutput with lotNo in JSON
```

## File Changes

| File | Change |
|------|--------|
| `PackagePDAManagement.Codeunit.al` | Add `GetAvailableLotNos()` procedure |
| `PackagePDAAddin.ControlAddin.al` | Add `procedure LoadAvailableLots(LotsJson: Text)` |
| `PackagePDATerminal.Page.al` | Call `LoadAvailableLots` on init; update `OnPostPackaging` to accept quantity |
| `package-pda-main.js` | Add `window.LoadAvailableLots` handler; store in state |
| `package-pda-view.js` | Redesign post card with lot selection UI |
| `package-pda-i18n.js` | Add lot selection i18n keys |
| `OnPostPackaging` event | Change signature to `OnPostPackaging(LotNo: Text; Quantity: Decimal)` |

## i18n Keys Needed
- `post.availableLots`: 'Available Lots' / 'Verfügbare Chargen'
- `post.newLot`: 'Or enter new lot number' / 'Oder neue Chargennr. eingeben'
- `post.outputQty`: 'Output Quantity' / 'Istmenge'
