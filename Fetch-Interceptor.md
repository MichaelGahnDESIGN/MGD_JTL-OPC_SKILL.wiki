# Fetch-Interceptor — Deep Dive

Wie der `/jtl-opc add` Save-Request abgefangen und modifiziert wird.

---

## Das Problem: Fetch-Chain Stack Overflow

Jedes JavaScript-Inject installiert einen neuen `window.fetch`-Wrapper:

```
Inject 1: window.fetch = function(url, opts) { ... NF(url, opts) }
Inject 2: window.fetch = function(url, opts) { ... window.fetch(url, opts) }
  ↑ window.fetch ist jetzt Inject 1 → ruft wieder NF → Inject 1 → ...
Inject 3: Noch ein Wrapper oben drauf
  ↓
Nach mehreren Injections: Chain wird 10+ Levels tief
  ↓
Stack Overflow: "Maximum call stack size exceeded"
```

**Lösung:** Nativen Fetch via Iframe holen (unwrapped).

---

## Lösung: Nativer Fetch via Iframe

```javascript
function getNativeFetch() {
  var _if = document.createElement('iframe');
  document.body.appendChild(_if);
  var NF = _if.contentWindow.fetch.bind(window);
  document.body.removeChild(_if);
  return NF;
}

const NF = getNativeFetch();
// NF ist jetzt der echte native Fetch, nicht mehr gewrappet
// Egal wieviele Interceptoren auf window.fetch liegen
```

**Wie es funktioniert:**
1. Iframe erstellen (neue globale Scope)
2. Nativen Fetch aus iframe.contentWindow holen
3. Mit `.bind(window)` an hauptfenster binden
4. Iframe entfernen (nicht mehr nötig)
5. NF ist jetzt unabhängig von window.fetch Wrappers

---

## Der Interceptor-Code

```javascript
window._opcState = 'pending';

window.fetch = function(url, opts) {
  // Nur einmal abfangen (wenn noch 'pending')
  if (window._opcState === 'pending'
      && String(url).includes('/admin/io')
      && opts && opts.body instanceof FormData) {

    window._opcState = 'intercepted';  // Nur einmal!

    // 1. Originalrequest auslesen
    var token = opts.body.get('jtl_token');
    var ioData = JSON.parse(opts.body.get('io'));

    // 2. Portlet-Array modifizieren
    var area = ioData.params[0].areas['opc_before_main'];
    var existing = area.content || [];
    area.content = [newPortlet].concat(existing);  // prepend

    // 3. Modifizierten Request bauen
    var fd = new FormData();
    fd.append('jtl_token', token);
    fd.append('io', JSON.stringify(ioData));

    // 4. Mit NATIVEN Fetch senden (nicht window.fetch!)
    return NF(url, { method:'POST', body:fd, credentials:'include' })
      .then(function(r) {
        r.clone().text().then(function(t) {
          // 5. Ergebnis speichern (für Status-Abfrage)
          window._opcResult = t.replace(/[0-9a-f]{20,}/gi, '[HEX]').substring(0, 80);
          console.log('✅ Save erfolgreich:', window._opcResult);
        });
        return r;
      });
  }

  // Alle anderen Requests normal durchlaufen (nicht abfangen!)
  return NF(url, opts);
};

// 6. Trigger: opc.page.save() nutzt window.fetch → wird abgefangen
opc.page.save();

// 7. Nach ~1.5s Status prüfen
setTimeout(function() {
  console.log('State:', window._opcState);
  console.log('Result:', window._opcResult);
}, 1500);
```

---

## OPC Save-Protocol

**Endpoint:** POST `/admin/io`

**Request Headers:** (automatisch via FormData)
```
Content-Type: multipart/form-data
```

**Request Body (FormData):**
```
jtl_token=<SESSION_TOKEN>
io={"name":"opcSaveDraft","params":[...]}
```

**IO-Payload-Struktur:**

```json
{
  "name": "opcSaveDraft",
  "params": [
    {
      "id": "{\"lang\":1,\"type\":\"link\",\"id\":3}",
      "url": "/Start",
      "key": 1,
      "areas": {
        "opc_before_main": {
          "id": "opc_before_main",
          "content": [ /* Portlet Array */ ]
        },
        "opc_content": {
          "id": "opc_content",
          "content": []
        }
      }
    }
  ]
}
```

**Response bei Erfolg:**
```
"null"
```
(Literal String "null", nicht JSON null!)

**Response bei Fehler:**
```
"ERROR: ..."
```

---

## Modifikation: Prepend vs. Append

### Prepend (neuer Portlet oben)

```javascript
var existing = ioData.params[0].areas['opc_before_main'].content;
ioData.params[0].areas['opc_before_main'].content = [newPortlet].concat(existing);
// [new, old1, old2, old3]
```

### Append (neuer Portlet unten)

```javascript
var existing = ioData.params[0].areas['opc_before_main'].content;
ioData.params[0].areas['opc_before_main'].content = existing.concat([newPortlet]);
// [old1, old2, old3, new]
```

### Replace (nur neuer Portlet)

