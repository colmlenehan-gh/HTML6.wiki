# Browser Integration

HTML6 is designed as a compatibility layer rather than a replacement HTML parser or browser engine. This page covers the two integration paths in the repository: an ordinary web page, and a native app embedding a `WKWebView`.

## Ordinary web pages

This is the default and recommended path, covered in full in [[Getting Started]]:

```html
<!doctype html>
<html data-html-version="6">
  <body>
    ...
  </body>
</html>
```

with `runtime/html6.js` and `runtime/html6.css` included as an ordinary script and stylesheet. No build step, browser flag, or special hosting is required. Any current browser already understands HTML5 and can safely parse the elements and attributes HTML6 introduces; the runtime supplies the behaviour on top using existing browser APIs (the DOM, Shadow DOM, the Fetch API, and so on).

## WKWebView / MiniBrowser

The repository includes integration material for browsers built on Apple's `WKWebView`, under `minibrowser/`, including a MiniBrowser reference project and Swift integration files:

```
minibrowser/
├── MiniBrowser-Integration.md
├── INTEGRATION-CHECKLIST.md
└── swift/
    ├── HTML6Integration.swift
    └── HTML6DemoLoader.swift
```

The integration works by:

1. Loading the HTML6 runtime into the web view.
2. Installing it as a document-end `WKUserScript`, so it runs after the page's own content has loaded.
3. Optionally preprocessing the experimental `<!doctype html6>` declaration, for apps that want to author pages with that form.
4. Allowing WebKit to perform the actual HTML parsing and rendering — the integration does not touch WebKit's parser.

Even inside this integration, the recommended production form for the document itself remains `<!doctype html><html data-html-version="6">` rather than the unrecognised `<!doctype html6>`, for the same fallback reasons described in [[Getting Started]].

See `minibrowser/MiniBrowser-Integration.md` in the repository for the full, current integration instructions, and `INTEGRATION-CHECKLIST.md` for what to verify after wiring it up.

## Why this approach

HTML6's [[Design Principles]] rule out anything requiring a fundamentally different browser engine. A document-end user script over an unmodified rendering engine is the most conservative integration available: it cannot break pages that don't use HTML6 attributes, and removing it leaves ordinary, valid HTML5 behind.

## Related

- [[Getting Started]] — the base runtime setup this integration builds on
- [[Design Principles]] — "Browser Compatibility" and "Minimalism"
- [[Roadmap]] — additional browser integrations under consideration