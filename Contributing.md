# Contributing

Contributions, technical discussion, experiments, and implementation feedback are welcome on HTML6.

## Proposing a new feature

When proposing a new feature, the maintainer asks that you consider seven questions:

1. **What problem does it solve?**
2. **Why should it belong in HTML rather than JavaScript or CSS?**
3. **How does it progressively enhance existing HTML?**
4. **How does it affect accessibility?**
5. **How does it affect security?**
6. **How does it behave in browsers without HTML6 support?**
7. **Can the feature be implemented without requiring a fundamentally different browser engine?**

These questions map directly onto the proposal's [[Design Principles]] — Declarative First, Progressive Enhancement, Accessibility by Default, Security by Default, Backwards Compatibility, and Browser Compatibility/Minimalism, respectively. A proposal that cannot answer all seven is unlikely to fit the shape of HTML6 as currently scoped, but is still worth raising as a discussion.

## Where to raise something

Open an [[issue](https://github.com/colmlenehan-gh/HTML6/issues)](https://github.com/colmlenehan-gh/HTML6/issues) or pull request against the main repository. For:

- **Specification questions or proposed wording** — reference `spec/HTML6-Proposal-0.1.md` and describe the change against it.
- **Runtime bugs or behaviour that doesn't match the spec** — reference the relevant file under `runtime/`, and include a minimal reproduction if possible.
- **New tests** — additions under `tests/` are welcome even without an accompanying feature change, particularly for edge cases in the current primitives ([[Declarative State]], [[Forms]], [[Partial Navigation]]).
- **Documentation** — corrections or additions to this wiki or the main `README.md`.

## Scope to keep in mind

Per [[Roadmap]], the project is explicitly experimental at version 0.1.0, and per the repository's disclaimer, it is an independent effort not affiliated with or endorsed by the W3C, WHATWG, or any browser vendor. Contributions should be made with that framing in mind — this is a proposal and reference implementation for experimentation, not a submission process for an existing standards track.

## License

HTML6 is released under the MIT License. See [`[LICENSE](https://github.com/colmlenehan-gh/HTML6/blob/main/LICENSE)`](https://github.com/colmlenehan-gh/HTML6/blob/main/LICENSE) in the repository for the full text. Copyright © 2026 Colm Lenehan.