# Workflow-Beispiele — 5 Realistische Szenarien

Komplette, praxisgetestete Workflows aus echtem OPC-Einsatz.

---

## Workflow 1: Neue Sektion Schnell Hinzufügen

**Szenario:** Marketer will neue Produktkategorie auf Homepage bewerben. Schnell, einfach, sicher.

**Schritte:**

```
1. OPC-Editor öffnen
   https://deinshop.de/admin/onpagecomposer?...

2. Claude Code:
   /jtl-opc add
   
   Bereich: opc_before_main
   Weise: prepend
   
   Inhalt:
   ## 🎉 Neue Kategorie: Premium Electronics
   Exklusive High-End Geräte jetzt im Shop.
   
   ✨ Kabellose Kopfhörer  
   📷 Digitale Kameras  
   ⌚ Smart Watches
   
   [Zur Kategorie →](https://deinshop.de/kategorie/premium-electronics)

3. Warten Sie auf Erfolgsmeldung (2-5s)

4. Homepage neu laden → Neue Sektion oben!
```

**Ergebnis:**
```
✅ Portlet hinzugefügt (prepend zu opc_before_main)
✅ Response: null (Erfolg)
✅ Homepage neu geladen (4 Portlets sichtbar)
```

**Rollback (Falls Fehler):**
```
Admin → OPC-Editor → Container löschen → Speichern
(Oder: Backup wiederherstellen)
```

---

## Workflow 2: Homepage Komplett Redesignen

**Szenario:** Shop braucht kompletten Relaunch. Alles neu gestalten, alte Inhalte behalten zur Referenz.

**Schritte:**

```
1. Backup machen
   Admin → System → Datensicherung

2. Neue Inhalte testen mit prepend
   /jtl-opc add
   Weise: prepend
   
   Inhalt: (Neue Hero-Sektion)
   
3. Nach Verifikation: Alles alte raus
   /jtl-opc replace
   
   Inhalt: (Komplett neuer Inhalt)
   
4. Verschiedene Szenarien testen
   /jtl-opc status  → Alle Portlets sichtbar?
   /jtl-opc fix     → Property-Fehler?
   
5. Live gehen!
```

**Zeitaufwand:** 30 Minuten (Design), 5 Minuten (OPC-Automation)

**Sicherheit:**
- Backup vor `/jtl-opc replace` ✅
- Mit `prepend` testen vor `replace` ✅
- `/jtl-opc status` prüfen ✅

---

## Workflow 3: Fehlerhafte Portlets Reparieren

**Szenario:** Alte Portlets (vor MGD Skill) wurden manuell in OPC erstellt. Einige verschwinden.

**Diagnose & Fix:**

```
1. Problem erkennen
   Marketer: "Warum sind meine Portlets weg?"
   
2. Status prüfen
   /jtl-opc status
   
   Output:
   [Container 0] display: block ✅
   [Text 1] display: none ⚠️  ← Problem!
   [Container 2] display: block ✅

3. Automatisch reparieren
   /jtl-opc fix
   
   Output:
   ⚠️  Text[1]: hidden-xs: 'false' (String) → false (Boolean)
   ✅ 1 Fehler behoben

4. Verifizieren
   Homepage neu laden → Alle Portlets sichtbar ✅
```

**Zeitaufwand:** <1 Minute

---

## Workflow 4: A/B Testing: Zwei Versionen

**Szenario:** Marketer will zwei Textvarianten testen. Welche performt besser?

**Schritt 1: Version A**

```
/jtl-opc add
Weise: prepend

Inhalt:
## Version A: Preis fokussiert
🔥 Jetzt 50% Rabatt auf alle Artikel!
Nur noch heute verfügbar.
```

**Live für 48 Stunden → Conversion-Rate messen**

**Schritt 2: Version B**

```
/jtl-opc replace

Inhalt:
## Version B: Qualität fokussiert
✨ Premium-Qualität zum fairen Preis
Handgeprüfter Versand in 24h.
```

**Live für weitere 48 Stunden → Conversion-Rate messen**

**Ergebnis:** Welche Version besser? → Beste beibehalten.

**Hinweis:** Braucht Analytics-Setup (Google Analytics / Conversion-Tracking)

---

## Workflow 5: Saisonale Inhalte Automatisieren

**Szenario:** Zu bestimmten Zeiten sollen andere Inhalte angezeigt werden (Weihnachten, Sommer, etc).

**Skript-Idee** (mit Cron-Job):

```bash
#!/bin/bash

# Täglich 00:00 Uhr ausführen

CURRENT_MONTH=$(date +%m)

if [ "$CURRENT_MONTH" == "12" ]; then
  # Dezember: Weihnacht-Content
  curl -X POST "http://localhost:3000/api/jtl-opc" \
    -H "Content-Type: application/json" \
    -d '{"command":"replace", "content":"## 🎄 Weihnachts-Special ..."}'
    
elif [ "$CURRENT_MONTH" == "06" ] || [ "$CURRENT_MONTH" == "07" ] || [ "$CURRENT_MONTH" == "08" ]; then
  # Sommer: Sommer-Content
  curl -X POST "http://localhost:3000/api/jtl-opc" \
    -H "Content-Type: application/json" \
    -d '{"command":"replace", "content":"## ☀️ Sommer-Kollektion ..."}'
    
else
  # Standard-Content
  curl -X POST "http://localhost:3000/api/jtl-opc" \
    -H "Content-Type: application/json" \
    -d '{"command":"replace", "content":"## Willkommen im Shop ..."}'
fi
```

**Umsetzung:**
1. API-Wrapper um `/jtl-opc` bauen (Node.js / Python)
2. Cron-Job einrichten (`/etc/crontab`)
3. Täglich automatisch wechseln

---

## Workflow Vergleich: Schnelligkeit vs. Sicherheit

```
                    Schnellig Keit    Sicherheit      Best For
────────────────────────────────────────────────────────────────
/jtl-opc add        ⭐⭐⭐⭐⭐     ⭐⭐⭐⭐⭐     Neue Inhalte
(prepend)                                               (sicher!)

/jtl-opc add        ⭐⭐⭐⭐⭐     ⭐⭐⭐⭐      Alte Inhalte
(append)                                               unten hinzufügen

/jtl-opc replace    ⭐⭐⭐⭐⭐     ⭐⭐          Kompletter
                                                      Relaunch
                                                      (risky!)

Manual OPC Editor   ⭐⭐           ⭐⭐⭐⭐⭐     Fine-Tuning
                    (langsam)                          & Testing
```

---

## Best Practices Across Alle Workflows

✅ **Immer mit prepend starten** — Sicherheit zuerst  
✅ **Nach jedem Command `/jtl-opc status` prüfen** — Verifikation  
✅ **Backup vor `/jtl-opc replace`** — Risiko minimieren  
✅ **Neue Portlets im Editor testen** — Bevor sie live gehen  
✅ **Absolute URLs in Links** — Keine Smarty-Variablen  
✅ **Cache nach CSS-Changes leeren** — Änderungen sichtbar machen  

---

## Troubleshooting Während Workflows

| Problem | Workflow beeinträchtigt? | Lösung |
|---------|------------------------|---------|
| Portlet unsichtbar | Ja | `/jtl-opc fix` oder Workflow abbrechen |
| Chrome MCP nicht verbunden | Ja | Neu starten oder manuell in Editor machen |
| CSS zeigt Änderungen nicht | Nein | Später mit Cache-Busting beheben |
| Modal bestätigt nicht | Ja | Manuell in OPC klicken |

---

[← Zurück zu Fallstricke](Fallstricke-und-Fixes) | [Home →](Home)
