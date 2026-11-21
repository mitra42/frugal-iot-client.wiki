# Internationalization

The client's own UI text is translated in the browser, from YAML files in [`languages/`](https://github.com/mitra42/frugal-iot-client/tree/main/languages). The code is in the "Languages and Internationalization" section of `core.js`. The design is in [LANGUAGES_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/LANGUAGES_PLAN.md).

## How it works

* **A key is its own English text.** The key for "Add" is `Add`. So English needs no file, and a string with no translation shows in English.
* **One language per page.** The language is chosen when `core.js` loads, from the first of these that matches a supported language:
  1. `?lang=fr` in the URL
  2. the language last picked in the language picker (kept in `localStorage`)
  3. the browser's preferred languages
  4. English

  `fr-CA` matches `fr`.
* **Only that language's file is fetched.** `core.js` loads `languages/<code>.yaml` with a top-level `await`, so the vocabulary is complete before any module that imports `core.js` renders.
* **Changing the language reloads the page** with a new `?lang=`. No element has a `lang` attribute, and nothing re-renders in place.
* **Right-to-left languages** (Arabic) set `dir="rtl"` on the document. Numbers with units and names are wrapped so they still read left to right.

The files:

| File | Purpose |
|---|---|
| `languages/en.yaml` | The catalogue of every key, each mapped to itself. Never fetched. Copy it to start a new language |
| `languages/<code>.yaml` | One per language, e.g. `fr.yaml`, `hi.yaml`, `ar.yaml` |
| `languageIndex` in `core.js` | The languages the picker offers, with their names, flags and direction |

## What is translated automatically

Strings passed to `el()` as one of these attributes are translated:

| Attribute | On tags |
|---|---|
| `textContent` | `a`, `label`, `button`, `span`, `option`, `p`, `h1`–`h5`, `th`, `td` |
| `title` | `a`, `button`, `span`, `th`, `td`, `input`, `section` |
| `placeholder` | `input` |
| `alt` | `img` |

The list is `i8ntags` in `core.js`. When a new kind of element needs translated text, add the tag and attribute there.

A value that is exactly a key is always translated. Any other value is translated word by word, except:
* values containing `:` or `/`, which are usually paths or key: value pairs
* values that don't start with a letter, such as emoji or symbols

### What is NOT translated

* **Text passed as children.** `el()` only looks at attributes:
  ```js
  el('p', {}, ["Some text"])          // never translated
  el('p', {textContent: "Some text"}) // translated
  ```
* **Attributes or tags not in `i8ntags`**, e.g. `textContent` on a `div`.
* **Anything with `i8n: false`.** Use it for proper names, ids, and per-row data such as a node's name:
  ```js
  el('span', {textContent: nodeMt.usableName, i8n: false})
  ```
* **Text set directly on the DOM**, e.g. `elt.textContent = "Saved"` or `setAttribute('title', …)`. Use `getString()` for these.

## Translating by hand

**`getString(key)`** returns the translation, for text that doesn't go through `el()`:
```js
e.status.setAttribute('title', getString(STATUS_TEXT[nodeMt.status]));
```
A missing phrase is tried word by word, and a missing word shows as itself, which is English. In a language other than English, each miss is logged to the console with `XXX`.

**`getStringWith(key, value)`** is for prose with a name in it. The translation holds `%s`, and the value goes where the translation puts it:
```js
window.confirm(getStringWith("Forget %s?", nodeId))
```
Don't build these by concatenation (`getString("Forget") + " " + nodeId + "?"`). That fixes the word order to English's, which is wrong in, for example, Hindi.

**Don't translate twice.** `el()` only recognizes a key, so don't pass it `getString(key)`. The translated result isn't a key, and `el()` would try to look it up again and miss. Pass the key and let `el()` translate it. Call `getString()` yourself, with `i8n: false`, only when the text is built from parts:
```js
el('button', {textContent: "Add"})                                  // el() translates
el('span', {textContent: "+ " + getString(label), i8n: false})      // built from parts
el('span', {textContent: getStringWith("Forget %s?", id), i8n: false})
```

**Codes, not text, in data.** If something is held as a code (a status such as `live` or `offline`, or a validation problem), map the code to English where it's displayed, then translate that. `STATUS_TEXT` in `cards.js` is an example. The key must be English text, so that English needs no file.

## Adding a new string

1. Write the string in English in the code, through `el()` or `getString()` as above.
2. Add it to `languages/en.yaml`, mapped to itself:
   ```yaml
   Reset board: Reset board
   ```
3. Add a translation to **every** other file in `languages/`, in the same change. A machine translation is fine; a speaker can improve it later.
   ```yaml
   Reset board: Réinitialiser la carte
   ```
4. Run `npm test`. `test/languages.test.js` fails if any language is missing a key from `en.yaml`, or has one that `en.yaml` lacks.

Quote a key in YAML if it contains `: `, starts with a quote or symbol, or has a leading `+`, `#` etc.:
```yaml
'"%s" already exists.': « %s » existe déjà.
```

Keep UI strings short. Explanations belong in code comments, not on the screen.

## Adding a new language

1. Copy `languages/en.yaml` to `languages/<code>.yaml` and translate the values, keeping the keys.
2. Add the language to `languageIndex` in `core.js` with its name in that language, a flag if it belongs to one country, and `dir: 'rtl'` if it reads right to left.
3. If browsers send a different code for it, add it to `languageAliases` (e.g. `fil` → `tl`).
4. Run `npm test`. It checks that every language in the index has a file, and every file is in the index.

## Strings in a custom dashboard

A dashboard page can add its own strings with `addVocabulary`, as a YAML string with one section per language. An English section isn't needed, since keys are English.
```js
import { el, addVocabulary } from './core.js';
addVocabulary(`
FR:
  Sensor: Capteur
  Actuator: Actionneur
HI:
  Sensor: सेंसर
`);
```
See `dashboard_example.html`.

## Names from the schema and from nodes

Module and reading names (e.g. "Soil Moisture") come from the schema in `frugal-iot-server/config.d/schema/`, or from the node itself. They go through the same lookup, so an exact key in a language file translates them, and otherwise they are translated word by word. A name the user has given a device is theirs. Display it with `i8n: false`.
