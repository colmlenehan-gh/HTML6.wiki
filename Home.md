<html><head></head><body><h1>HTML6</h1>
<p><strong>HTML6</strong> is a proposed extension layer for HTML focused on modern application development: declarative state, declarative UI actions, improved forms, partial navigation, and stronger accessibility defaults — while remaining fully compatible with the browsers you already have.</p>
<blockquote>
<p><strong>Status:</strong> Proposal / Experimental &nbsp;·&nbsp; <strong>Version:</strong> 0.1.0 &nbsp;·&nbsp; <strong>License:</strong> MIT</p>
</blockquote>
<p>HTML6 is <strong>not an official successor to HTML5</strong> and is not a web standard. This wiki documents the proposal, the reference runtime, and how to use both.</p>
<hr>
<h2>Start here</h2>

Page | What it covers
-- | --
[[Getting Started]] | Adding the runtime to a page and the data-html-version="6" declaration
[[Declarative State]] | <state>, when, and the action attribute (set, toggle, increment, decrement, show, hide)
[[Semantic Elements]] | <application>, <navigation>, <notice>, <timeline>, <item>, <field-group>, <output-region>
[[Forms]] | Validation feedback, error summaries, and submission pending states
[[Partial Navigation]] | update and history attributes on <a>, and the fallback behaviour
[[Declarative Components]] | <component>, <template shadowrootmode>, and how HTML6 uses native Shadow DOM
[[Accessibility]] | ARIA behaviour the runtime provides, and what authors remain responsible for
[[Browser Integration]] | Using the runtime in WKWebView via MiniBrowser, and in ordinary web pages
[[Design Principles]] | The seven principles guiding the proposal
[[Roadmap]] | Planned work and open questions
[[Contributing]] | How to propose a feature or file an issue


<p>A live, working demonstration of every concept below is published at the <a href="https://colmlenehan-gh.github.io/HTML6/">project site</a>.</p>
<hr>
<h2>Why HTML6</h2>
<p>Most application behaviour on the web — showing and hiding things, tracking a small piece of state, disabling a button while a form submits — is written in JavaScript today, framework by framework, project by project. HTML6 asks how much of that could instead be declared directly in markup, the way <code>&lt;details&gt;</code> or <code>&lt;dialog&gt;</code> already declare their own behaviour, without inventing a new parser or a competing framework.</p>
<pre><code class="language-html">&lt;!doctype html&gt;
&lt;html data-html-version="6"&gt;
  &lt;body&gt;
    &lt;application&gt;
      &lt;state name="menu" value="closed"&gt;&lt;/state&gt;

      &lt;button action="toggle" target="menu"&gt;Toggle menu&lt;/button&gt;

      &lt;div when="menu == open"&gt;
        The menu is open.
      &lt;/div&gt;
    &lt;/application&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>Browsers without the runtime parse this as ordinary, harmless HTML5. Browsers with it get the described behaviour. That fallback is the core of the proposal.</p>
<hr>
<h2>Repository map</h2>
<pre><code>HTML6/
├── runtime/    the reference implementation — html6.js, html6.css
├── demo/       a working example page
├── tests/      the test suite
├── spec/       HTML6-Proposal-0.1.md, the source of truth for syntax and semantics
└── minibrowser/  WKWebView integration (Swift) for native app embedding
</code></pre>
<p>Read <a href="https://github.com/colmlenehan-gh/HTML6/blob/main/spec/HTML6-Proposal-0.1.md"><code>spec/HTML6-Proposal-0.1.md</code></a> for the normative proposal text; this wiki is the explanatory, example-driven companion to it.</p>
<hr>
<h2>Design principles, in short</h2>
<p>Declarative first · Progressive enhancement · Accessibility by default · Security by default (no dynamic evaluation of arbitrary script) · Browser compatibility · Minimalism · Backwards compatibility.</p>
<p>See [[Design Principles]] for the full reasoning behind each.</p>
<hr>
<h2>Current status</h2>
<p>The syntax, semantics, and runtime APIs are expected to change between versions. Nothing here represents an official W3C, WHATWG, or browser-vendor standard — see the <a href="https://github.com/colmlenehan-gh/HTML6#disclaimer">disclaimer</a> in the main README.</p>
<p>Have a question the wiki doesn't answer, or a feature to propose? Open a <a href="https://github.com/colmlenehan-gh/HTML6/issues">discussion or issue</a>, or see [[Contributing]] for what to include.</p></body></html># HTML6

