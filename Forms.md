# Forms

Submission feedback is one of the most frequently reimplemented patterns on the web: disabling the button, swapping its label, showing an error summary, communicating status to assistive technology. HTML6 proposes expressing the common cases declaratively.

## Pending state on submission

```html
<form>
  <input name="email" type="email" required>

  <button type="submit" pending-text="Submitting...">
    Submit
  </button>
</form>
```

When the form is submitted, the runtime:

1. Disables the submit control.
2. Swaps its visible label to the value of `pending-text`.
3. Marks the control `aria-busy="true"` for the duration of the request.
4. Restores the original label and enabled state once the request settles (or on error, per below).

You can try this on the [[project site](https://colmlenehan-gh.github.io/HTML6/#forms)](https://colmlenehan-gh.github.io/HTML6/#forms).

## Validation feedback

HTML6 leans on the validation constraints browsers already support (`required`, `type="email"`, `pattern`, `minlength`, and so on) rather than inventing a parallel validation language. What it adds is presentation and announcement:

- **Error summaries** — a form-level region listing every failing field, rather than relying solely on the browser's native tooltip-per-field behaviour, which is easy to miss and inconsistent across browsers.
- **Accessible status communication** — validation failures are announced through a live region rather than only shown visually.
- **Disabled submission controls** — a submit button can be kept disabled until the form's constraints are satisfied, communicated declaratively rather than through a change-event handler.

## Why this belongs in HTML rather than JavaScript

The proposal's own contribution criteria (see [[Contributing]]) ask exactly this question of every new feature, and forms are the clearest case for it: virtually every form on the web needs a pending state and an error summary, the browser already has the validation primitives to detect the failing cases, and the only missing piece is a standard way to *present* that information. HTML6 argues that piece is worth being declarative, the same way `required` and `type="email"` already are.

## Fallback behaviour

If the runtime is not present, `pending-text` and any error-summary attributes are simply inert attributes with no effect — the form submits and validates using ordinary browser behaviour. Nothing about the markup is invalid or broken without HTML6.

## Related

- [[Semantic Elements]] — `<field-group>`, used to group related fields for error-summary purposes
- [[Accessibility]] — how validation and pending states are announced
- [[Declarative State]] — the state and action primitives forms build on