# Getting Started

This page covers how to add HTML6 to a page and what the `data-html-version="6"` declaration actually does.

## The version declaration

A document opts into HTML6 behaviour with one attribute:

```html
<!doctype html>
<html data-html-version="6">
  <body>
    ...
  </body>
</html>
```

This is the **preferred and recommended** form. It is deliberately not a new `<!doctype html6>` — browsers already understand `<!doctype html>`, so the page keeps parsing normally with or without the runtime present. `data-html-version="6"` is just a marker the runtime looks for; it carries no meaning to a browser that doesn't recognise it.

An experimental `<!doctype html6>` form exists in the MiniBrowser integration path (see [[Browser Integration]]), but it requires preprocessing before the browser sees it, and is not the recommended production form.

## Loading the runtime

The reference implementation is two files:

```
runtime/
├── html6.js
└── html6.css
```

Include both in your page, after your markup or at the end of `<body>`, the same way you would include any other script and stylesheet:

```html
<link rel="stylesheet" href="runtime/html6.css">
<script src="runtime/html6.js"></script>
```

The runtime scans the document for the elements and attributes described throughout this wiki (`<state>`, `when`, `action`, form attributes, navigation attributes, `<component>`) and wires up their behaviour. It does not replace the browser's own DOM, CSS engine, networking stack, or accessibility subsystem — it is a thin layer on top of them.

## A minimal working example

```html
<!doctype html>
<html data-html-version="6">
  <body>
    <application>
      <navigation>
        <a href="/">Home</a>
        <a href="/about">About</a>
      </navigation>

      <main>
        <h1>Hello, HTML6</h1>

        <state name="menu" value="closed"></state>

        <button action="toggle" target="menu">
          Toggle menu
        </button>

        <div when="menu == open">
          The menu is open.
        </div>
      </main>
    </application>

    <link rel="stylesheet" href="runtime/html6.css">
    <script src="runtime/html6.js"></script>
  </body>
</html>
```

This is the same example used on the [[project site](https://colmlenehan-gh.github.io/HTML6/)](https://colmlenehan-gh.github.io/HTML6/) and in `demo/index.html`. Open that file in the repository, or the published site, to see it running.

## Without the runtime

If the runtime fails to load, or is deliberately removed, this document is still valid HTML5. The custom elements (`<state>`, `<application>`, and so on) are unknown elements that browsers already render as inline containers with no special behaviour; the `when`, `action`, and `target` attributes are simply ignored. Nothing breaks — the page just loses the described interactivity. This fallback behaviour is intentional and is one of the proposal's core [[Design Principles]].

## Next steps

- [[Declarative State]] — the state/action/when model in full
- [[Semantic Elements]] — the additional elements HTML6 proposes
- [[Forms]] — validation and submission states
- [[Partial Navigation]] — fetch-and-swap links with history support