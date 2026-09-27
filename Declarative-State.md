<html><head></head><body><h1>Declarative State</h1>
<p>HTML6's central idea is that a small piece of application state can be declared in markup, read by other elements, and mutated by user interaction — without hand-written event listeners.</p>
<h2>Declaring state</h2>
<pre><code class="language-html">&lt;state name="menu" value="closed"&gt;&lt;/state&gt;
</code></pre>
<p>A <code>&lt;state&gt;</code> element has a <code>name</code> and an initial <code>value</code>. It holds no visible content; it exists so other elements can reference it by name.</p>
<h2>Reading state: <code>when</code></h2>
<p>Any element can conditionally render based on a state's value using the <code>when</code> attribute:</p>
<pre><code class="language-html">&lt;div when="menu == open"&gt;
  Menu content
&lt;/div&gt;
</code></pre>
<p>The runtime shows or hides the element as the referenced state changes, and pairs the transition with the appropriate live-region behaviour so assistive technology is notified (see [[Accessibility]]).</p>
<h2>Mutating state: <code>action</code></h2>
<p>Buttons (or any actionable element) change state declaratively with <code>action</code> and <code>target</code>:</p>
<pre><code class="language-html">&lt;button action="toggle" target="menu"&gt;
  Menu
&lt;/button&gt;
</code></pre>
<h3>Available actions</h3>

Action | Effect
-- | --
set | Assigns the value in the value attribute to the target state
toggle | Flips a state between its two declared values
increment | Increases a numeric state by 1
decrement | Decreases a numeric state by 1
show | Forces a state to its "visible" value
hide | Forces a state to its "hidden" value


<p><code>set</code> is the most general case and takes an explicit value:</p>
<pre><code class="language-html">&lt;button action="set" target="counter" value="10"&gt;
  Set to 10
&lt;/button&gt;
</code></pre>
<h2>A complete example</h2>
<pre><code class="language-html">&lt;state name="counter" value="0"&gt;&lt;/state&gt;

&lt;output show="counter"&gt;0&lt;/output&gt;

&lt;button action="decrement" target="counter"&gt;−1&lt;/button&gt;
&lt;button action="increment" target="counter"&gt;+1&lt;/button&gt;
&lt;button action="set" target="counter" value="0"&gt;Reset&lt;/button&gt;
</code></pre>
<p>You can try this exact example live on the <a href="https://colmlenehan-gh.github.io/HTML6/#state">project site</a>.</p>
<h2>Why markup instead of a script</h2>
<p>The same behaviour is trivial to write in JavaScript — a handful of <code>addEventListener</code> calls and a variable. HTML6's argument is not that the declarative form is more powerful, but that:</p>
<ul>
<li>it is legible without reading any script,</li>
<li>it degrades safely when the runtime is absent (the button simply does nothing, rather than throwing),</li>
<li>and it gives tooling (accessibility checkers, static analysis, other runtimes) a stable, parseable contract to inspect.</li>
</ul>
<p>See [[Design Principles]] for the reasoning in full, and [[Roadmap]] for where the state model is expected to grow (compound expressions beyond simple equality, for instance).</p></body></html># Declarative State

HTML6's central idea is that a small piece of application state can be declared in markup, read by other elements, and mutated by user interaction — without hand-written event listeners.

## Declaring state

```html
<state name="menu" value="closed"></state>
```

A `<state>` element has a `name` and an initial `value`. It holds no visible content; it exists so other elements can reference it by name.

## Reading state: `when`

Any element can conditionally render based on a state's value using the `when` attribute:

```html
<div when="menu == open">
  Menu content
</div>
```

The runtime shows or hides the element as the referenced state changes, and pairs the transition with the appropriate live-region behaviour so assistive technology is notified (see [[Accessibility]]).

## Mutating state: `action`

Buttons (or any actionable element) change state declaratively with `action` and `target`:

```html
<button action="toggle" target="menu">
  Menu
</button>
```

### Available actions

| Action | Effect |
|---|---|
| `set` | Assigns the value in the `value` attribute to the target state |
| `toggle` | Flips a state between its two declared values |
| `increment` | Increases a numeric state by 1 |
| `decrement` | Decreases a numeric state by 1 |
| `show` | Forces a state to its "visible" value |
| `hide` | Forces a state to its "hidden" value |

`set` is the most general case and takes an explicit value:

```html
<button action="set" target="counter" value="10">
  Set to 10
</button>
```

## A complete example

```html
<state name="counter" value="0"></state>

<output show="counter">0</output>

<button action="decrement" target="counter">−1</button>
<button action="increment" target="counter">+1</button>
<button action="set" target="counter" value="0">Reset</button>
```

You can try this exact example live on the [[project site](https://colmlenehan-gh.github.io/HTML6/#state)](https://colmlenehan-gh.github.io/HTML6/#state).

## Why markup instead of a script

The same behaviour is trivial to write in JavaScript — a handful of `addEventListener` calls and a variable. HTML6's argument is not that the declarative form is more powerful, but that:

- it is legible without reading any script,
- it degrades safely when the runtime is absent (the button simply does nothing, rather than throwing),
- and it gives tooling (accessibility checkers, static analysis, other runtimes) a stable, parseable contract to inspect.

See [[Design Principles]] for the reasoning in full, and [[Roadmap]] for where the state model is expected to grow (compound expressions beyond simple equality, for instance).