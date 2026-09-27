# Accessibility

Accessibility is one of HTML6's [[Design Principles]] rather than a feature bolted on afterward: the reference implementation attaches ARIA behaviour to several of the proposal's primitives by default.

## What the reference implementation provides

- **Navigation semantics** — `<navigation>` carries the appropriate landmark role automatically, without requiring authors to add `role="navigation"` themselves.
- **Live regions** — transitions driven by `when` (see [[Declarative State]]) are paired with live-region behaviour, so content appearing or disappearing is announced to assistive technology rather than only changing visually.
- **Status announcements** — `<notice>` elements (see [[Semantic Elements]]) and form validation feedback (see [[Forms]]) are announced through the same live-region mechanism.
- **List / list-item semantics** — `<timeline>` and `<item>` carry list and listitem roles so they are navigable the way any other list is.
- **Hidden-state management** — elements toggled via `when` are removed from the accessibility tree when hidden, not merely hidden visually, so they are not reachable by keyboard or screen reader while inactive.
- **Form error reporting** — validation failures are surfaced through an accessible error summary and announced, rather than relying solely on a browser's native per-field tooltip (see [[Forms]]).
- **Focus management following partial navigation** — after a `update`/`history` link (see [[Partial Navigation]]) replaces a region of the page, focus is moved into the new content so a keyboard or screen-reader user is not left on a control that no longer has context.

## What HTML6 does not do

The proposal is explicit that it does not intend to make accessibility automatic in every situation. Authors remain responsible for:

- Meaningful text content, labels, and alt text.
- Correct use of heading levels and document structure.
- Choosing the right primitive for the job — for example, using `<timeline>`/`<item>` only where the content genuinely is a sequence.
- Testing with real assistive technology; automated defaults reduce common mistakes, they do not replace verification.

## Why this matters to the proposal's design

Several of HTML6's other principles depend on accessibility being handled at the runtime level rather than left to each author to reimplement: if declarative state, forms, and navigation are meant to replace hand-written JavaScript for common cases, they need to replace the accessibility work that careful hand-written JavaScript would also have included, or the declarative version is a regression. This is also why accessibility is listed as a required consideration for any new feature proposal — see [[Contributing]].

## Related

- [[Declarative State]], [[Forms]], [[Partial Navigation]] — where the behaviour described above is anchored
- [[Design Principles]] — "Accessibility by Default" in full