# MGD JTL OPC Skill — Wiki

Willkommen im **offiziellen Wiki** des MGD JTL OPC Skill. Hier findest du alles zur Automatisierung von JTL Shop 5 OnPage Composer (OPC) Seiten via Chrome MCP JavaScript-Injection.

---

## 🚀 Schneller Einstieg

| Seite | Beschreibung |
|-------|-------------|
| [Schnellstart](Schnellstart) | Installation, erstes `/jtl-opc add` Command, häufige Fehler |
| [Sub-Commands Detailliert](Sub-Commands-Detailliert) | Alle 5 Commands mit Beispielen und Optionen |

---

## 🔧 Technische Tiefe

| Seite | Beschreibung |
|-------|-------------|
| [Portlet-Struktur](Portlet-Struktur) | JSON-Format, Property-Typen, Container vs. Text |
| [Fetch-Interceptor Deep-Dive](Fetch-Interceptor) | Wie der Save-Request abgefangen und modifiziert wird |
| [Chrome MCP Integration](Chrome-MCP-Integration) | Tab-Erkennung, JavaScript-Injection, Homepage-Verifikation |

---

## ⚠️ Fallstricke & Lösungen

| Seite | Beschreibung |
|-------|-------------|
| [Fallstricke & Fixes](Fallstricke-und-Fixes) | 7 bekannte OPC-Bugs + Lösungen (mit Kode) |
| [Workflow-Beispiele](Workflow-Beispiele) | 5 realistische Szenarien aus der Praxis |

---

## 📖 Referenz & Troubleshooting

| Seite | Beschreibung |
|-------|-------------|
| [Troubleshooting](Troubleshooting) | Fehlerhafte Portlets, Chrome MCP nicht verbunden, Cache-Probleme |

---

## ✅ Grundregeln (Immer Gültig)

- **Nativer Fetch.** Jede Injektion nutzt `getNativeFetch()` (Iframe). Verhindert Fetch-Chain → Stack Overflow.
- **Property-Typen korrekt.** `hidden-xs: false` (Boolean), `animation-style: ''` (leerer String), `background-flag: 'false'` (String).
- **HTML ist statisch.** Smarty-Variablen `{$ShopHomeURL}` werden NICHT verarbeitet → absolute URLs nutzen.
- **Veröffentlichung ist live.** Kein Entwurf, kein Approval. Direkt nach `/jtl-opc add` / `/jtl-opc replace` live auf der Homepage.
- **Immer Backup.** Admin → System → Verwaltung → Datensicherung. Vor `/jtl-opc replace` essentiell.
- **Session-Tokens redaktiert.** Chrome MCP BLOCKED-Filter: Hex-Strings >32 Zeichen werden entfernt. Niemals Admin-URLs teilen.

---

## 📊 Performance

| Aktion | Dauer | Notes |
|--------|-------|-------|
| Save via Fetch-Interceptor | ~500ms | Synchron, keine Wartezeit |
| Veröffentlich-Button + Modal | ~1.5s | 700ms Delay für Modal |
| Homepage neu laden & Verifikation | ~3s | Abhängig von Shop-Performance |
| **Total `/jtl-opc add` Flow** | **2-5s** | Ende-zu-Ende |

---

## 🔗 Verwandte Projekte

- [MGD-Divi5-Dev](https://github.com/MichaelGahnDESIGN/MGD-Divi5-Dev) — WordPress Divi 5 Skill (ähnliche Architektur)
- [MGD-JTL-Shop-Skill](https://github.com/MichaelGahnDESIGN/MGD-JTL-Shop-Skill) — (geplant) Basis-Skill für JTL Shop 5 (Child-Templates, Plugins, Portlets)

---

## 💡 Häufig Gestellte Fragen

**F: Kann ich OPC-Seiten außer der Startseite (pageKey=1) automatisieren?**  
A: Ja, aber mit manuellem `pageKey` anpassen. Der Skill verarbeitet aktuell Startseite. Custom Pages brauchen andere IDs.

**F: Portlets verschwinden nach Publish — warum?**  
A: 99%: `hidden-xs: 'false'` (String statt Boolean) oder CSS-Regel `#main-wrapper:has()`. Nutze `/jtl-opc status` und `/jtl-opc fix`.

**F: Kann ich Bilder/Videos in Portlets hinzufügen?**  
A: Der Skill unterstützt aktuell nur Text-Portlets (mit HTML). Für Bild/Video Portlets brauchst du manuell ein Custom Portlet via Plugin.

**F: Lädt die Homepage noch schnell nach vielen Portlets?**  
A: Ja. OPC rendert alle Portlets via Smarty. Performance hängt von Portlet-Komplexität ab, nicht von Anzahl.

---

## 🆘 Support & Feedback

- **GitHub Issues:** [MGD-JTL-OPC-Skill/issues](https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill/issues)
- **Dokumentation:** Dieses Wiki
- **Code-Beispiele:** skill/OPC-SKILL.md (1700+ Zeilen)

---

**Skill Version:** 1.0.0  
**JTL Kompatibilität:** Shop 5.0 – 5.7+  
**Letztes Update:** 2026-06-21  
**Repository:** https://github.com/MichaelGahnDESIGN/MGD-JTL-OPC-Skill
