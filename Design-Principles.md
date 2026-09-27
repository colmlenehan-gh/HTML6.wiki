# Design Principles

HTML6 is being developed around seven principles. Every feature proposal is expected to be evaluated against them (see [[Contributing]]).

## Declarative First

Common interface behaviour should be expressible in HTML where practical. This is the proposal's central bet: that state, actions, form lifecycle, and simple navigation patterns are common enough, and regular enough, to be described in markup rather than assembled anew in JavaScript on every project. See [[Declarative State]], [[Forms]], and [[Partial Navigation]].

## Progressive Enhancement

HTML6 features should enhance an existing HTML document rather than make it completely dependent on the runtime. Every primitive in the proposal is designed so that removing the runtime leaves behind valid, if less interactive, HTML5 — never a broken or blank page. This is why, for example, a partial-navigation link (see [[Partial Navigation]]) always carries a real `href`.

## Accessibility by Default

New primitives should have sensible accessibility semantics wherever possible, without requiring the author to add ARIA attributes by hand for the common case. See [[Accessibility]] for what the reference implementation currently provides, and what remains the author's responsibility.

## Security by Default

The runtime should avoid dangerous mechanisms such as dynamically evaluating arbitrary JavaScript. State expressions, action names, and navigation targets are read as data and interpreted by the runtime's own fixed vocabulary (see [[Declarative State]]) rather than executed — there is no `eval`-style pathway from markup to arbitrary code.

## Browser Compatibility

HTML6 should build upon existing browser technologies wherever possible, rather than requiring engine-level changes. The component model builds on native Shadow DOM (see [[Declarative Components]]); partial navigation builds on the Fetch API and the History API (see [[Partial Navigation]]); the MiniBrowser integration builds on an unmodified WebKit parser (see [[Browser Integration]]).

## Minimalism

HTML6 should not become a replacement for the entire web platform. The reference implementation is deliberately small — two files, `html6.js` and `html6.css` — and the proposal explicitly states its goal is not to replace JavaScript, CSS, or existing web standards, but to explore which common application behaviours could be expressed declaratively.

## Backwards Compatibility

Existing HTML should remain valid and usable alongside HTML6 features. Because HTML6 introduces no new parser and relies on doctype-and-attribute markers browsers already tolerate, an HTML6 document is simultaneously a valid HTML5 document; nothing in the proposal requires authors to choose one or the other.

## How these principles are used

Anyone proposing a new feature is asked, among other questions, why it belongs in HTML rather than JavaScript or CSS, how it progressively enhances existing HTML, how it affects accessibility and security, and how it behaves in browsers without HTML6 support. See [[Contributing]] for the full list of questions and how to raise a proposal.