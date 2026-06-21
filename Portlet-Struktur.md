# Portlet-Struktur — Deep Dive

Wie Portlets in JTL OPC aufgebaut sind und welche Typen es gibt.

---

## Portlet-Hierarchie

```
Bereich (opc_before_main / opc_content)
  └── Portlet Array
      ├── Portlet 1 (Container)
      │   ├── properties {...}
      │   └── subareas
      │       └── container
      │           └── content: [ Portlet 1.1, Portlet 1.2, ... ]
      │
      ├── Portlet 2 (Text)
      │   ├── properties {...}
      │   └── subareas: {}
      │
      └── Portlet 3 (Container)
          ├── properties {...}
          └── subareas
              └── container
                  └── content: [ ... ]
```

---

## Portlet-Typ 1: Text (mkT)

**Zweck:** Rich Text mit HTML-Inhalt.

**JSON-Struktur:**

```json
{
  "class": "Text",
  "title": "Rich Text",
  "properties": {
    "text": "<h2>Mein Titel</h2><p>Text...</p>",
    "background-color": "",
    "color": "",
    "font-size": "",
    "box-styles": "",
    "custom-class": "",
    "hidden-xs": false,
    "hidden-sm": false,
    "hidden-md": false,
    "hidden-lg": false,
    "animation-style": "",
    "wow-duration": "",
    "wow-delay": "",
    "wow-offset": "",
    "wow-iteration": ""
  },
  "subareas": {},
  "widthHeuristics": { "xs": 1, "sm": 1, "md": 1, "lg": 1 }
}
```

**Properties Erklärung:**

| Property | Typ | Standard | Bedeutung |
|----------|-----|----------|-----------|
| `text` | String (HTML) | "" | Der HTML-Inhalt |
| `background-color` | String (Hex) | "" | Hintergrundfarbe (leer = transparent) |
| `color` | String (Hex) | "" | Textfarbe |
| `hidden-xs` | Boolean | **false** | Verstecken auf XS-Geräten? |
| `animation-style` | String | **""** | Animation (leer = keine) |

**Kritische Regeln:**
- ✅ `hidden-xs`: IMMER `false` (Boolean)
- ✅ `animation-style`: IMMER `''` (leerer String, niemals `'none'`)
- ✅ `text`: Kann HTML enthalten (`<h2>`, `<p>`, `<a>`, `<strong>`, etc.)

**Beispiel:**

```javascript
{
  class: 'Text',
  title: 'Rich Text',
  properties: {
    text: '<h2>Neue Kollektion</h2><p>Jetzt entdecken!</p>',
    hidden-xs: false,
    animation-style: '',
    background-color: '',
    color: ''
  },
  subareas: {},
  widthHeuristics: { xs:1, sm:1, md:1, lg:1 }
}
```

---

## Portlet-Typ 2: Container (mkC)

**Zweck:** Wrapper für andere Portlets (genestete Struktur).

**JSON-Struktur:**

```json
{
  "class": "Container",
  "title": "Container",
  "properties": {
    "min-height": 0,
    "boxed": true,
    "background-flag": "false",
    "still-src": "",
    "src": "",
    "parallax-hint": "",
    "video-src": "",
    "video-poster": "",
    "background-color": "",
    "color": "",
    "font-size": "",
    "box-styles": "",
    "custom-class": "",
    "hidden-xs": false,
    "hidden-sm": false,
    "hidden-md": false,
    "hidden-lg": false,
    "animation-style": "",
    "wow-duration": "",
    "wow-delay": "",
    "wow-offset": "",
    "wow-iteration": ""
  },
  "subareas": {
    "container": {
      "id": "container",
      "content": [ /* Andere Portlets hier */ ]
    }
  },
  "widthHeuristics": { "xs": 1, "sm": 1, "md": 1, "lg": 1 }
}
```

**Properties Erklärung:**

| Property | Typ | Wert | Bedeutung |
|----------|-----|------|-----------|
| `boxed` | Boolean | **true** | Container mit max-width? |
| `background-flag` | String | **"false"** | String! Nicht Boolean. |
| `video-src` | String | "" | Video-URL (leer = keine) |
| `hidden-xs` | Boolean | **false** | Verstecken auf Mobil? |

**Kritische Regeln:**
- ✅ `boxed`: IMMER `true` (Boolean)
- ✅ `background-flag`: IMMER `'false'` (String, nicht Boolean!)
- ✅ `hidden-xs`: IMMER `false` (Boolean)
- ✅ `animation-style`: IMMER `''` (leerer String)