**HTML6** is a proposed extension layer for HTML focused on modern application development: declarative state, declarative UI actions, improved forms, partial navigation, and stronger accessibility defaults — while remaining fully compatible with the browsers you already have.

> **Status:** Proposal / Experimental &nbsp;·&nbsp; **Version:** 0.1.0 &nbsp;·&nbsp; **License:** MIT

HTML6 is **not an official successor to HTML5** and is not a web standard. This wiki documents the proposal, the reference runtime, and how to use both.

---

## Start here

| Page | What it covers |
|---|---|
| [[Getting Started]] | Adding the runtime to a page and the `data-html-version="6"` declaration |
| [[Declarative State]] | `<state>`, `when`, and the `action` attribute (`set`, `toggle`, `increment`, `decrement`, `show`, `hide`) |
| [[Semantic Elements]] | `<application>`, `<navigation>`, `<notice>`, `<timeline>`, `<item>`, `<field-group>`, `<output-region>` |
| [[Forms]] | Validation feedback, error summaries, and submission pending states |
| [[Partial Navigation]] | `update` and `history` attributes on `<a>`, and the fallback behaviour |
| [[Declarative Components]] | `<component>`, `<template shadowrootmode>`, and how HTML6 uses native Shadow DOM |
| [[Accessibility]] | ARIA behaviour the runtime provides, and what authors remain responsible for |
| [[Browser Integration]] | Using the runtime in `WKWebView` via MiniBrowser, and in ordinary web pages |
| [[Design Principles]] | The seven principles guiding the proposal |
| [[Roadmap]] | Planned work and open questions |
| [[Contributing]] | How to propose a feature or file an issue |

A live, working demonstration of every concept below is published at the [[project site](https://colmlenehan-gh.github.io/HTML6/)](https://colmlenehan-gh.github.io/HTML6/).

---

## Why HTML6

Most application behaviour on the web — showing and hiding things, tracking a small piece of state, disabling a button while a form submits — is written in JavaScript today, framework by framework, project by project. HTML6 asks how much of that could instead be declared directly in markup, the way `<details>` or `<dialog>` already declare their own behaviour, without inventing a new parser or a competing framework.

```html
<!doctype html>
<html data-html-version="6">
  <body>
    <application>
      <state name="menu" value="closed"></state>

      <button action="toggle" target="menu">Toggle menu</button>

      <div when="menu == open">
        The menu is open.
      </div>
    </application>
  </body>
</html>
```

Browsers without the runtime parse this as ordinary, harmless HTML5. Browsers with it get the described behaviour. That fallback is the core of the proposal.

---

## Repository map

```
HTML6/
├── runtime/    the reference implementation — html6.js, html6.css
├── demo/       a working example page
├── tests/      the test suite
├── spec/       HTML6-Proposal-0.1.md, the source of truth for syntax and semantics
└── minibrowser/  WKWebView integration (Swift) for native app embedding
```

Read [`[spec/HTML6-Proposal-0.1.md](https://github.com/colmlenehan-gh/HTML6/blob/main/spec/HTML6-Proposal-0.1.md)`](https://github.com/colmlenehan-gh/HTML6/blob/main/spec/HTML6-Proposal-0.1.md) for the normative proposal text; this wiki is the explanatory, example-driven companion to it.

---

## Design principles, in short

Declarative first · Progressive enhancement · Accessibility by default · Security by default (no dynamic evaluation of arbitrary script) · Browser compatibility · Minimalism · Backwards compatibility.

See [[Design Principles]] for the full reasoning behind each.

---

## Current status

The syntax, semantics, and runtime APIs are expected to change between versions. Nothing here represents an official W3C, WHATWG, or browser-vendor standard — see the [[disclaimer](https://github.com/colmlenehan-gh/HTML6#disclaimer)](https://github.com/colmlenehan-gh/HTML6#disclaimer) in the main README.

Have a question the wiki doesn't answer, or a feature to propose? Open a [[discussion or issue](https://github.com/colmlenehan-gh/HTML6/issues)](https://github.com/colmlenehan-gh/HTML6/issues), or see [[Contributing]] for what to include.