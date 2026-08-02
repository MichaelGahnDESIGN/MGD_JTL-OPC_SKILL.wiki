# MGD JTL OPC Skill

Ein Skill für **Claude Code** und **ChatGPT Codex**, der Seiten des
**JTL Shop 5 OnPage Composer (OPC)** automatisiert befüllt und veröffentlicht
— über JavaScript-Injection per **Chrome MCP**, ohne manuelles Klicken im
OPC-Editor.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Der Skill verändert die Live-Website direkt. Es
> gibt keinen Entwurfs- oder Freigabe-Modus: Veröffentlichen bedeutet sofort
> sichtbar für Kunden. Siehe [Sicherheit](Sicherheit), bevor du ihn zum
> ersten Mal einsetzt.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Der Befehl heißt `/jtl-opc`, mit fünf
> Unterbefehlen: `add`, `replace`, `fix`, `publish`, `status`. Details auf
> [Befehle](Befehle).

## Für wen ist der Skill gedacht

- JTL-Shop-5-Betreiber, die regelmäßig Homepage-Inhalte via OPC aktualisieren
- Agenturen mit mehreren JTL-Kunden und wiederkehrenden OPC-Änderungen
- Entwickler, die OPC-Automation in ihre Workflows integrieren wollen
- Marketer, die schnell neue Sektionen auf der Homepage testen möchten

## Voraussetzungen

| Voraussetzung | Bedeutung |
| --- | --- |
| Claude Code oder ChatGPT Codex | installiert und einsatzbereit |
| Chrome MCP | verbunden (Desktop-App) |
| OPC-Editor-Tab offen | URL enthält `/admin/onpagecomposer` |
| Admin-Session aktiv | Token in der Editor-URL sichtbar |
| Homepage-Backup vorhanden | vor dem ersten Einsatz erstellt |

## Was der Skill macht

Der Skill baut Portlet-Strukturen (Container + Text) aus Markdown/HTML,
installiert einen Fetch-Interceptor im Browser, löst `opc.page.save()` aus,
fängt den dabei gesendeten Request ab, verändert ihn und veröffentlicht
anschließend über den OPC-Editor-Button. Die technischen Details dazu stehen
auf [Funktionsweise](Funktionsweise).

## Seiten in diesem Wiki

- [Schnellstart](Schnellstart) — Installation und erster Aufruf
- [Befehle](Befehle) — die fünf Unterbefehle im Detail, mit Beispielen
- [Funktionsweise](Funktionsweise) — Fetch-Interceptor, Portlet-Builder,
  Chrome-MCP-Integration
- [Fallstricke und Fehlerbehebung](Fallstricke-und-Fehlerbehebung) — im Repo
  dokumentierte Probleme und ihre Lösungen
- [Sicherheit](Sicherheit) — Backup, Staging, Session-Tokens, Live-Publish

## Die wichtigsten Dateien

| Datei | Zweck |
| --- | --- |
| `.claude/commands/jtl-opc.md` | Befehlsdefinition für Claude Code (`/jtl-opc`). |
| `.codex/commands/jtl-opc.md` | Befehlsdefinition für ChatGPT Codex (identisch zur Claude-Variante). |
| `skill/OPC-SKILL.md` | Vollständige technische Implementierung: alle Unterbefehle, Portlet-Builder, Interceptor-Logik. |
| `README.md` | Öffentliche Kurzerklärung für GitHub. |
| `CHANGELOG.md` | Versionshistorie. |
| `IMPRESSUM.md` | Angaben gemäß § 5 DDG. |

## Nächster sinnvoller Schritt

Für den Einstieg mit [Schnellstart](Schnellstart) beginnen.