**Beispiel:**

```javascript
{
  class: 'Container',
  title: 'Container',
  properties: {
    'min-height': 0,
    boxed: true,
    'background-flag': 'false',
    'hidden-xs': false,
    'animation-style': ''
  },
  subareas: {
    container: {
      id: 'container',
      content: [
        // Text-Portlet hier
        {
          class: 'Text',
          title: 'Rich Text',
          properties: { text: '<h2>Inhalt</h2>' },
          subareas: {}
        }
      ]
    }
  },
  widthHeuristics: { xs:1, sm:1, md:1, lg:1 }
}
```

---

## Typischer Aufbau

**Standard: Container wrappet Text**

```javascript
mkC([
  mkT('<h2>Titel</h2><p>Absatz 1</p>'),
  mkT('<p>Absatz 2</p>')
])
```

**Output JSON:**

```json
{
  "class": "Container",
  "properties": {
    "boxed": true,
    "hidden-xs": false,
    "animation-style": ""
  },
  "subareas": {
    "container": {
      "id": "container",
      "content": [
        {
          "class": "Text",
          "properties": { "text": "<h2>Titel</h2>..." }
        },
        {
          "class": "Text",
          "properties": { "text": "<p>Absatz 2</p>" }
        }
      ]
    }
  }
}
```

---

## Bildschirm-Breakpoints (hidden-*)

JTL nutzt Bootstrap 4 Breakpoints:

| Breakpoint | Geräte | hidden-* Property |
|-----------|--------|------------------|
| **XS** | Mobil (<576px) | `hidden-xs` |
| **SM** | Tablet (≥576px) | `hidden-sm` |
| **MD** | Desktop (≥768px) | `hidden-md` |
| **LG** | Großbild (≥992px) | `hidden-lg` |

**Falsch:**
```javascript
{ "hidden-xs": true }  // Portlet auf Mobil versteckt
{ "hidden-xs": "false" }  // String statt Boolean → CSS-Klasse opc-hidden-xs mit display:none
```

**Richtig:**
```javascript
{ "hidden-xs": false }  // Boolean false → Portlet überall sichtbar
```

---

## Animation-Styles (WOW.js Integration)

OPC nutzt WOW.js für Scroll-Animationen.

**Falsch:**
```javascript
{ "animation-style": "none" }  // CSS-Klasse "wow none" → display:none
{ "animation-style": "fade" }  // Unbekannter Wert
```

**Richtig:**
```javascript
{ "animation-style": "" }  // Leerer String = keine Animation
```

Verfügbare Animationen (WOW.js):
- `fadeIn`, `slideInUp`, `slideInDown`, `zoomIn`, `bounceIn`, etc.

Aber: Der Skill nutzt aktuell `animation-style: ''` (keine Animationen).

---

## Custom Classes & Styling

Zusätzliche CSS-Klassen per `custom-class`:

```javascript
{
  "custom-class": "mein-custom-class my-padding"
  // Im Frontend:
  // <div class="opc-Container my-padding">...</div>
}
```

CSS definieren in Child-Theme `custom.css`:

```css
.my-padding {
  padding: 2rem 1rem;
}
```

---

## Validierung: Was Ist Richtig?

**✅ Korrekt:**
```javascript
{
  class: 'Container',
  properties: {
    boxed: true,                    // Boolean true
    'background-flag': 'false',     // String 'false'
    'hidden-xs': false,             // Boolean false
    'animation-style': ''           // Leerer String
  }
}
```

**❌ Falsch:**
```javascript
{
  class: 'Container',
  properties: {
    boxed: 'true',                  // String statt Boolean
    'background-flag': false,       // Boolean statt String
    'hidden-xs': 'false',           // String statt Boolean
    'animation-style': 'none'       // 'none' statt ''
  }
}
```

---

## Komplexes Beispiel: 2-Spalten Layout

Container mit zwei Text-Portlets nebeneinander:

```javascript
mkC([
  mkT('<div style="float:left; width:48%"><h3>Links</h3><p>Inhalt links</p></div>'),
  mkT('<div style="float:right; width:48%"><h3>Rechts</h3><p>Inhalt rechts</p></div>')
])
```

**Hinweis:** Float-Layouts sind veraltet. Besser CSS Grid/Flexbox, aber für OPC oft Float notwendig.

---

[← Zurück zu Sub-Commands](Sub-Commands-Detailliert) | [Fetch-Interceptor →](Fetch-Interceptor)
