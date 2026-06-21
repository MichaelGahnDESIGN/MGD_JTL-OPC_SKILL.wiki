# Fallstricke & Fixes — 7 Häufige Fehler

Alle bekannten OPC-Bugs mit Ursachen und Lösungen (aus produktivem Einsatz).

---

## 1. Portlet Unsichtbar: hidden-xs String statt Boolean

**Symptom:** Nach `/jtl-opc add` ist das Portlet komplett weg (display: none auf allen Geräten).

**Ursache:**
```javascript
// ❌ FALSCH
{ "hidden-xs": "false" }  // String statt Boolean

// OPC rendert:
<div class="opc-hidden-xs">...</div>

// CSS in OPC:
.opc-hidden-xs { display: none !important; }
// → Portlet unsichtbar auf XS!
```

**Fix:**
```javascript
// ✅ RICHTIG
{ "hidden-xs": false }  // Boolean false
```

**Diagnose:**
```
/jtl-opc status
→ [Text 0] display: none ⚠️
```

**Lösung:**
```
/jtl-opc fix
→ hidden-xs: 'false' (String) → false (Boolean)
```

---

## 2. Animation-Style macht Portlet Unsichtbar

**Symptom:** Portlet verschwindet, aber kein `hidden-*` Fehler erkannt.

**Ursache:**
```javascript
// ❌ FALSCH
{ "animation-style": "none" }  // String 'none'

// OPC rendert:
<div class="wow none">...</div>

// CSS in OPC:
.wow.none { display: none !important; }
// → Portlet versteckt!
```

**Fix:**
```javascript
// ✅ RICHTIG
{ "animation-style": "" }  // Leerer String, nicht 'none'
```

**Diagnose:**
```
/jtl-opc fix
→ animation-style: 'none' → ''
```

---

## 3. CSS-Regel mit :has() versteckt OPC-Container

**Symptom:** Alle OPC-Portlets verschwinden nach Publish, auch neue.

**Ursache:** Child-Theme hat CSS:
```css
/* In custom.css */
#main-wrapper:has(.ct24-hero) > .opc-Container {
  display: none !important;
}
```

Diese Regel war für einen JS-Trick gedacht (Hero nach OPC verschieben). Wenn Hero selbst OPC-Portlet wird, greift die Regel → alle `.opc-Container` versteckt!

**Fix:**
```css
/* Ersetze die Regel */
#main-wrapper > .opc-Container {
  width: 100%;
  max-width: 100%;
  /* Keine display:none Rule! */
}
```

**Diagnose:**
```
/jtl-opc status
→ CSS-Fehler-Check:
  ⚠️  CSS-Regel #main-wrapper:has() erkannt
```

---

## 4. Smarty-Variablen werden NICHT Verarbeitet

**Symptom:** HTML im Portlet zeigt `{$ShopHomeURL}` wortwörtlich an (nicht ersetzt).

**Ursache:** OPC speichert HTML statisch in der Datenbank. Smarty wird nicht auf diese Werte angewendet.

```javascript
// ❌ FALSCH
mkT('<a href="{$ShopHomeURL}/kategorie">Kategorie</a>')
// Wird gespeichert als: <a href="{$ShopHomeURL}/kategorie">...

// Frontend rendert:
// {$ShopHomeURL}/kategorie → WÖRTLICH angezeigt!
```

**Fix:**
```javascript
// ✅ RICHTIG
mkT('<a href="https://deinshop.de/kategorie">Kategorie</a>')
// Absolute URL statt Smarty-Variable
```

**Alle Absolut-URLs nutzen:**
- Homepage: `https://deinshop.de/`
- Kategorie: `https://deinshop.de/kategorie/...`
- Produkt: `https://deinshop.de/product-name`

---

## 5. CSS-Cache bleibt Alt Nach Änderungen

**Symptom:** Custom CSS wurde geändert, Homepage zeigt aber alte Stile.

