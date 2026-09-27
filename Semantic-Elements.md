<html><head></head><body><h1>Semantic Elements</h1>
<p>Alongside its behavioural attributes, HTML6 proposes a small set of additional elements for structures that recur in application interfaces but have no dedicated tag in HTML5.</p>

Element | Intended use
-- | --
<application> | Wraps the interactive region of a page — the boundary the HTML6 runtime treats as its scope
<navigation> | A primary navigation region, distinct from a generic <nav> in that HTML6 attaches navigation-specific ARIA behaviour to it
<notice> | An in-page message intended to be announced — status text, banners, confirmations
<timeline> | A sequence of chronological or ordered entries
<item> | A single entry within a <timeline> or similar list-like container
<field-group> | Groups related form fields with appropriate labelling and error-summary behaviour (see [[Forms]])
<output-region> | A region whose content is expected to update in response to state or navigation changes, wired for live-region announcement


<h2>Example</h2>
<pre><code class="language-html">&lt;application&gt;
  &lt;navigation&gt;
    &lt;a href="/"&gt;Home&lt;/a&gt;
    &lt;a href="/about"&gt;About&lt;/a&gt;
  &lt;/navigation&gt;

  &lt;main&gt;
    &lt;timeline&gt;
      &lt;item&gt;Account created&lt;/item&gt;
      &lt;item&gt;Email verified&lt;/item&gt;
      &lt;item&gt;First project started&lt;/item&gt;
    &lt;/timeline&gt;
  &lt;/main&gt;
&lt;/application&gt;
</code></pre>
<h2>Why new elements rather than <code>class</code> or ARIA alone</h2>
<p>A <code>&lt;div class="navigation"&gt;</code> carries no meaning to anything that doesn't already know your CSS conventions. HTML6's position is that structures common enough to appear on nearly every non-trivial application page are worth naming as elements, the same argument that justified <code>&lt;nav&gt;</code>, <code>&lt;article&gt;</code>, and <code>&lt;aside&gt;</code> in HTML5. Where an element's purpose overlaps with an existing ARIA role, the runtime applies that role automatically, so authors do not need to duplicate <code>role="navigation"</code> on top of <code>&lt;navigation&gt;</code>.</p>
<h2>Compatibility</h2>
<p>None of these elements require a new parser. Browsers today already accept and render unrecognised elements as anonymous inline boxes, so a page using <code>&lt;application&gt;</code> or <code>&lt;timeline&gt;</code> is valid, harmless HTML5 with or without the HTML6 runtime loaded. The runtime is what attaches the semantics, styling hooks, and accessibility behaviour on top.</p>
<h2>Status</h2>
<p>These elements are the least settled part of the proposal — see [[Roadmap]] for open questions, including whether some should instead be proposed as new ARIA roles on existing elements rather than new tag names. Feedback is welcome; see [[Contributing]].</p></body></html>