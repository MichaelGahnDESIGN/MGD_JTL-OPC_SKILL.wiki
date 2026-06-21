# Schnellstart — MGD JTL OPC Skill

Dein erstes `/jtl-opc` Command in 5 Minuten.

---

## Schritt 1: Installation

### Claude Code (Desktop)

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill \
  ~/.claude/skills/MGD-JTL-OPC-Skill
```

### ChatGPT Codex

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill \
  ~/.codex/skills/MGD-JTL-OPC-Skill
```

---

## Schritt 2: Vorbereitung

1. **Browser:** OPC-Editor öffnen
   ```
   https://deinshop.de/admin/onpagecomposer?token=...&pageKey=1&action=edit
   ```

2. **Chrome MCP:** Aktivieren
   - Claude Code → Settings → Chrome MCP
   - Status: "Connected"

3. **Backup:** Homepage sichern
   - Admin → System → Verwaltung → Datensicherung

---

## Schritt 3: Erstes Command

### Scenario: Neue Sektion hinzufügen

Öffne Claude Code oder ChatGPT Codex und schreib:

```
/jtl-opc add
```

**Input geben:**

```
Bereich: opc_before_main
Weise: prepend

Inhalt:
## 🎉 Sommerkollektion 2026
Entdecke unsere neuen Designs für den Sommer!

[Jetzt shoppen →](https://deinshop.de/kategorie/sommer-2026)
```

**Was passiert:**
```
✅ Chrome Tab gefunden (/onpagecomposer)
✅ Portlets gebaut (Container > Text)
✅ Fetch-Interceptor installiert
✅ opc.page.save() getriggert
✅ Request abgefangen & modifiziert
✅ Response: "null" (Erfolg)
✅ Veröffentlich-Button geklickt
✅ Modal bestätigt (700ms Delay)
✅ Homepage neu geladen
✅ 2 Portlets sichtbar ✅
```

---

## Schritt 4: Verifikation

Die Homepage sollte jetzt die neue Sektion zeigen. Wenn nicht:

### ❌ Portlet unsichtbar?
```
/jtl-opc status
```

Output zeigt: `display: none` auf einem Portlet?
→ Wahrscheinlich `hidden-xs: 'false'` (String statt Boolean)

**Fix:**
```
/jtl-opc fix
```

### ❌ Chrome MCP nicht verbunden?
- Claude Code neustarten
- Chrome MCP in Settings erneut aktivieren

### ❌ OPC-Tab nicht gefunden?
- Stelle sicher, dass der OPC-Editor Tab offen ist
- URL muss `/onpagecomposer` enthalten

---

## Häufige Fehler (Erste Versuche)

| Fehler | Grund | Fix |
|--------|-------|-----|
| "OPC-Tab nicht gefunden" | Chrome MCP Verbindung fehlt | Chrome MCP aktivieren, Tab öffnen |
| Portlet nach Publish unsichtbar | `hidden-xs: 'false'` (String) | `/jtl-opc fix` |
| Text-Inhalt mit `{$Variablen}` | Smarty wird nicht verarbeitet | Absolute URLs nutzen |
| CSS-Änderungen nicht sichtbar | Cache nicht geleert | Cache-Busting durchführen |

---

## Nächste Schritte

- **Mehr Commands:** [Sub-Commands Detailliert](Sub-Commands-Detailliert)
- **Portlet-Format verstehen:** [Portlet-Struktur](Portlet-Struktur)
- **Fehlerbehandlung:** [Troubleshooting](Troubleshooting)
- **Realistische Workflows:** [Workflow-Beispiele](Workflow-Beispiele)

---

## Tipps für Anfänger

✅ **Immer mit `prepend` starten** — Alte Inhalte bleiben sichtbar, neuer Content oben
✅ **Nach jedem Command `/jtl-opc status` prüfen** — Portlet-Anzahl verifizieren
✅ **Keinen `replace` ohne Backup** — Einfach zu viel auf einmal weg
✅ **HTML nutzen für Styling** — `<h2>`, `<p>`, `<strong>`, `<a>` alle möglich
✅ **Absolute URLs in Links** — `https://deinshop.de/...` nicht `{$ShopHomeURL}`

---

**Geschafft!** Du kannst jetzt OPC-Seiten automatisieren. 🚀
