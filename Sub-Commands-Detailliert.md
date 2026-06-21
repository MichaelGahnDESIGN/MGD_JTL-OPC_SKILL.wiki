# Sub-Commands Detailliert

Alle 5 Commands mit Beispielen, Optionen und Output.

---

## `/jtl-opc add` — Portlets Hinzufügen

Neue Portlets zu Homepage hinzufügen (prepend oder append zu bestehendem Inhalt).

### Syntax

```
/jtl-opc add

Bereich: opc_before_main (oder: opc_content)
Weise: prepend (oder: append)

Inhalt: (Markdown oder HTML)
```

### Parameter

| Parameter | Optionen | Beschreibung |
|-----------|----------|-------------|
| **Bereich** | `opc_before_main` / `opc_content` | Welcher OPC-Bereich? |
| **Weise** | `prepend` / `append` | Oben (neu zuerst) oder unten (neu zuletzt) |
| **Inhalt** | Markdown oder HTML | Der Text-Inhalt des Portlets |

### Beispiele

#### Beispiel 1: Sektion prepend (oben hinzufügen)

```
/jtl-opc add

Bereich: opc_before_main
Weise: prepend

Inhalt:
## Neue Kategorien
Entdecke unsere neuen Produktkategorien!

- Elektronik
- Fashion
- Zubehör
```

**Output:**
```
✅ Portlet hinzugefügt (prepend zu opc_before_main)
• Container mit 1 Text-Portlet
• HTML: <h2>Neue Kategorien</h2><p>...</p><ul>...
• Response: null (Erfolg)
✅ Veröffentlichung gestartet...
✅ Homepage neu geladen (4 Portlets sichtbar)
```

#### Beispiel 2: Mit Link (append)

```
/jtl-opc add

Bereich: opc_before_main
Weise: append

Inhalt:
### Limited Time Offer
Nur heute: **30% Rabatt** auf alle Artikel!

[Zum Angebot →](https://example.com/sale)
```

---

## `/jtl-opc replace` — Portlets Ersetzen

Alle Portlets in einem Bereich komplett ersetzen (WARNUNG: alte Inhalte weg!).

### Syntax

```
/jtl-opc replace

Bereich: opc_before_main
Inhalt: (neue Portlets)
```

### Unterschied zu "add"

```
/jtl-opc add (prepend):
  [NEU] [ALT1] [ALT2] [ALT3]

/jtl-opc replace:
  [NEU]  (ALT1, ALT2, ALT3 gelöscht!)
```

### Beispiel

```
/jtl-opc replace

Bereich: opc_before_main

Inhalt:
# Willkommen auf unserem neuen Shop
Dies ist der vollständig neue Inhalt der Startseite.

Alle alten Inhalte wurden ersetzt.
```

**Warnung in Output:**
```
⚠️  WARNUNG: REPLACE überschreibt ALLE bestehenden Portlets!
   Alte Anzahl: 3
   Neue Anzahl: 1
✅ Fortfahren? (Automatisch bestätigt nach 5s)
```

---

## `/jtl-opc fix` — Property-Typen Reparieren

Häufige Fehler in Property-Typen automatisch reparieren.

### Syntax

```
/jtl-opc fix
```

Keine Parameter. Skill prüft alle Portlets auf der Homepage.

### Was wird geprüft?

```javascript
hidden-xs / hidden-sm / hidden-md / hidden-lg
  → MUSS sein: false (Boolean)
  → WIRD gefixt: 'false' (String) → false
  → WIRD gefixt: true → false
  → WIRD gefixt: 'N' / 'Y' → false

animation-style
  → MUSS sein: '' (leerer String)
  → WIRD gefixt: 'none' → ''
  → WIRD gefixt: 'fade' → ''

background-flag
  → MUSS sein: 'false' (String!)
  → WIRD gefixt: false (Boolean) → 'false'

boxed (Container nur)
  → MUSS sein: true (Boolean)
  → WIRD gefixt: 'true' (String) → true
```

### Beispiel Output

