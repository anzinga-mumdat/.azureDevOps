# Plan: Packmittelkategorie-Buttons im PDA Terminal

## Ziel
Die Quick-Action-Buttons im Package PDA Terminal dynamisch aus den Packmittelkategorien generieren. Beim Klick soll das Dropdown "PACKMITTEL-TYP" nur Packmittel der entsprechenden Kategorie anzeigen.

## Aktueller Zustand
- 2 fest codierte Quick-Action-Buttons: "Neue Palette" und "Neuer Karton"
- Beide öffnen den gleichen Dialog mit allen verfügbaren Packmitteln im Dropdown

## Gewünschter Zustand
- Dynamisch generierte Quick-Action-Buttons basierend auf `"MuM PM Package Category"` Tabelle
- Jeder Button öffnet den Create-Dialog mit gefiltertem Dropdown (nur Packmittel der jeweiligen Kategorie)
- Zusätzlich: "Material einpacken" und "Aus Stückliste" Buttons bleiben bestehen

---

## Aufgaben

### 1. AL Codeunit: `app/src/codeunit/PackagePDAManagement.Codeunit.al`

#### 1.1 Labels entfernen (Zeile 36-39)
Folgende Labels entfernen:
```al
QANewPaletteLbl: Label 'New Palette';
QANewPaletteDescLbl: Label 'Create euro palette';
QANewBoxLbl: Label 'New Box';
QANewBoxDescLbl: Label 'Add box/carton';
```

#### 1.2 `GetAvailablePackages()` erweitern (Zeile 357)
**Änderung in `SetLoadFields`:**
```al
// Vorher:
Package.SetLoadFields(Code, Description, "Net Weight", "Maximum Weight", Length, Width, Height);

// Nachher:
Package.SetLoadFields(Code, Description, "Net Weight", "Maximum Weight", Length, Width, Height, "Package Category Code");
```

**Neues Feld im JSON hinzufügen (nach Zeile 362):**
```al
JObject.Add('packageCategoryCode', Package."Package Category Code");
```

#### 1.3 Neue Prozedur `GetAvailablePackageCategories()` hinzufügen
Nach `GetAvailablePackages()` (nach Zeile 373) einfügen:

```al
procedure GetAvailablePackageCategories(): Text
var
    PackageCategory: Record "MuM PM Package Category";
    JArray: JsonArray;
    JObject: JsonObject;
    ResultText: Text;
begin
    PackageCategory.SetLoadFields(Code, Description);
    if PackageCategory.FindSet() then
        repeat
            Clear(JObject);
            JObject.Add('code', PackageCategory.Code);
            JObject.Add('description', PackageCategory.Description);
            JArray.Add(JObject);
        until PackageCategory.Next() = 0;

    JArray.WriteTo(ResultText);
    exit(ResultText);
end;
```

#### 1.4 `BuildTranslationsJson()` anpassen (Zeile 243-246)
Entfernen:
```al
JObject.Add('qa.newPalette', QANewPaletteLbl);
JObject.Add('qa.newPaletteDesc', QANewPaletteDescLbl);
JObject.Add('qa.newBox', QANewBoxLbl);
JObject.Add('qa.newBoxDesc', QANewBoxDescLbl);
```

---

### 2. Control Add-In: `app/src/controladdin/PackagePDAAddin.ControlAddin.al`

**Neue Prozedur hinzufügen (nach Zeile 36, nach `LoadAvailablePackages`):**
```al
procedure LoadPackageCategories(CategoriesJson: Text);
```

---

### 3. Page: `app/src/page/PackagePDATerminal.Page.al`

**In `OnControlReady` Trigger (nach Zeile 23, nach `LoadAvailablePackages`):**
```al
CurrPage.PackagePDAAddin.LoadPackageCategories(PackagePDAMgt.GetAvailablePackageCategories());
```

---

### 4. JavaScript Main: `app/src/controladdin/package-pda/js/package-pda-main.js`

#### 4.1 State erweitern (nach Zeile 15, nach `availablePackages`)
```javascript
packageCategories: [],
```

#### 4.2 Neue Funktion `LoadPackageCategories` (nach Zeile 76, nach `LoadAvailablePackages`)
```javascript
window.LoadPackageCategories = function (categoriesJson) {
    try {
        PackPDA.state.packageCategories = JSON.parse(categoriesJson);
        if (PackPDA.view) {
            PackPDA.view.renderCategoryButtons();
        }
    } catch (e) {
        console.error('PackPDA: Failed to parse package categories JSON', e);
    }
};
```

---

### 5. JavaScript View: `app/src/controladdin/package-pda/js/package-pda-view.js`

