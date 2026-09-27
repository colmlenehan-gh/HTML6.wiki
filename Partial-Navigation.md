# Partial Navigation

A link can ask HTML6 to replace only part of the current page with part of the destination page, instead of performing a full page load.

## Basic usage

```html
<a
  href="/inbox"
  update="#content"
  history="push">
  Inbox
</a>
```

- `href` — the destination URL. This is a real, working URL; the link is a valid ordinary anchor with or without the runtime.
- `update` — a selector identifying the region of the *current* page to replace.
- `history` — how the navigation affects browser history. `push` adds a new history entry; omitting it, or other values the proposal may define, controls whether the URL bar and back button are affected.

## How it works

1. The runtime intercepts the click.
2. It fetches the destination URL.
3. It extracts the element matching the same selector (`#content` in the example above) from the *fetched* document.
4. It replaces the matching element in the *current* document with that extracted content.
5. It updates history according to the `history` attribute.
6. Focus is moved to the newly inserted region, so keyboard and screen-reader users are not left focused on a control that no longer makes sense in context (see [[Accessibility]]).

## Fallback behaviour

If the fetch fails, if the destination page has no element matching the selector, or if the runtime is not loaded at all, the link falls back to an ordinary full navigation. This is not an edge case being tolerated — it is the design: `<a href="/inbox">` is a complete, correct link on its own, and `update`/`history` are progressive enhancements layered on top of it. A user, or a search engine crawler, never encounters a link that only works with JavaScript.

## Why not a JavaScript router

Client-side routers duplicate the browser's own navigation model — they intercept clicks, manage a virtual history stack, and re-render. HTML6's position is that the fetch-and-swap pattern used by most of them is common enough, and simple enough in the typical case, to express as link attributes rather than application code, while leaving the escape hatch (a real `href`, a real page at that URL) fully intact.

## Related

- [[Semantic Elements]] — `<output-region>`, for content expected to update as a result of partial navigation
- [[Accessibility]] — focus management after a partial update
- [[Roadmap]] — open questions, including richer update strategies beyond whole-element replacement