```
✅ Property-Audit gestartet...

Portlet 0 (Container):
  ⚠️  animation-style: 'none' → ''
  ⚠️  boxed: 'true' (String) → true
  ✅ hidden-* OK

Portlet 1 (Text):
  ⚠️  hidden-xs: 'false' (String) → false
  ⚠️  hidden-md: true → false
  ✅ animation-style OK

✅ 2 Portlets überprüft, 4 Fehler behoben
✅ Speichern & Veröffentlichung nach Reparatur
✅ Homepage neu geladen (2 Portlets sichtbar ✅)
```

---

## `/jtl-opc publish` — Nur Veröffentlichen

Entwürfe veröffentlichen, ohne vorher zu speichern. Nützlich wenn du bereits Portlets im Editor hast und nur publishen willst.

### Syntax

```
/jtl-opc publish
```

Keine Parameter.

### Ablauf

1. Veröffentlich-Button wird geklickt
2. Nach 700ms Modal bestätigt ("Übernehmen")
3. Homepage wird neu geladen
4. Portlet-Anzahl wird verifiziert

### Beispiel

```
/jtl-opc publish

✅ Veröffentlich-Button gefunden
✅ Modal erschienen
✅ "Übernehmen" geklickt (nach 700ms)
✅ Homepage neu geladen
✅ 3 Portlets sichtbar ✅
```

---

## `/jtl-opc status` — Status Prüfen

Aktuellen OPC-Status prüfen: Portlet-Anzahl, Visibility, CSS-Fehler.

### Syntax

```
/jtl-opc status
```

Keine Parameter.

### Beispiel Output

```
📊 OPC-Status:

opc_before_main:
  • 4 Portlets geladen
  • [Container 0] display: block ✅
  • [Text 0] display: block ✅
  • [Container 1] display: none ⚠️
    → Grund: wahrscheinlich hidden-xs: 'false' (String)
  • [Text 1] display: block ✅

opc_content:
  • 0 Portlets
  • (Bereich leer)

CSS-Fehler-Check:
  ✅ Keine problematischen CSS-Regeln erkannt
  ✅ Alle sichtbaren .opc-Container auf display: block
  ✅ Keine opc-hidden-* Klassen mit display:none

Empfohlene Nächste Schritte:
  1. Container 1 hat display:none → `/jtl-opc fix` aufrufen
  2. Nach Fix: `/jtl-opc status` erneut prüfen
```

---

## Vergleich: Wann welcher Command?

```
Scenario                      Command         Hinweis
─────────────────────────────────────────────────────────────
Neue Sektion oben            /jtl-opc add    prepend
Neue Sektion unten           /jtl-opc add    append
Alles ersetzen (risky!)      /jtl-opc replace  Backup vorher!
Portlets unsichtbar?         /jtl-opc fix    Property-Fehler?
Im Editor – nur publish      /jtl-opc publish Ohne zu speichern
Anzahl/Fehler prüfen         /jtl-opc status Diagnose
```

---

## Performance & Limits

| Aktion | Dauer | Notes |
|--------|-------|-------|
| `/jtl-opc add` | 2-5s | Abhängig von Portlet-Größe |
| `/jtl-opc replace` | 2-5s | Identisch mit add |
| `/jtl-opc fix` | 1-3s | Schneller (kein Publish) |
| `/jtl-opc publish` | 2-3s | Veröffentlichung + Reload |
| `/jtl-opc status` | <1s | Nur Diagnose, keine Änderungen |

---

## Best Practices

✅ **Mit `add` & `prepend` starten** — Sicherheit zuerst  
✅ **Nach jedem Command `/jtl-opc status` prüfen** — Verifizierung  
✅ **Kein `replace` ohne Backup** — Nur wenn sicher  
✅ **Bei Fehlern `/jtl-opc fix` nutzen** — Behebt 90% der Probleme  
✅ **HTML für Styling** — Markdown wird zu HTML konvertiert  

---

[← Zurück zu Home](Home) | [Portlet-Struktur →](Portlet-Struktur)
