# Funktionsweise

Technischer Hintergrund für alle Unterbefehle. Quelle: `skill/OPC-SKILL.md`.

## Gesamtablauf

```text
Nutzer: /jtl-opc add
  ↓
Skill: Chrome MCP tabs_context finden (OPC-Editor-Tab)
  ↓
Skill: JS injizieren (Portlet-Builder + Fetch-Interceptor)
  ↓
Skill: opc.page.save() triggern
  ↓
Interceptor: /admin/io Request abfangen & modifizieren
  ↓
Skill: Veröffentlich-Button + Modal-Bestätigung
  ↓
Skill: Homepage neu laden & Status verifizieren
  ↓
Output: Erfolgsmeldung + Portlet-Anzahl
```

## Chrome-MCP-Integration

Der Skill nutzt Chrome-MCP-Werkzeuge, um den offenen OPC-Editor-Tab zu
finden, JavaScript hineinzuspritzen und anschließend die Homepage zu
überprüfen.

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Tab-Erkennung laut `skill/OPC-SKILL.md`:
>
> ```javascript
> const response = await chromeMcp.tabs_context();
> const allTabs = response.tabs;
>
> const opcTab = allTabs.find(t =>
>   t.url && t.url.includes('/admin/onpagecomposer')
> );
>
> if (!opcTab) {
>   throw new Error(
>     'OPC-Editor-Tab nicht gefunden.\n' +
>     'Bitte öffne: https://meinshop.de/admin/onpagecomposer?...\n' +
>     'Tabs aktuell: ' + allTabs.map(t => t.title).join(', ')
>   );
> }
> ```
>
> Verwendete Werkzeuge: `mcp__claude-in-chrome__tabs_context_mcp` zum Finden
> des Tabs, `mcp__claude-in-chrome__browser_evaluate` zum Injizieren von
> JavaScript.

## Portlet-Builder

Zwei Funktionen bauen die JSON-Struktur, die OPC erwartet: `mkT()` für ein
Text-Portlet, `mkC()` für ein Container-Portlet, das Text-Portlets
enthält. Beide setzen alle `hidden-*`-Eigenschaften standardmäßig auf
`false` (Boolean) und `animation-style` auf einen leeren String — siehe
[Fallstricke und Fehlerbehebung](Fallstricke-und-Fehlerbehebung) für den
Grund.

## Der Fetch-Interceptor

Das Kernstück des Skills: Statt den OPC-Editor per Klick zu bedienen, fängt
der Skill den Netzwerk-Request ab, den `opc.page.save()` ohnehin auslöst,
und verändert dessen Inhalt, bevor er zum Server geht.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Problem laut `skill/OPC-SKILL.md`: Nach mehreren
> JS-Injections wrappt jede einen neuen `window.fetch` — die Kette wird
> tiefer, bis ein Stack Overflow auftritt. Lösung: den **nativen**, noch
> ungewrappten Fetch über ein unsichtbares Iframe holen.
>
> ```javascript
> function getNativeFetch() {
>   var _if = document.createElement('iframe');
>   document.body.appendChild(_if);
>   var NF = _if.contentWindow.fetch.bind(window);
>   document.body.removeChild(_if);
>   return NF;  // Dieser Fetch ist nicht mehr gewrappt!
> }
> ```

Der eigentliche Interceptor installiert sich dann als `window.fetch`,
erkennt den `/admin/io`-Request an dessen URL und Inhaltstyp, verändert das
Portlet-Array und leitet den veränderten Request über den nativen Fetch
weiter:

```javascript
window._opcState = 'pending';
window.fetch = function(url, opts) {
  if (window._opcState === 'pending'
      && String(url).includes('/admin/io')
      && opts && opts.body instanceof FormData) {

    window._opcState = 'intercepted';  // Nur einmal abfangen

    var token = opts.body.get('jtl_token');
    var ioData = JSON.parse(opts.body.get('io'));

    modifyOpcData(ioData);

    var fd = new FormData();
    fd.append('jtl_token', token);
    fd.append('io', JSON.stringify(ioData));

    return NF(url, { method:'POST', body:fd, credentials:'include' })
      .then(r => {
        r.clone().text().then(t => {
          window._opcResult = t.replace(/[0-9a-f]{20,}/gi, '[HEX]').substring(0, 80);
        });
        return r;
      });
  }
  return NF(url, opts);
};

opc.page.save();
```

## BLOCKED-Filter für Session-Tokens

> [!WARNING]
> **⚠️ FALLSTRICK** — Chrome MCP blockiert JavaScript-Rückgaben, die
> 32-stellige oder längere Hex-Strings enthalten (typischerweise
> Admin-Tokens). Der Skill filtert diese deshalb vor jeder Ausgabe:
>
> ```javascript
> function redactTokens(text) {
>   return String(text)
>     .replace(/[0-9a-f]{20,}/gi, '[HEX]')
>     .substring(0, 200);
> }
> ```

## Verifikation nach Veröffentlichung

Nach dem Klick auf „Veröffentlichen" und der Bestätigung im Modal (mit
700 ms Wartezeit) lädt der Skill die Homepage neu und zählt die sichtbaren
`.opc-Container`-Elemente, um den Erfolg zu bestätigen.

Was passiert, wenn dabei etwas schiefgeht, steht auf
[Fallstricke und Fehlerbehebung](Fallstricke-und-Fehlerbehebung).