**Ursache:** JTL hängt `?v=X.X.X` an CSS-URLs. Wenn Version nicht hochgezählt wird, Browser lädt gecachte alte Datei.

```
Alt:  /templates/mytheme/custom.css?v=1.0.6
Neu:  /templates/mytheme/custom.css?v=1.0.6  ← Gleiche URL!
→ Browser lädt Cached Version
```

**3-Schritte Ritual:**

1. **Datei ändern + Version hochzählen:**
   ```xml
   <!-- template.xml -->
   <Version>1.0.7</Version>  <!-- War 1.0.6 -->
   ```

2. **Upload:**
   ```bash
   # FTP: template.xml + custom.css hochladen
   curl -T template.xml ftp://server.de/templates/mytheme/
   curl -T custom.css ftp://server.de/templates/mytheme/themes/base/
   ```

3. **Admin aktualisieren:**
   - Admin → Darstellung → Templates → Mytheme → "Speichern"
   - (JTL schreibt neue Version in DB)
   - Admin → System → Cache → "Gesamten Template-Cache leeren"

**Verifikation:**
```
Browser: Seite neu laden (Strg+Shift+R = Hard Refresh)
DevTools (F12) → Network → custom.css → Response Headers:
  URL: .../custom.css?v=1.0.7  ← Neue Version!
```

---

## 6. Fetch-Chain Stack Overflow

**Symptom:** Nach mehreren `/jtl-opc` Commands kommt Fehler:
```
Maximum call stack size exceeded
```

**Ursache:** Jeder `/jtl-opc` Inject installiert einen `window.fetch` Wrapper. Nach 5+ Injections wird die Kette zu tief.

**Fix:** Skill nutzt already `getNativeFetch()` via Iframe (standard). Kein manueller Fix nötig.

**Aber:** Wenn du manuell JavaScript in OPC injizierst, nutze:
```javascript
var _if = document.createElement('iframe');
document.body.appendChild(_if);
var NF = _if.contentWindow.fetch.bind(window);
document.body.removeChild(_if);

// Nutze NF, nicht window.fetch
NF(url, options);
```

---

## 7. Chrome MCP nicht Verbunden

**Symptom:**
```
❌ Chrome MCP connection failed
   OPC-Tab konnte nicht gefunden werden
```

**Ursache:** Chrome MCP wurde nicht aktiviert oder Tab ist geschlossen.

**Fix:**

1. **Claude Code Settings:**
   - Settings → Chrome MCP → "Enabled"
   - Status sollte "Connected" sein

2. **Browser:**
   - Chrome / Edge offen
   - Claude Code Extension aktiv (Chrome: chrome://extensions)

3. **OPC-Tab:**
   - URL enthält `/admin/onpagecomposer`
   - Tab ist NICHT geschlossen/Minimiert

4. **Verifikation:**
   ```
   /jtl-opc status
   → Sollte Chrome MCP Test durchführen
   → Wenn "Tab nicht gefunden" → Schritte 1-3 prüfen
   ```

---

## Zusammenfassung: Fix-Reihenfolge

```
Wenn Portlets unsichtbar nach /jtl-opc add:

1. /jtl-opc status
   → display: none auf einem Portlet?
   
2. Ja → /jtl-opc fix
   → Repariert hidden-*, animation-style, background-flag
   
3. Still unsichtbar?
   → Browser DevTools (F12) öffnen
   → Inspector: .opc-Container Element klicken
   → CSS-Regeln prüfen (ist display:none oder hidden?)
   → Ursache: hidden-* String statt Boolean? animation-style:none?
   → Oder: #main-wrapper:has() CSS-Regel?
   
4. Wenn CSS-Fehler:
   → child-theme/custom.css bearbeiten
   → Version in template.xml hochzählen
   → FTP Upload
   → Admin speichern + Cache leeren
```

---

[← Zurück zu Chrome MCP Integration](Chrome-MCP-Integration) | [Workflow-Beispiele →](Workflow-Beispiele)
