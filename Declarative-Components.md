# Declarative Components

HTML6 does not introduce a new component system. It uses the Web Components and Shadow DOM capabilities browsers already ship, and adds a small amount of naming convention on top.

## Defining a component

```html
<component name="user-card">
  <template shadowrootmode="open">
    <article>
      <slot></slot>
    </article>
  </template>
</component>
```

## Using it

```html
<user-card>Colm Lenehan — Maintainer</user-card>
```

`<component name="user-card">` registers `user-card` as a custom element whose shadow root is built from the declarative `<template shadowrootmode="open">` it contains. The `<slot>` works exactly as it does in native Shadow DOM — content placed inside `<user-card>...</user-card>` is projected into the slot.

## Why declarative shadow DOM specifically

Declarative Shadow Root (`shadowrootmode`) already lets a component's shadow tree be described directly in HTML rather than constructed in a `<script>`. HTML6's `<component>` wrapper is a thin naming layer over that existing browser feature: it gives a component a `name` attribute the runtime uses to register the custom element, so authors do not need to write the `customElements.define(...)` call by hand for the common case.

This is a deliberate design choice consistent with the rest of the proposal (see [[Design Principles]]): HTML6 builds on browser primitives that already exist rather than introducing a parallel component model.

## Composing with state

Components declared this way can contain any other HTML6 primitive inside their template — `<state>`, `when`, `action` — the same as anywhere else in the document. See [[Declarative State]].

## Fallback behaviour

Without the runtime, `<component>` and its `<template shadowrootmode>` are inert: `<template>` content is not rendered by default, so the definition simply has no effect, and `<user-card>` is treated as an unknown element with no special rendering. There is no broken or partially-rendered state.

## Related

- [[Semantic Elements]] — the other structural elements HTML6 proposes
- [[Declarative State]] — state, actions, and `when` inside a component's template
- [[Roadmap]] — a more complete component model, including props/attribute passing, is listed as future work