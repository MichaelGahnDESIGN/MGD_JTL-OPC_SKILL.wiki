# Befehle

Der Skill kennt fünf Unterbefehle, alle über `/jtl-opc <unterbefehl>`
aufgerufen. Quelle: `.claude/commands/jtl-opc.md` (identisch mit
`.codex/commands/jtl-opc.md`).

| Befehl | Aktion |
| --- | --- |
| `/jtl-opc add` | Neue Portlets hinzufügen (prepend/append) |
| `/jtl-opc replace` | Alle Portlets in einem Bereich ersetzen |
| `/jtl-opc fix` | Property-Typen reparieren (häufige Fehler) |
| `/jtl-opc publish` | Nur veröffentlichen (ohne zu speichern) |
| `/jtl-opc status` | Portlet-Anzahl und Sichtbarkeit prüfen |

## `/jtl-opc add`

Fügt neue Portlets voran (prepend) oder hinten an (append), ohne bestehende
Inhalte zu löschen.

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> /jtl-opc add
>
> Bereich: opc_before_main (oder: opc_content)
> Weise: prepend (oder: append)
>
> Portlet-Struktur (Markdown oder HTML):
> # Neue Sektion
> Dies ist ein Beispiel-Text mit **Fettdruck** und [Links](https://example.com).
>
> - Punkt 1
> - Punkt 2
> - Punkt 3
> ```

Ablauf laut Befehlsdefinition: Text wird in Container- und Text-Portlet
konvertiert, der Fetch-Interceptor wird installiert, `opc.page.save()` wird
ausgelöst, der Interceptor fängt den `/admin/io`-Request ab und verändert
das Portlet-Array, danach wird der Veröffentlichen-Button geklickt und das
Bestätigungs-Modal bestätigt.

## `/jtl-opc replace`

Ersetzt **alle** Portlets in einem Bereich vollständig — bestehende Inhalte
werden dabei gelöscht.

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut README ist `add` mit `prepend`/`append` „sicher"
> (alte Inhalte bleiben erhalten), während `replace` als „risky" eingestuft
> wird: alle bisherigen Portlets im gewählten Bereich sind danach weg, und
> die Veröffentlichung erfolgt automatisch — es gibt keinen Bestätigungs-
> dialog auf Skill-Ebene, der das noch abfängt.

```text
/jtl-opc replace

Bereich: opc_before_main
Modus: replace

Neue Struktur:
## Neue Startseite

Dies wird der einzige Inhalt im opc_before_main-Bereich.
```

## `/jtl-opc fix`

> [!NOTE]
> **👤 FÜR ENTWICKLER** — `fix` ist der empfohlene erste Schritt, wenn ein
> Portlet nach dem Speichern unsichtbar ist. Die Ursache liegt fast immer in
> einem falschen Property-Typ (String statt Boolean), nicht im Inhalt
> selbst.

Prüft und repariert Property-Typen aller Portlets:

```text
hidden-xs/sm/md/lg    → Boolean false (niemals String 'N' oder 'false')
animation-style       → '' (leerer String, niemals 'none')
background-flag       → String 'false' (nicht Boolean)
boxed                 → Boolean true
```

Beispielausgabe:

```text
✅ Property-Audit gestartet...
⚠️  Container[0]: animation-style war 'none' → repariert zu ''
✅ 3 Portlets überprüft, 1 Fehler behoben
✅ Veröffentlichung nach Reparatur
```

## `/jtl-opc publish`

Veröffentlicht nur, ohne vorher zu speichern — gedacht für bereits
gespeicherte Entwürfe. Klickt den Veröffentlichen-Button, bestätigt nach
700 ms das Modal und lädt die Homepage neu.

## `/jtl-opc status`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — `status` verändert nichts und eignet sich deshalb
> als risikoloser Diagnoseschritt vor oder nach `add`/`replace`/`fix`, um zu
> prüfen, ob Portlets tatsächlich sichtbar sind.

Prüft Portlet-Anzahl, Sichtbarkeit und bekannte CSS-Probleme:

```text
📊 OPC-Status:

opc_before_main:
  • 4 Portlets geladen
  • [Container] display: block ✅
  • [Text] display: block ✅
  • [Text] display: none ⚠️  (hidden-sm wahrscheinlich)
  • [Container] display: block ✅

opc_content:
  • 0 Portlets
  • (Bereich leer)

CSS-Fehler-Check:
  ✅ Keine #main-wrapper:has()-Regeln erkannt
  ✅ Alle .opc-Container auf display:block
```

## Portlet-Struktur (intern)

Der Skill konvertiert Text-Eingaben in diese JSON-Struktur:

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Aus `.claude/commands/jtl-opc.md`. Nützlich, um zu
> verstehen, was im Hintergrund gespeichert wird.
>
> ```json
> {
>   "class": "Container",
>   "title": "Container",
>   "properties": {
>     "min-height": 0,
>     "boxed": true,
>     "background-flag": "false",
>     "hidden-xs": false,
>     "hidden-sm": false,
>     "hidden-md": false,
>     "hidden-lg": false,
>     "animation-style": "",
>     "color": "",
>     "background-color": ""
>   },
>   "subareas": {
>     "container": {
>       "id": "container",
>       "content": [
>         {
>           "class": "Text",
>           "title": "Rich Text",
>           "properties": {
>             "text": "<h2>Titel</h2><p>Absatz...</p>",
>             "hidden-xs": false,
>             "animation-style": ""
>           },
>           "subareas": {}
>         }
>       ]
>     }
>   }
> }
> ```

Details zu den technischen Mechanismen dahinter (Fetch-Interceptor,
Portlet-Builder, Chrome-MCP-Anbindung) stehen auf
[Funktionsweise](Funktionsweise).
