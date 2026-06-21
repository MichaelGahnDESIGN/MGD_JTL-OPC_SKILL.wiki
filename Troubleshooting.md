# Troubleshooting — Fehler & Lösungen

Schnelle Lösungen für häufige Fehler beim `/jtl-opc` Skill.

---

## Fehler 1: "OPC-Tab nicht gefunden"

**Message:**
```
❌ OPC-Editor-Tab nicht gefunden
   Bitte öffne: https://deinshop.de/admin/onpagecomposer?...
```

**Ursache:** Chrome MCP kann den OPC-Editor-Tab nicht finden.

**Fix:**
1. ✅ Browser-Tab offen? (https://deinshop.de/admin/onpagecomposer?...)
2. ✅ Chrome MCP aktiviert? (Claude Code Settings → Chrome MCP → Connected)
3. ✅ Admin-Session aktiv? (Nicht abgelaufen)
4. ✅ Chrome/Edge offen? (Nicht Safari oder Firefox)

**Lösung:**
```
Schritt 1: Claude Code neu starten
Schritt 2: OPC-Editor Tab öffnen/aktualisieren
Schritt 3: /jtl-opc status nochmal versuchen
```

---

## Fehler 2: Portlet Ist Nach Publish Unsichtbar

**Beobachtung:** `/jtl-opc add` erfolgreich, aber Homepage zeigt neues Portlet nicht.

**Diagnose:**
```
/jtl-opc status

[Text 0] display: none ⚠️
[Container 1] display: block ✅
```

**Ursache:** Property-Fehler (meist `hidden-xs: 'false'` String statt Boolean).

**Lösung:**
```
/jtl-opc fix

Output:
⚠️  Text[0]: hidden-xs: 'false' → false
✅ Behoben!
```

---

## Fehler 3: "Response: ERROR: ..."

**Message:**
```
❌ OPC Save fehlgeschlagen
   Response: ERROR: Invalid ID format
```

**Ursache:** `/admin/io` Endpoint hat Fehler (meist Session-Token abgelaufen).

**Fix:**
1. ✅ Admin-Session noch aktiv?
2. ✅ Browser-Tab aktualisieren (Strg+R)
3. ✅ Admin neu anmelden

**Lösung:**
```
Admin-Session neu starten:
1. Admin-Panel neu laden (F5)
2. Ggf. neu anmelden
3. /jtl-opc add nochmal versuchen
```

---

## Fehler 4: CSS-Änderungen Nicht Sichtbar

**Beobachtung:** Custom CSS wurde geändert, aber Homepage zeigt alte Stile.

**Diagnose:**
```
Browser DevTools (F12):
Network → custom.css → URL:
  /templates/mytheme/custom.css?v=1.0.6
  
(Aber Version in template.xml ist 1.0.7)
```

**Ursache:** Version nicht hochgezählt oder Cache nicht geleert.

**3-Schritte Fix:**
1. **template.xml Version hochzählen:**
   ```xml
   <Version>1.0.7</Version>
   ```

2. **FTP Upload:**
   ```bash
   # template.xml + custom.css hochladen
   ```

3. **Admin Cache leeren:**
   - Admin → Darstellung → Templates → Speichern
   - Admin → System → Cache → "Gesamten Template-Cache leeren"

**Verifikation:**
```
Browser Hard Refresh (Strg+Shift+R)
URL jetzt: /custom.css?v=1.0.7 ✅
```

---

## Fehler 5: Chrome MCP Verbindung Fehlgeschlagen

**Message:**
```
❌ Chrome MCP connection failed
   Timed out waiting for response
```

**Ursache:** Chrome MCP Verbindung unterbrochen.

**Fix:**
1. ✅ Claude Code neu starten
2. ✅ Browser (Chrome/Edge) neu starten
3. ✅ Claude Code Extensions prüfen (chrome://extensions)

**Lösung:**
```
1. Claude Code schließen (komplett)
2. Browser schließen (komplett)
3. Claude Code neu starten
4. Browser neu starten
5. /jtl-opc status nochmal versuchen
```

---

## Fehler 6: Alle Portlets Verschwinden

**Beobachtung:** War funktionierend, jetzt all Portlets weg.

**Ursache:** Wahrscheinlich CSS-Regel `#main-wrapper:has()` aktiv.

**Diagnose:**
```
/jtl-opc status

CSS-Fehler-Check:
⚠️  CSS-Regel #main-wrapper:has() erkannt
```

**Lösung:**
```
1. custom.css öffnen
2. Suche nach: #main-wrapper:has()
3. Entfernen oder ersetzen:
   
   /* Alt (Problem) */
   #main-wrapper:has(.ct24-hero) > .opc-Container { display: none; }
   
   /* Neu (Fix) */
   #main-wrapper > .opc-Container { width:100%; max-width:100%; }

4. FTP Upload + Cache leeren (siehe Fehler 4)
```

---

## Fehler 7: Portlet Text Zeigt Smarty-Variablen

**Beobachtung:** HTML im Portlet zeigt `{$ShopHomeURL}` wortwörtlich.

**Ursache:** Smarty-Variablen werden in OPC-Text nicht verarbeitet.

**Fix:**
```javascript
// ❌ FALSCH
/jtl-opc add
Inhalt:
<a href="{$ShopHomeURL}">Home</a>

// ✅ RICHTIG
/jtl-opc add
Inhalt:
<a href="https://deinshop.de">Home</a>
```

**Lösung:**
```
Alle Smarty-Variablen durch absolute URLs ersetzen:
- {$ShopHomeURL} → https://deinshop.de/
- {$KontoUrl} → https://deinshop.de/konto/
- etc.
```

---

## Schnell-Checks Vor Jedem `/jtl-opc` Command

```
Bevor du /jtl-opc add/replace/fix ausführst:

☐ OPC-Editor Tab offen?
  → URL enthält /admin/onpagecomposer?

☐ Admin-Session aktiv?
  → OPC-Editor lädt (nicht 403 Fehler)

☐ Chrome MCP verbunden?
  → Claude Code Status: "Connected"

☐ Backup gemacht? (für replace)
  → Admin → System → Datensicherung

☐ HTML richtig formatiert?
  → Absolute URLs statt Smarty-Variablen
  → HTML5 tags: <h2>, <p>, <a>, etc.
```

---

## Wenn Alles Fehlschlägt: Rollback

```
Schritt 1: Manuell in OPC reparieren
  → Admin öffnen
  → OPC-Editor öffnen
  → Fehlerhafte Portlets löschen
  → Speichern + Veröffentlichen

Schritt 2: Oder Backup wiederherstellen
  → Admin → System → Verwaltung → Datensicherung
  → Letzte funktionierende Sicherung auswählen
  → Wiederherstellen

Schritt 3: Fallstricke nachlesen
  → [Fallstricke & Fixes](Fallstricke-und-Fixes)
  → Was waren mögliche Fehler?
```

---

## Support & Feedback

- **GitHub Issues:** [MGD-JTL-OPC-Skill/issues](https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill/issues)
- **Vollständige Doku:** [Home](Home)
- **Fallstricke Guide:** [Fallstricke & Fixes](Fallstricke-und-Fixes)

---

[← Zurück zu Workflow-Beispiele](Workflow-Beispiele) | [Home →](Home)
