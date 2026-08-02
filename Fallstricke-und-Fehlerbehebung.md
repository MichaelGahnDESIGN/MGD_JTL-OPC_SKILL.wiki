# Fallstricke und Fehlerbehebung

Diese Seite fasst zusammen, was im Repository (`README.md` und
`.claude/commands/jtl-opc.md`) als bekanntes, bereits gelöstes Problem
dokumentiert ist.

## Kritische Fallstricke

| Fallstrick | Symptom | Fix |
| --- | --- | --- |
| `hidden-xs: 'false'` (String statt Boolean) | Portlet auf Mobile unsichtbar | `/jtl-opc fix` |
| `animation-style: 'none'` (String) | Portlet versteckt (CSS-Klasse `wow none`) | `/jtl-opc fix` |
| CSS-Regel `#main-wrapper:has()` | Alle OPC-Container versteckt | CSS-Regel entfernen |
| Smarty-Variable `{$ShopHomeURL}` im HTML | Variable nicht ersetzt, `{$...}` bleibt sichtbar | Absolute URLs verwenden |
| CSS-Cache nicht geleert | CSS-Änderungen nicht sichtbar | Cache-Busting durchführen (siehe unten) |
| Fetch-Interceptor-Kette | JavaScript-Absturz nach mehreren Läufen | Nativen Fetch via Iframe holen (siehe [Funktionsweise](Funktionsweise)) |

> [!WARNING]
> **⚠️ FALLSTRICK** — Property-Typen unterscheiden sich je nach Feld:
> `hidden-xs` muss ein **Boolean** `false` sein, `background-flag` dagegen
> ein **String** `'false'`. Wird das verwechselt, bleibt der Fehler beim
> Blick in den Editor unsichtbar — das Portlet wirkt normal, ist aber auf
> bestimmten Geräten ausgeblendet.

## Smarty-Variablen funktionieren nicht

> [!WARNING]
> **⚠️ FALLSTRICK** — OPC speichert eingegebenes HTML statisch in der
> Datenbank. Smarty-Variablen wie `{$ShopHomeURL}` werden dabei **nicht**
> ersetzt und erscheinen wörtlich auf der Seite. Immer absolute URLs
> verwenden, zum Beispiel:
>
> ```html
> <a href="https://meinshop.de/produkte">Produkte</a>
> ```

## CSS-Cache-Busting

Laut `skill/OPC-SKILL.md` hängt JTL eine Versionsnummer (z. B. `?v=1.0.6`)
an CSS-URLs an. Wird nur die CSS-Datei geändert, ohne diese Version
hochzuzählen, bleibt die URL identisch und Browser laden weiterhin die alte,
gecachte Datei.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Vier Schritte, laut Quelle notwendig, um eine
> CSS-Änderung sichtbar zu machen:
>
> 1. `template.xml`: `<Version>` hochzählen (z. B. `1.0.6` → `1.0.7`)
> 2. `template.xml` und `custom.css` per FTP hochladen
> 3. Admin → Darstellung → Templates → Speichern (JTL aktualisiert die
>    Datenbank)
> 4. Admin-Cache leeren

## Troubleshooting-Tabelle

Aus `README.md` und `.claude/commands/jtl-opc.md` (beide Quellen stimmen
inhaltlich überein):

| Problem | Ursache | Fix |
| --- | --- | --- |
| „OPC-Tab nicht gefunden" | Chrome MCP nicht verbunden oder falscher Tab offen | Chrome MCP aktivieren, Tab mit `/onpagecomposer` öffnen |
| Portlet unsichtbar nach Save | `hidden-xs: 'false'` oder `animation-style: 'none'` | `/jtl-opc fix` |
| CSS-Änderungen nicht sichtbar | Cache nicht geleert oder Version nicht hochgezählt | Cache-Busting-Schritte oben durchführen |
| Response „ERROR: ..." | Fehler bei `/admin/io` | Admin → System → Logs prüfen |
| Chrome-Tab reagiert nicht | Browser-Tab hängt | Tab neu laden oder Chrome MCP neu verbinden |
| Veröffentlich-Button nicht geklickt | Modal erschien nicht | Auf JavaScript-Fehler im OPC-Editor prüfen |

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Zeile „Response: ERROR: ..." → Admin-Logs
> prüfen ist der einzige Fall in dieser Tabelle, der sich nicht mit einem
> Skill-Befehl beheben lässt. Hier ist ein Blick in Admin → System →
> Fehler-Logs nötig.

Mehr zu Backups, Staging und dem Umgang mit Session-Tokens steht auf
[Sicherheit](Sicherheit).
