# Package PDA Terminal — Bug Fixes & Missing Features Plan

## Issues Identified

---

### Issue 1: Translations Not Working (Critical)

**Root Cause:** The [`de-DE.xlf`](../app/translations/m+m Package PDA.de-DE.xlf) uses **human-readable** trans-unit IDs like:

```
Codeunit 70001 - NamedType ActionPostPackagingLbl
```

But the compiler-generated [`g.xlf`](../app/translations/m+m Package PDA.g.xlf) uses **numeric hash-based** IDs:

```
Codeunit 1646739083 - NamedType 3305138461
```

Since BC resolves translations by matching IDs between the de-DE.xlf and the g.xlf, **none of the German translations are found**. All Labels fall back to their English source text and are sent to the JavaScript unchanged.

**Fix:** Rewrite [`de-DE.xlf`](../app/translations/m+m Package PDA.de-DE.xlf) using the exact numeric hash IDs from [`g.xlf`](../app/translations/m+m Package PDA.g.xlf). All ~40 entries need updating. The `<target>` translations stay the same; only the `id` attributes change.

**ID Mapping (excerpt):**

| Label | g.xlf ID | de-DE target |
|-------|----------|-------------|
| ActionPostPackagingLbl | `Codeunit 1646739083 - NamedType 3305138461` | Verpackung buchen |
| HeaderTitleLbl | `Codeunit 1646739083 - NamedType 3461830167` | BDE Terminal |
| QANewPaletteLbl | `Codeunit 1646739083 - NamedType 616346621` | Neue Palette |
| ... | *(all ~40 entries)* | ... |

---

### Issue 2: Scrolling Not Working — Content Overflows Window

**Root Cause:** In [`package-pda-styles.css`](../app/src/controladdin/package-pda/css/package-pda-styles.css:41):

- Line 45: `html, body { overflow: hidden; }` — prevents any browser-level scrollbar
- Line 143: `.pda-bde-screen { min-height: calc(100vh - var(--pda-header-height)); }` — uses `min-height` which lets the screen grow beyond the viewport
- Line 203: `.pda-main-content { overflow-y: auto; }` — has scrollbar enabled but no height constraint to trigger it

When the package hierarchy or quick actions produce content taller than the viewport, the content simply extends past the window edge with no way to scroll.

**Fix:**
1. Change [`pda-bde-screen`](../app/src/controladdin/package-pda/css/package-pda-styles.css:143) from `min-height` to `height` and add `overflow: hidden`:
   ```css
   .pda-bde-screen {
       margin-top: var(--pda-header-height);
       height: calc(100vh - var(--pda-header-height));
       overflow: hidden;
   }
   ```
2. The `.pda-main-content` already has `flex: 1` and `overflow-y: auto` — once the parent has a fixed `height`, flex will constrain it correctly and the scrollbar will appear.

---

### Issue 3: Actions Don't Update the View

**Root Cause A — JS Bug:** In [`renderPalette()`](../app/src/controladdin/package-pda/js/package-pda-view.js:300), line 300 references an undefined variable `i`:

```javascript
'<div class="pp-pkg-children" id="ppPkgChildren_' + i + '"></div>'
```

`i` is only defined in the loop scope of [`renderHierarchy()`](../app/src/controladdin/package-pda/js/package-pda-view.js:244) — a different function. In `renderPalette`, `i` resolves to `undefined`. While this creates elements with ID `ppPkgChildren_undefined`, the code at line 307 queries by class `.pp-pkg-children` so it still works. However, this means all palettes share the same malformed ID, which could cause subtle issues.

**Root Cause B — AL Error Handling:** The AL trigger handlers in [`PackagePDATerminal.Page.al`](../app/src/page/PackagePDATerminal.Page.al:28) call business logic and then `RefreshHierarchy()`. If the business logic throws an error, BC catches it at the framework level and the subsequent `ShowNotification` and `RefreshHierarchy` calls never execute. The user sees BC's error dialog but the JS view stays stale.

