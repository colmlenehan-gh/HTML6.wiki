# Roadmap

HTML6 is at version 0.1.0 and explicitly experimental: syntax, semantics, APIs, and runtime behaviour may change substantially between versions. This page lists the potential future work identified in the proposal.

## Potential future work

- **Expand the HTML6 specification** — formalise more of the behaviour currently defined only by the reference implementation, in `spec/HTML6-Proposal-0.1.md`.
- **Improve the reference runtime** — `runtime/html6.js` and `runtime/html6.css` remain intentionally small; expect ongoing refinement as edge cases are found.
- **Expand automated tests** — grow the suite under `tests/` alongside new or changed behaviour.
- **Improve declarative form capabilities** — beyond the pending-state and error-summary behaviour in [[Forms]] today.
- **Expand state expressions** — `when` currently supports simple equality checks (see [[Declarative State]]); richer expressions are under consideration.
- **Define a more complete component model** — today's `<component>` (see [[Declarative Components]]) is a thin naming layer over declarative Shadow DOM; a fuller model may address attribute/prop passing and lifecycle.
- **Improve navigation behaviour** — beyond whole-element replacement in [[Partial Navigation]].
- **Expand accessibility testing** — verify the defaults described in [[Accessibility]] against real assistive technology across more scenarios.
- **Investigate server-side integration** — how a server might participate in partial navigation or state hydration, rather than the runtime working purely client-side.
- **Prototype additional browser integrations** — beyond the `WKWebView`/MiniBrowser path in [[Browser Integration]].
- **Gather developer feedback** — from real usage rather than the reference examples alone.
- **Evaluate which features could realistically be proposed to existing web standards bodies** — HTML6 is an independent proposal today (see the disclaimer on the main repository page), not a submission to WHATWG or the W3C; whether any part of it should become one is an open question.

## Status of the semantic elements

The additional elements described in [[Semantic Elements]] (`<application>`, `<navigation>`, `<notice>`, `<timeline>`, `<item>`, `<field-group>`, `<output-region>`) are considered the least settled part of the current proposal, including whether some should instead be expressed as ARIA roles on existing elements.

## How to influence the roadmap

This list reflects direction, not commitments or timelines. If a particular item matters to your use case, or you have a feature to propose that isn't listed here, see [[Contributing]] for what to include when raising it.