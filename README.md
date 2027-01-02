Selectable
==========


<a href="https://github.com/drylikov/NextGram/actions/workflows/ci.yml"><img src="https://github.com/drylikov/NextGram/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)

> Lightweight JavaScript utility to easily get and set text selection inside HTML elements.


## Features

- Works with text selection across nested HTML elements using `TreeWalker`
- Computes flat character indexes based on text content regardless of markup
- Supports reverse (right-to-left) selections safely
- Supports optional `endIndex` and negative/out-of-range index clamping in `set()`
- Zero runtime dependencies

## Usage

### CommonJS / Bundlers

```js
var Selectable = require('./index.js');

var editor = document.getElementById('editor');
var selectable = new Selectable(editor);

// Get current selection range
var selection = selectable.get();
console.log(selection); // { startIndex: 0, endIndex: 5 }

// Set selection range
selectable.set(0, 5);

// Collapse cursor at index 3
selectable.set(3);
```

### Browser Script

Include `build/selectable.min.js` directly in your HTML page (exports global `Selectable`):

```html
<script src="build/selectable.min.js"></script>
```

## API

| Method | Description |
| --- | --- |
| `new Selectable(root)` | Creates a new instance scoped to the given DOM element. |
| `get()` | Returns `{ startIndex, endIndex }` based on text content, or `{ startIndex: null, endIndex: null }` if the selection is outside `root`. |
| `set(startIndex, [endIndex])` | Sets the selection range inside `root`. Defaults `endIndex` to `startIndex` when omitted. Clamps out-of-range values and supports negative indexes. |

## Scripts

```bash
npm run check   # Verify syntax of index.js
npm run build   # Legacy Gulp 3 bundle task (outputs build/selectable.min.js)
```


## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