**Fix:**
1. Fix `renderPalette` to accept a `pkgIndex` parameter and use it for the element ID
2. Add defensive error handling in AL triggers using `if not Codeunit.Run(...)` pattern or explicit error capture
3. Always call `RefreshHierarchy()` even after errors so the view stays consistent

---

### Issue 4: Posting Not Working (Stub Implementation)

**Root Cause:** [`PostPackaging()`](../app/src/codeunit/PackagePDAManagement.Codeunit.al:520) is a no-op — it only sets a success message text without doing any actual work:

```al
procedure PostPackaging(...)
begin
    OnBeforePostPackaging(...);
    // NOTHING HAPPENS HERE
    LastResultMessage := PackagingPostedMsg;
    OnAfterPostPackaging(...);
end;
```

**Fix:** Implement actual posting logic that:
1. Creates a `MuM PD PDA Entry` record with Entry Type = Run, Entry Status = Stopped, capturing start/end time from the timer
2. Validates that the document packages structure is valid before posting 
3. Reports meaningful success/error messages
4. Follows the same pattern as [`OnStopOperation`](../../bde/app/src/page/PDATerminal.Page.al:156) in the base PDA

The [`MuM PD PDA Entry`](../../bde/app/src/table/PDAEntry.Table.al) table requires these key fields:
- `Employee No.`, `Prod. Order No.`, `Prod. Order Line No.`
- `Routing Reference No.`, `Operation No.`, `Work Center No.`
- `Entry Type` (Run/Setup/Output/Consumption)
- `Entry Status` (Started/Paused/Stopped)
- `Start DateTime`, `End DateTime`, `Duration (Minutes)`

---

### Issue 5: Timer Missing (New Feature)

The base PDA app has a timer card with Start/Pause/Stop buttons (see [`pda-timer.js`](../../bde/app/src/controladdin/pda/js/pda-timer.js) and [`standard-view.js`](../../bde/app/src/controladdin/pda/js/views/standard-view.js:34)). The Package PDA Terminal has no timer at all.

**Fix:** Add the same timer pattern from the base app:

**JS Changes:**
- Create a new file `package-pda-timer.js` following the same pattern as [`pda-timer.js`](../../bde/app/src/controladdin/pda/js/pda-timer.js)
- Add timer card HTML to [`package-pda-view.js`](../app/src/controladdin/package-pda/js/package-pda-view.js) between the quick actions and the hierarchy card, matching the base PDA layout:
  ```
  Timer Card with:
  - Timer display: HH:MM:SS
  - Status badge: Running | Paused | Stopped
  - Three round buttons: Start (green), Pause (orange), Stop (red)
  ```
- Add timer i18n keys to [`package-pda-i18n.js`](../app/src/controladdin/package-pda/js/package-pda-i18n.js)

**CSS Changes:**
- Add timer styles to [`package-pda-styles.css`](../app/src/controladdin/package-pda/css/package-pda-styles.css) — copy the timer section from [`pda-styles.css`](../../bde/app/src/controladdin/pda/css/pda-styles.css:402)

**AL Changes:**
- Add events to [`PackagePDAAddin.ControlAddin.al`](../app/src/controladdin/PackagePDAAddin.ControlAddin.al):
  - `event OnStartOperation(...)` 
  - `event OnPauseOperation(EntryNo: Integer)`
  - `event OnStopOperation(EntryNo: Integer)`
  - `procedure UpdateTimer(ElapsedSeconds: Integer; Status: Text)`
  - `procedure SetCurrentEntryNo(EntryNo: Integer)`
- Add trigger handlers in [`PackagePDATerminal.Page.al`](../app/src/page/PackagePDATerminal.Page.al) following the pattern from [`PDATerminal.Page.al`](../../bde/app/src/page/PDATerminal.Page.al:136):
  - `OnStartOperation` → call `PDAMgt.StartOperation(...)`, set `CurrentEntryNo`
  - `OnPauseOperation` → call `PDAMgt.PauseOperation(EntryNo)`
  - `OnStopOperation` → call `PDAMgt.StopOperation(EntryNo)`, reset timer