#### 5.1 Quick-Action-Buttons ersetzen (Zeile 35-52)
**Vorher:**
```javascript
// Quick Actions
'  <div class="pp-quick-actions">' +
'    <button class="pp-quick-action-btn" id="ppQaNewPalette">' +
'      <div class="pp-qa-icon pp-qa-purple">\uD83D\uDCE6</div>' +
'      <div class="pp-qa-text"><div class="pp-qa-title">' + PackPDA.t('qa.newPalette') + '</div><div class="pp-qa-subtitle">' + PackPDA.t('qa.newPaletteDesc') + '</div></div>' +
'    </button>' +
'    <button class="pp-quick-action-btn" id="ppQaNewBox">' +
'      <div class="pp-qa-icon pp-qa-blue">\uD83D\uDCCB</div>' +
'      <div class="pp-qa-text"><div class="pp-qa-title">' + PackPDA.t('qa.newBox') + '</div><div class="pp-qa-subtitle">' + PackPDA.t('qa.newBoxDesc') + '</div></div>' +
'    </button>' +
'    <button class="pp-quick-action-btn" id="ppQaPackItem">' +
...
```

**Nachher:**
```javascript
// Quick Actions (category buttons will be inserted dynamically before ppQaPackItem)
'  <div class="pp-quick-actions" id="ppQuickActions">' +
'    <button class="pp-quick-action-btn" id="ppQaPackItem">' +
'      <div class="pp-qa-icon pp-qa-green">\uD83D\uDCE5</div>' +
'      <div class="pp-qa-text"><div class="pp-qa-title">' + PackPDA.t('qa.packItem') + '</div><div class="pp-qa-subtitle">' + PackPDA.t('qa.packItemDesc') + '</div></div>' +
'    </button>' +
'    <button class="pp-quick-action-btn" id="ppQaFromBOM">' +
'      <div class="pp-qa-icon pp-qa-orange">\uD83D\uDCC4</div>' +
'      <div class="pp-qa-text"><div class="pp-qa-title">' + PackPDA.t('qa.fromBOM') + '</div><div class="pp-qa-subtitle">' + PackPDA.t('qa.fromBOMDesc') + '</div></div>' +
'    </button>' +
'  </div>' +
```

#### 5.2 Event-Bindings anpassen (Zeile 221-222)
**Entfernen:**
```javascript
document.getElementById('ppQaNewPalette').addEventListener('click', function () { self.showCreateDialog('palette'); });
document.getElementById('ppQaNewBox').addEventListener('click', function () { self.showCreateDialog('box'); });
```

#### 5.3 Neue Funktion `renderCategoryButtons()` hinzufügen
Nach `bindEvents` Funktion (nach Zeile 297) einfügen:

```javascript
renderCategoryButtons: function () {
    var container = document.getElementById('ppQuickActions');
    if (!container) return;
    
    var categories = PackPDA.state.packageCategories;
    var self = this;
    
    // Icons and colors for categories (cycle through if more than 3)
    var categoryStyles = [
        { icon: '\uD83D\uDCE6', colorClass: 'pp-qa-blue' },    // Box/Carton icon
        { icon: '\uD83C\uDFD7\uFE0F', colorClass: 'pp-qa-purple' }, // Palette icon
        { icon: '\uD83D\uDCCB', colorClass: 'pp-qa-teal' }     // Container icon
    ];
    
    // Remove existing category buttons (keep packItem and fromBOM)
    var existingCatBtns = container.querySelectorAll('.pp-qa-category-btn');
    for (var i = 0; i < existingCatBtns.length; i++) {
        existingCatBtns[i].remove();
    }
    
    // Get reference to first static button (packItem)
    var packItemBtn = document.getElementById('ppQaPackItem');
    
    // Insert category buttons before packItem
    for (var i = 0; i < categories.length; i++) {
        var cat = categories[i];
        var style = categoryStyles[i % categoryStyles.length];
        
        var btn = document.createElement('button');
        btn.className = 'pp-quick-action-btn pp-qa-category-btn';
        btn.dataset.categoryCode = cat.code;
        btn.innerHTML = 
            '<div class="pp-qa-icon ' + style.colorClass + '">' + style.icon + '</div>' +
            '<div class="pp-qa-text">' +
            '  <div class="pp-qa-title">' + PackPDA.escapeHtml(cat.description || cat.code) + '</div>' +
            '  <div class="pp-qa-subtitle">' + PackPDA.escapeHtml(cat.code) + '</div>' +
            '</div>';
        
        btn.addEventListener('click', (function(categoryCode, categoryDesc) {
            return function() {
                self.showCreateDialog(categoryCode, categoryDesc);
            };
        })(cat.code, cat.description || cat.code));
        
        container.insertBefore(btn, packItemBtn);
    }
},
```

