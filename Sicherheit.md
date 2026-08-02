# Sicherheit

Dieser Skill automatisiert **direkte Live-Änderungen** an der Shop-Homepage.
Es gibt keinen Entwurfs- oder Freigabe-Workflow: Veröffentlichen bedeutet
sofort sichtbar für jeden Besucher.

> [!WARNING]
> **⚠️ FALLSTRICK** — Sowohl `/jtl-opc add` als auch `/jtl-opc replace`
> veröffentlichen laut Ablaufbeschreibung automatisch im Anschluss ans
> Speichern. Es gibt keinen Zwischenschritt, der vor dem Live-Gang noch
> einmal bestätigt.

## Grundregeln aus der README

- Immer ein Backup der Startseite anlegen, bevor `/jtl-opc add` oder
  `/jtl-opc replace` zum ersten Mal verwendet wird (Admin → System →
  Verwaltung → Datensicherung).
- Wenn möglich, neue Inhalte zuerst mit `/jtl-opc add` (prepend) testen —
  alte Inhalte bleiben dabei erhalten. Erst nach Prüfung mit
  `/jtl-opc replace` ersetzen.
- Keine Reports mit der Admin-URL teilen, auch wenn Session-Tokens
  automatisch redaktiert werden.
- HTML ist statisch: Smarty-Variablen wie `{$ShopHomeURL}` werden nicht
  verarbeitet — absolute URLs verwenden (siehe
  [Fallstricke und Fehlerbehebung](Fallstricke-und-Fehlerbehebung)).

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Reihenfolge „erst `add` mit `prepend` testen,
> dann bei Bedarf mit `replace` ersetzen" ist keine Automatik des Skills,
> sondern eine im README empfohlene Vorgehensweise. Der Skill selbst prüft
> nicht, ob vorher schon getestet wurde.

## Session-Tokens

Chrome MCP blockiert JavaScript-Rückgaben, die lange Hex-Strings enthalten
(typischerweise Admin-Tokens). Der Skill filtert diese automatisch heraus,
bevor eine Ausgabe erscheint — siehe technische Details auf
[Funktionsweise](Funktionsweise).

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Auch mit aktivem Filter gilt: keine Screenshots
> oder Kopien der Admin-URL (sie enthält das Session-Token) in Reports,
> Tickets oder Chatverläufen weitergeben.

## Was der Skill laut README „immer tut"

- Keine echten Daten in Requests sichtbar — Session-Tokens redaktiert
- Immer nativen Fetch nutzen, um eine Fetch-Chain durch das Iframe zu
  vermeiden
- Portlet-Property-Typen korrekt setzen (`hidden-xs: false` als Boolean,
  nie als String)
- HTML als statisch behandeln (keine Smarty-Verarbeitung)
- Veröffentlichung ist direkt live — kein Entwurf, kein Approval
- Vor neuen Portlets immer ein Homepage-Backup verlangen

Zurück zur Übersicht: [Home](Home).
