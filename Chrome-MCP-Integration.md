# Chrome MCP Integration

Wie der Skill Chrome MCP nutzt um OPC-Seiten zu automatisieren.

---

## Architektur

```
Claude Code / ChatGPT Codex
  ↓
/jtl-opc add (Nutzer-Input)
  ↓
Skill ruft Chrome MCP auf
  ├─ tabs_context()  → OPC-Tab finden
  ├─ browser_evaluate()  → JavaScript injizieren
  ├─ browser_navigate()  → Homepage laden
  └─ browser_evaluate()  → Status prüfen
  ↓
JavaScript in Browser
  ├─ Portlet-Builder
  ├─ Fetch-Interceptor
  ├─ opc.page.save()
  ├─ Publish-Button klicken
  └─ Modal bestätigen
  ↓
Homepage neu geladen & verifiziert
  ↓
Skill gibt Resultat zurück
```

---

## Schritt 1: OPC-Tab Erkennen

```javascript
// Chrome MCP Tool: mcp__claude-in-chrome__tabs_context_mcp

const response = await chromeMcp.tabs_context();
const allTabs = response.tabs;

const opcTab = allTabs.find(t =>
  t.url && t.url.includes('/admin/onpagecomposer')
);

if (!opcTab) {
  throw new Error(
    '❌ OPC-Editor-Tab nicht gefunden.\n' +
    '   Bitte öffne: https://deinshop.de/admin/onpagecomposer?...\n' +
    '   Oder öffne Tab manuell und versuche es erneut.'
  );
}

console.log('✅ OPC-Tab gefunden:', opcTab.title);
```

**Was wird geprüft:**
- URL enthält `/admin/onpagecomposer`
- Tab ist vorhanden (nicht geschlossen)
- Tab-ID ist verfügbar für JavaScript-Injection

---

## Schritt 2: JavaScript Injizieren

```javascript
// Chrome MCP Tool: mcp__claude-in-chrome__browser_evaluate

const jsCode = `
  (function() {
    // Portlet-Builder (mkT, mkC)
    function mkT(html) { ... }
    function mkC(arr) { ... }

    // Nativen Fetch holen
    var _if = document.createElement('iframe');
    document.body.appendChild(_if);
    var NF = _if.contentWindow.fetch.bind(window);
    document.body.removeChild(_if);

    // Fetch-Interceptor
    window._opcState = 'pending';
    window.fetch = function(url, opts) { ... };

    // Trigger
    opc.page.save();

    return 'Interceptor aktiv';
  })();
`;

const result = await chromeMcp.browser_evaluate({
  code: jsCode,
  tabId: opcTab.tabId
});

console.log('✅ JavaScript injiziert:', result);
```

**Wichtig:**
- Code läuft sofort aus (IIFE = Immediately Invoked Function Expression)
- Globale Variablen (`window._opcState`) bleiben bestehen
- Rückgabewert ist die String aus `return`

---

## Schritt 3: Auf Save-Erfolg Warten

```javascript
// Warte bis Interceptor den Request abgefangen hat
await new Promise(resolve => setTimeout(resolve, 1500));

// Status abfragen (2. JavaScript-Injection)
const status = await chromeMcp.browser_evaluate({
  code: `
    window._opcState + ' | ' + window._opcResult
  `,
  tabId: opcTab.tabId
});

console.log('Status:', status);
// Output: "intercepted | null"  (Erfolg!)
// oder:  "pending | undefined"  (noch nicht abgefangen)
// oder:  "intercepted | ERROR: ..." (Fehler vom Server)

if (status.includes('ERROR')) {
  throw new Error('OPC Save fehlgeschlagen: ' + status);
}
```

---

## Schritt 4: Veröffentlichen Button + Modal

```javascript
// 2 sekunden Delay nach Save
await new Promise(r => setTimeout(r, 500));

await chromeMcp.browser_evaluate({
  code: `
    // Veröffentlich-Button klicken
    Array.from(document.querySelectorAll('button.opc-btn-primary'))
      .find(b => b.textContent.trim() === 'Veröffentlichen')
      .click();

    return 'Veröffentlich-Button geklickt';
  `,
  tabId: opcTab.tabId
});

console.log('✅ Veröffentlich-Button geklickt');

// Warte auf Modal-Erscheinen
await new Promise(r => setTimeout(r, 700));

// Modal bestätigen
await chromeMcp.browser_evaluate({
  code: `
    Array.from(document.querySelectorAll('button'))
      .find(b => b.textContent.trim() === 'Übernehmen')
      .click();

    return 'Modal bestätigt';
  `,
  tabId: opcTab.tabId
});

console.log('✅ Modal bestätigt');
```