#### 5.4 `showCreateDialog()` anpassen (Zeile 529-541)
**Vorher:**
```javascript
showCreateDialog: function (type) {
    var icon = document.getElementById('ppDlgCreateIcon');
    var title = document.getElementById('ppDlgCreateTitle');
    if (type === 'palette') {
        if (icon) icon.textContent = '\uD83C\uDFD7\uFE0F';
        if (title) title.textContent = PackPDA.t('qa.newPalette');
    } else {
        if (icon) icon.textContent = '\uD83D\uDCE6';
        if (title) title.textContent = PackPDA.t('qa.newBox');
    }
    this.updateDialogPackageTypes();
    document.getElementById('ppDlgCreate').classList.add('active');
},
```

**Nachher:**
```javascript
showCreateDialog: function (categoryCode, categoryTitle) {
    var icon = document.getElementById('ppDlgCreateIcon');
    var title = document.getElementById('ppDlgCreateTitle');
    
    // Set dialog title based on category
    if (icon) icon.textContent = '\uD83D\uDCE6';
    if (title) title.textContent = categoryTitle || PackPDA.t('dialog.createTitle');
    
    // Filter package types by category
    this.updateDialogPackageTypes(categoryCode);
    this.updateParentPackageSelect();
    document.getElementById('ppDlgCreate').classList.add('active');
},
```

#### 5.5 `updateDialogPackageTypes()` anpassen (Zeile 676-688)
**Vorher:**
```javascript
updateDialogPackageTypes: function () {
    var select = document.getElementById('ppDlgPkgType');
    if (!select) return;
    select.innerHTML = '';
    var packages = PackPDA.state.availablePackages;
    for (var i = 0; i < packages.length; i++) {
        var p = packages[i];
        var opt = document.createElement('option');
        opt.value = p.code;
        opt.textContent = p.code + ' \u00B7 ' + (p.description || '');
        select.appendChild(opt);
    }
},
```

**Nachher:**
```javascript
updateDialogPackageTypes: function (filterCategoryCode) {
    var select = document.getElementById('ppDlgPkgType');
    if (!select) return;
    select.innerHTML = '';
    var packages = PackPDA.state.availablePackages;
    for (var i = 0; i < packages.length; i++) {
        var p = packages[i];
        // Filter by category if specified
        if (filterCategoryCode && p.packageCategoryCode !== filterCategoryCode) {
            continue;
        }
        var opt = document.createElement('option');
        opt.value = p.code;
        opt.textContent = p.code + ' \u00B7 ' + (p.description || '');
        select.appendChild(opt);
    }
},
```

---

### 6. CSS (Optional): `app/src/controladdin/package-pda/css/package-pda-styles.css`

Falls `pp-qa-teal` nicht existiert, hinzufügen:
```css
.pp-qa-teal {
    background: linear-gradient(135deg, #14b8a6 0%, #0d9488 100%);
    color: white;
}
```

---

## Implementierungs-Reihenfolge

1. **AL Codeunit** - Labels entfernen, `GetAvailablePackages` erweitern, `GetAvailablePackageCategories` hinzufügen, `BuildTranslationsJson` anpassen
2. **Control Add-In** - `LoadPackageCategories` Prozedur deklarieren
3. **Page** - `LoadPackageCategories` Aufruf hinzufügen
4. **JavaScript Main** - State und `LoadPackageCategories` Funktion hinzufügen
5. **JavaScript View** - Dynamische Button-Generierung, Dialog-Filterung
6. **CSS** - Farbklasse hinzufügen (falls nötig)

---

## Validierung

1. **Compile-Test:** AL-Projekt muss ohne Fehler/Warnungen kompilieren
2. **UI-Test:**
   - Buttons werden dynamisch aus den Kategorien generiert
   - Anzahl der Buttons = Anzahl Kategorien + 2 (Pack Item, From BOM)
   - Klick auf Kategorie-Button → Dropdown zeigt nur Packmittel dieser Kategorie
3. **Funktionstest:** Packmittel kann erfolgreich erstellt werden
4. **Edge Cases:**
   - Keine Kategorien → Nur "Material einpacken" und "Aus Stückliste" Buttons
   - Kategorie ohne Packmittel → Dropdown ist leer

---

## Abhängigkeiten

- `"MuM PM Package Category"` Tabelle aus Package Management Modul
- Feld `"Package Category Code"` in `"MuM PM Package"` Tabelle

---

## Risiken

| Risiko | Auswirkung | Mitigation |
|--------|------------|------------|
| Viele Kategorien | UI überladen | Ggf. max. 5 Kategorien anzeigen oder scrollbar machen |
| Kategorie ohne Description | Unschöne Darstellung | Fallback auf Code implementiert |
