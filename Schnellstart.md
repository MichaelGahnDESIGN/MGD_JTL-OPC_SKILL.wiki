# Schnellstart

## Repository klonen

Laut `README.md` (Abschnitt „Schnellstart"):

```bash
# 1. Clone oder Skill-Verzeichnis
git clone https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill \
  ~/.claude/skills/MGD-JTL-OPC-Skill

# ChatGPT Codex:
git clone https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill \
  ~/.codex/skills/MGD-JTL-OPC-Skill
```

> [!WARNING]
> **⚠️ FALLSTRICK** — Dieser Befehl aus der README nennt den Repository-Namen
> `MGD-JTL-OPC-Skill` (mit Bindestrichen). Der tatsächliche Name auf GitHub
> lautet aber `MGD_JTL-OPC_SKILL` (mit Unterstrichen) — auch die Wiki-Links
> in der README zeigen auf den falschen Namen. Wer den Befehl wörtlich
> kopiert, bekommt einen Fehler, weil die URL nicht existiert. Ersetze
> `MGD-JTL-OPC-Skill` durch `MGD_JTL-OPC_SKILL`.

## Voraussetzungen prüfen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Vor dem ersten Einsatz sicherstellen:
>
> - Chrome MCP ist mit Claude Code / ChatGPT Codex verbunden.
> - Der OPC-Editor ist in einem Browser-Tab offen (URL enthält
>   `/admin/onpagecomposer`).
> - Die Admin-Session ist aktiv (Token in der Editor-URL sichtbar).
> - Ein Backup der Startseite wurde erstellt (Admin → System → Verwaltung →
>   Datensicherung).

## Erster Aufruf

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Beispiel aus `README.md`, um eine neue Sektion vor
> dem bestehenden Homepage-Inhalt einzufügen:
>
> ```text
> /jtl-opc add
>
> Bereich: opc_before_main
> Weise: prepend
>
> Inhalt:
> ## Neue Sommerkollekton 2026
> Entdecke unsere exklusiven Designs für den Sommer.
>
> [Zur Kollektion →](https://example.com/kollektion)
> ```

Die Antwort des Skills sieht dann so aus:

```text
✅ Portlet hinzugefügt (prepend zu opc_before_main)
• Container mit 1 Text-Portlet
• Response: null (Erfolg)
✅ Veröffentlichung gestartet...
✅ Homepage neu geladen (3 Portlets sichtbar)
```

## Wie es weitergeht

Alle fünf Unterbefehle mit Beispielen stehen auf [Befehle](Befehle). Wie der
Skill intern arbeitet, steht auf [Funktionsweise](Funktionsweise). Vor dem
produktiven Einsatz unbedingt [Sicherheit](Sicherheit) lesen.