- Add timer-related Labels to [`PackagePDAManagement.Codeunit.al`](../app/src/codeunit/PackagePDAManagement.Codeunit.al) and include them in `BuildTranslationsJson()`

---

## File-by-File Change Summary

| File | Changes |
|------|---------|
| [`translations/m+m Package PDA.de-DE.xlf`](../app/translations/m+m Package PDA.de-DE.xlf) | Fix ALL trans-unit IDs to match g.xlf numeric hash IDs; add timer translations |
| [`css/package-pda-styles.css`](../app/src/controladdin/package-pda/css/package-pda-styles.css) | Fix scrolling: `height` instead of `min-height` on `.pda-bde-screen`; add timer CSS from base PDA |
| [`js/package-pda-view.js`](../app/src/controladdin/package-pda/js/package-pda-view.js) | Fix undefined `i` in `renderPalette`; add timer card HTML and event binding |
| [`js/package-pda-main.js`](../app/src/controladdin/package-pda/js/package-pda-main.js) | Add timer state; add `UpdateTimer`/`SetCurrentEntryNo` JS procedures; add error handling in `LoadPackageHierarchy` |
| [`js/package-pda-i18n.js`](../app/src/controladdin/package-pda/js/package-pda-i18n.js) | Add timer i18n keys matching base PDA pattern |
| **NEW** [`js/package-pda-timer.js`](../app/src/controladdin/package-pda/js/package-pda-timer.js) | Timer component following [`pda-timer.js`](../../bde/app/src/controladdin/pda/js/pda-timer.js) pattern |
| [`PackagePDAAddin.ControlAddin.al`](../app/src/controladdin/PackagePDAAddin.ControlAddin.al) | Add timer events + procedures |
| [`PackagePDATerminal.Page.al`](../app/src/page/PackagePDATerminal.Page.al) | Add timer trigger handlers; add error handling in action triggers; add `CurrentEntryNo` variable |
| [`PackagePDAManagement.Codeunit.al`](../app/src/codeunit/PackagePDAManagement.Codeunit.al) | Implement `PostPackaging` with PDA Entry creation; add timer Labels + translations JSON |

---

## Architecture: Timer + Posting Flow

```mermaid
sequenceDiagram
    participant User
    participant JS as JavaScript
    participant AL as AL Page
    participant Mgt as PDAMgt - Base PDA
    participant DB as PDA Entry Table

    User->>JS: Click Start
    JS->>JS: PackPDA.timer.start - begin counting
    JS->>AL: OnStartOperation
    AL->>Mgt: PDAMgt.StartOperation
    Mgt->>DB: Insert PDA Entry - Status=Started
    AL->>JS: SetCurrentEntryNo

    Note over User,DB: User performs packaging tasks...

    User->>JS: Click Post Packaging
    JS->>AL: OnPostPackaging
    AL->>Mgt: PDAMgt.StopOperation - CurrentEntryNo
    Mgt->>DB: Update PDA Entry - Status=Stopped, End DateTime, Duration
    AL->>JS: UpdateTimer - 0, Stopped
    AL->>JS: ShowNotification - success
    AL->>JS: LoadPackageHierarchy - refreshed
```

## Architecture: Scrolling Fix

```mermaid
flowchart TD
    A[html/body overflow:hidden] --> B[pda-container height:100%]
    B --> C[pda-header position:fixed height:48px]
    B --> D[pda-bde-screen height:calc - 100vh minus 48px - overflow:hidden]
    D --> E[pda-factbox-sidebar height:100% overflow-y:auto]
    D --> F[pda-main-content flex:1 overflow-y:auto]
    F --> G[Quick Actions]
    F --> H[Timer Card]
    F --> I[Package Hierarchy Card - can be tall]
    F --> J[Post Button]
    
    style D fill:#e8f5e9
    style F fill:#e8f5e9
```