```javascript
ioData.params[0].areas['opc_before_main'].content = [newPortlet];
// [new]  (alles andere gelöscht!)
```

---

## Interceptor-Lifecycle

```
1. window._opcState = 'pending'
   ↓
2. window.fetch = function(url, opts) { ... }
   ↓
3. opc.page.save()  // Nutzt window.fetch → abgefangen!
   ↓
4. Fetch wird abgefangen:
   - State = 'intercepted'
   - IO-Payload auslesen
   - Portlet-Array modifizieren
   - NF() (nativer Fetch) senden
   ↓
5. Response kommt back: "null"
   ↓
6. window._opcResult = "null"
   ↓
7. (500ms später) Veröffentlich-Button wird geklickt
   ↓
8. (700ms später) Modal bestätigt
```

---

## Fehlerbehandlung

### Was Wenn Der Request Mehrmals Kommt?

```javascript
window._opcState = 'pending';
window.fetch = function(url, opts) {
  if (window._opcState === 'pending'  // NUR wenn noch 'pending'
      && String(url).includes('/admin/io')
      && opts && opts.body instanceof FormData) {

    window._opcState = 'intercepted';  // Nach erster Abfang: 'intercepted'
    // Jetzt werden weitere /admin/io Requests NICHT mehr abgefangen!
    
    // ... Modifikation ...
  }
  return NF(url, opts);
};
```

→ State ändert sich nach erster Abfang. Zweiter Request wird normal durchgelassen.

### Was Wenn Der Request Fehlschlägt?

```javascript
return NF(url, { method:'POST', body:fd, credentials:'include' })
  .then(function(r) {
    // Response kommt zurück
    r.clone().text().then(function(t) {
      window._opcResult = t;  // "null" oder "ERROR: ..."
    });
    return r;  // Response wird trotzdem zurückgegeben (kein Fehler werfen)
  });
  // .catch() wird NICHT genutzt — selbst bei 500 Error kommt Response
```

---

## Chrome MCP BLOCKED-Filter

Chrome MCP blockiert JS-Rückgaben mit 32+ Zeichen Hex-Strings (Admin-Tokens).

**Fallstrick:**
```javascript
window._opcResult = "null abc123def456ghi789jkl012mno345pqr678stu901vwx234yz"
// → BLOCKED! (Hex-String länger als 32 Zeichen)
```

**Fix: Redaktion**
```javascript
window._opcResult = t
  .replace(/[0-9a-f]{20,}/gi, '[HEX]')  // Hex-Strings mit [HEX] ersetzen
  .substring(0, 200);  // Max 200 Zeichen

// Result: "null [HEX]" oder "[HEX]" → SAFE
```

---

## Debugging: Interceptor Loggen

```javascript
// Im JavaScript-Inject:
console.log('State bevor Save:', window._opcState);
console.log('Zu ändern:', newPortlet);

opc.page.save();

setTimeout(function() {
  console.log('State nach Save:', window._opcState);
  console.log('Result:', window._opcResult);
  console.log('Gesamter ioData:', JSON.stringify(ioData, null, 2));
}, 1500);
```

Browser-Konsole (F12) zeigt:
```
State bevor Save: pending
Zu ändern: {class: 'Container', ...}
State nach Save: intercepted  ← War erfolgreich!
Result: null               ← "null" = Erfolg!
```

---

## Full Code Template

```javascript
(function() {
  // 1. Nativen Fetch holen
  var _if = document.createElement('iframe');
  document.body.appendChild(_if);
  var NF = _if.contentWindow.fetch.bind(window);
  document.body.removeChild(_if);

  // 2. Portlet definieren
  function mkT(html) { /* ... */ }
  function mkC(arr) { /* ... */ }
  var newPortlet = mkC([mkT('<h2>Neu</h2>')]);

  // 3. Interceptor installieren
  window._opcState = 'pending';
  window.fetch = function(url, opts) {
    if (window._opcState === 'pending'
        && String(url).includes('/admin/io')
        && opts && opts.body instanceof FormData) {

      window._opcState = 'intercepted';
      var token = opts.body.get('jtl_token');
      var data = JSON.parse(opts.body.get('io'));

      // MODIFIKATION
      data.params[0].areas['opc_before_main'].content = 
        [newPortlet].concat(data.params[0].areas['opc_before_main'].content || []);

      var fd = new FormData();
      fd.append('jtl_token', token);
      fd.append('io', JSON.stringify(data));

      return NF(url, { method:'POST', body:fd, credentials:'include' })
        .then(function(r) {
          r.clone().text().then(function(t) {
            window._opcResult = t.replace(/[0-9a-f]{20,}/gi, '[HEX]').substring(0, 80);
          });
          return r;
        });
    }
    return NF(url, opts);
  };

  // 4. Trigger
  opc.page.save();
  return 'Interceptor aktiv';
})();

// Nach 1.5s prüfen:
// window._opcState → 'intercepted' = erfolgreich
// window._opcResult → "null" = erfolgreich
```

---

[← Zurück zu Portlet-Struktur](Portlet-Struktur) | [Chrome MCP Integration →](Chrome-MCP-Integration)