---

## Schritt 5: Homepage Neu Laden & Verifizieren

```javascript
// Homepage navigieren (neuer Tab oder gleicher?)
// Hier: Nehmen wir an es gibt einen "Home"-Tab

const homeTab = allTabs.find(t => t.url.includes('/index.php') || t.title.includes('Home'));

if (!homeTab) {
  console.warn('⚠️  Home-Tab nicht gefunden, übersprange Verifikation');
  return;
}

// Neu laden
await chromeMcp.browser_navigate({
  url: 'https://deinshop.de/index.php',
  tabId: homeTab.tabId
});

console.log('✅ Homepage navigiert');

// Warten Sie, bis die Seite geladen ist
await new Promise(r => setTimeout(r, 3000));

// Portlet-Anzahl prüfen
const portletCount = await chromeMcp.browser_evaluate({
  code: `
    document.querySelectorAll('.opc-Container').length +
    ' Portlets gefunden'
  `,
  tabId: homeTab.tabId
});

console.log('✅', portletCount);
```

---

## Sicherheit: Session-Token Redaktion

Chrome MCP blockiert Responses mit Hex-Strings >32 Zeichen (Admin-Tokens).

```javascript
// ❌ BLOCKIERT:
return "OPC-Response: null token=abc123def456ghi789jkl012mno345pqr678stu";

// ✅ ERLAUBT:
return "OPC-Response: null token=[HEX]";
```

**Immer Tokens redaktieren:**

```javascript
window._opcResult = t
  .replace(/[0-9a-f]{20,}/gi, '[HEX]')
  .substring(0, 200);
```

---

## Tab-Identifikation: Mehrere Browser-Fenster

Wenn Nutzer mehrere Browser-Fenster hat:

```javascript
const tabs = await chromeMcp.tabs_context();

// Alle OPC-Tabs
const opcTabs = tabs.filter(t => 
  t.url && t.url.includes('/admin/onpagecomposer')
);

if (opcTabs.length === 0) {
  throw 'Kein OPC-Tab gefunden';
} else if (opcTabs.length === 1) {
  return opcTabs[0];  // Eindeutig
} else {
  // Mehrere OPC-Tabs → Nutzer muss wählen
  console.log('⚠️  Mehrere OPC-Tabs gefunden:');
  opcTabs.forEach((t, i) => {
    console.log(`  ${i+1}. ${t.title} (${t.url})`);
  });
  throw 'Bitte schließe alle OPC-Tabs außer einem';
}
```

---

## Fehlerbehandlung: Timeout

```javascript
// Mit Timeout
async function waitForOpcResult(timeout = 5000) {
  const start = Date.now();

  while (Date.now() - start < timeout) {
    const status = await chromeMcp.browser_evaluate({
      code: `
        window._opcState === 'intercepted' ? 'DONE' : 'PENDING'
      `,
      tabId: opcTab.tabId
    });

    if (status === 'DONE') {
      return true;
    }

    await new Promise(r => setTimeout(r, 200));
  }

  throw new Error(`Timeout: OPC Save nicht innerhalb von ${timeout}ms abgeschlossen`);
}

await waitForOpcResult(5000);
```

---

## Full Integration Example

```javascript
// 1. Tab finden
const opcTab = await findOpcTab();
console.log('✅ OPC-Tab:', opcTab.title);

// 2. JavaScript injizieren
await chromeMcp.browser_evaluate({
  code: buildInterceptorCode(newPortlet),
  tabId: opcTab.tabId
});
console.log('✅ Interceptor aktiv');

// 3. Warten auf Save
await new Promise(r => setTimeout(r, 1500));
const result = await chromeMcp.browser_evaluate({
  code: `window._opcState + ' | ' + window._opcResult`,
  tabId: opcTab.tabId
});
console.log('✅ Save:', result);

// 4. Veröffentlichen + Modal
await publishAndConfirm(opcTab);
console.log('✅ Veröffentlicht');

// 5. Homepage verifizieren
const homeTab = await findHomeTab();
await chromeMcp.browser_navigate({
  url: 'https://deinshop.de/',
  tabId: homeTab.tabId
});
await new Promise(r => setTimeout(r, 3000));

const count = await chromeMcp.browser_evaluate({
  code: `document.querySelectorAll('.opc-Container').length`,
  tabId: homeTab.tabId
});

console.log(`✅ ${count} Portlets sichtbar`);
```

---

[← Zurück zu Fetch-Interceptor](Fetch-Interceptor) | [Fallstricke →](Fallstricke-und-Fixes)
