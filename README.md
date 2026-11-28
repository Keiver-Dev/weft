# Weft

> Write your UI in HTML + CSS. Get a native desktop UI in Rust. No WebView, no JavaScript engine.

**Weft** is a source-to-source translator from a well-defined subset of HTML + CSS to [GPUI](https://www.gpui.rs/), the GPU-accelerated UI framework behind the Zed editor. Its fidelity is not assumed: it is **measured against a real browser**.

**Status:** idea and research plan. There is no code yet. This document describes the goal, the approach, what has been checked so far (documentation only) and what still has to be proven.

---

## Table of contents

1. [The idea in one minute](#the-idea-in-one-minute)
2. [What Weft is, and what it is not](#what-weft-is-and-what-it-is-not)
3. [Why it exists](#why-it-exists)
4. [How it works](#how-it-works)
5. [How reliability is measured](#how-reliability-is-measured)
6. [The compatibility contract](#the-compatibility-contract)
7. [Feasibility: what we know and what we don't](#feasibility-what-we-know-and-what-we-dont)
8. [Prior work](#prior-work)
9. [Roadmap](#roadmap)
10. [Decision points](#decision-points)
11. [Risks and mitigations](#risks-and-mitigations)
12. [Open questions](#open-questions)
13. [Contributing](#contributing)

---

## The idea in one minute

Someone who already knows HTML and CSS writes an interface with those technologies and gets a **native desktop interface** rendered by GPUI, with no embedded web engine.

Weft is a **compiler**, not a runtime: HTML + CSS go in, GPUI code comes out. Anything that cannot be translated faithfully is **rejected with a clear error**, never silently approximated.

**Order of work:** first a reliable library; once it is demonstrated, decide how to use it (for example, something Tauri-like, but without a WebView).

## What Weft is, and what it is not

**It is:**

- A translator (source-to-source compiler) for a **well-defined subset** of HTML and CSS.
- A project whose fidelity is **measured against a browser**, case by case.
- A tool with a strict rule: unsupported input produces a located diagnostic, not a guess.

**It is not:**

- **Not a framework.** No runtime, components, state management or event system.
- **Not a browser.** No JavaScript, no DOM at runtime.
- **Not "all of CSS".** The supported subset is whatever the experiments can prove.

## Why it exists

Today there are three ways to build a desktop app with a web-style UI. Weft targets the third.

|Path|What it gives you|What it costs|
|---|---|---|
|**WebView** (Tauri-style)|Reuses HTML, CSS and JavaScript as they are|Depends on each OS's web engine (WebView2, WebKitGTK, WKWebView): the same CSS can look different per platform, plus the cost of a JS engine|
|**Native framework with its own API** (GPUI)|GPU rendering, identical result on every platform|You must learn a new API; web knowledge and web designs are not reusable|
|**HTML + CSS translated to GPUI** (Weft)|Write HTML + CSS, get native GPUI, no WebView, no JavaScript|Only a subset of HTML/CSS works; it must be defined and verified|

The value of this path is **trust**. If the translator fails silently, or behaves differently from the browser without telling you, the developer loses the whole benefit of "I already know this language". That is why the project **proves equivalence before widening coverage**.

## How it works

A linear pipeline:

```
HTML + CSS
   │
   ▼
1. Parser & validation   → rejects unsupported input, with where and why
   │
   ▼
2. Resolution            → cascade, inheritance, variables, rem → final values
   │
   ▼
3. Style IR              → GPUI-independent intermediate representation
   │
   ▼
4. GPUI generator        → emits Rust code using the GPUI API
   │
   ▼
5. GPUI                  → computes layout and paints
```

**Why a Style IR?** Only the generator knows GPUI. Since GPUI's API changes often, a version bump affects one component rather than the whole translator. It also allows a second generator (for example, one that only computes geometry for tests) and swapping the renderer if needed.

**Output form:** by default Weft generates **readable, version-controllable Rust code**, not an interpreter, to avoid introducing a runtime. This is revisited if the lab or the use cases demand it.

**Non-negotiable rules:**

1. Do not accept properties or elements that have no implementation.
2. Do not silently simulate behavior that does not exist.
3. Emit an error or warning, with source location, for anything unsupported.
4. Same input, same output (deterministic).

## How reliability is measured

Weft does not rely on assumptions about GPUI. Reliability is demonstrated with an **equivalence lab**: a browser acts as the oracle, and the translator's output is compared with it, case by case.

A neutral **JSON case file** describes each test once. From it the lab generates the reference HTML/CSS, the translator input and the expected data. Both sides share window size, content, font, colors and scale.

Three things are compared **separately**:

|Dimension|What is compared|Notes|
|---|---|---|
|**Geometry**|Position and size of every element (`getBoundingClientRect()` on the web vs. the bounds computed in GPUI)|Most reliable: independent of antialiasing|
|**Appearance**|Screenshots of both sides, pixel diff with a defined tolerance|Prone to false negatives from antialiasing|
|**Behavior**|Reaction to window resizing (800×600, 1200×600, 400×600, 200×600)|An initial match does not prove compatibility|

The lab **starts with Flexbox**: it is widely used and exposes differences quickly. It is not enough to show that three elements sit in a row; the lab must show **how space is distributed when it runs short** (`flex-grow`, `flex-shrink`, `flex-basis`).

## The compatibility contract

Lab results feed a compatibility contract with three levels:

|Level|Meaning|
|---|---|
|**S1**|Direct, guaranteed translation|
|**S2**|Adapted translation, with documented behavior (compensation rules)|
|**S3**|Unsupported: the translator rejects it with a diagnostic|

> A property with no contract entry and no test cases is **not supported**.

The contract is **the outcome of the experiments, not a list of prior assumptions.**

## Feasibility: what we know and what we don't

**Provisional verdict:** viable as a bounded research project; no technical blocker has been found. Three uncertainties must be measured before promising fidelity: **layout defaults (mainly `box-sizing`), text, and GPUI API stability.**

> The verification so far is **documentary only**: published docs, READMEs and docs.rs pages. The GPUI source for `style.rs` and `taffy.rs` has **not** been read yet, and nothing has been executed.

|Question|Finding|Confidence|
|---|---|---|
|Does GPUI use Taffy for layout?|Yes. Taffy's README lists Zed (through GPUI) among its users. According to DeepWiki, GPUI's `Style` is converted to a Taffy style when layout is requested, and text/image nodes are measured with a custom function.|High for the general fact; detail comes from a secondary source|
|Does Taffy follow CSS rules?|Implements Block, Flexbox and Grid, and its README claims faithful behavior.|Project's own claim; measuring it is the lab's job|
|`box-sizing`|GPUI's `Style` has 38 fields and none is `box_sizing`. In Taffy 0.10.1 the style trait defaults to `border-box`, while CSS defaults to `content-box`. Hypothesis: GPUI always works in border-box.|Pending: read how GPUI builds the Taffy style|
|Flex defaults|GPUI docs indicate `flex_grow` 0.0 and `flex_shrink` 1.0, same as CSS. Unconfirmed: `flex_basis`, automatic minimum size, `align_items`.|Partial|
|Text|`Style` has no line-height field; text goes through `TextStyleRefinement`, and GPUI has its own measuring and line-breaking system. On Windows, Zed uses DirectWrite for text and DirectX 11 for drawing, so text may vary per OS.|Unverified; **high risk**|
|Measuring per-element geometry|Each element goes through `request_layout`, `prepaint` (which receives its bounds) and `paint`. The `canvas` element exposes those bounds, and the community crate `woocraft` uses it for an `on_prepaint` hook.|Plausible, untested|
|Platforms|Zed, built on GPUI, runs on Windows, macOS and Linux; the stable Windows release shipped in October 2025.|High|
|Stability and license|GPUI docs show version 0.2.2, Apache-2.0, pre-1.0 with frequent breaking changes. Community forks exist (e.g. `gpuice`, `xgpui`).|High|

The practical consequence: **the first task is not writing the translator, it is Phase 0**: read the chosen GPUI version's code, confirm defaults, and build the geometry measurement.

## Prior work

No CSS-to-GPUI translator with equivalence verification was found. That is the gap Weft fills. (The search was not exhaustive.) Nearby projects and reusable parts:

|Project|What it does|Relation to Weft|
|---|---|---|
|**Blitz** (Dioxus)|Native HTML/CSS engine, beta. `blitz-dom` resolves styles (Stylo), layout (Taffy) and text (Parley); `blitz-html` parses HTML; it draws with its own renderer. Apache-2.0 and MIT. Basis of Dioxus Native.|Closest: same goal (HTML/CSS without a WebView) but it does not draw with GPUI. Candidate to reuse for parsing and cascade.|
|**oxidize-html** (GPUI backend)|GPUI backend for its own HTML engine: converts draw commands into GPUI elements. Version 0.1.x.|Different approach: layout is computed by its engine and GPUI only paints, so GPUI's layout is not used. Very young.|
|**gpui-rsx**|JSX-like macro where standard HTML tags become `div()`.|Solves syntax, not CSS.|
|**gpui-component**|60+ component library for GPUI, with a `WebView` element based on Wry.|Does not translate HTML/CSS. Shows the WebView path already exists inside GPUI.|

**Implication:** before writing a custom parser and cascade, Phase 0 evaluates whether `blitz-dom` can be used as the **input** (parsing, cascade and layout resolved) and GPUI generated from the resolved tree. This is **not proven**: Blitz's README does not explicitly say `blitz-dom` works without its renderer, although it lists drawing in separate crates.

## Roadmap

The research advances **CSS system by system, from highest to lowest priority**, then HTML, then both together until there is a reliable package. Each phase ends with: recorded results, preserved test cases, updated contract entries, and the matching support added to the translator.

### Stage A: Foundations

**Phase 0: Prior verification** (priority: very high)

1. Pin the GPUI version, the font and the shared scale.
2. Read `style.rs` and `taffy.rs` of that version; confirm defaults (`box-sizing`, automatic minimum size, `align-items`).
3. Write the case format with 3–4 Flexbox cases.
4. Implement the web side (HTML/CSS + `getBoundingClientRect` extraction) and the GPUI side with geometry measurement.
5. Compare, record results, create the first S1, S2 and S3 entries.
6. Test whether `blitz-dom` works as the translator's input.

**Exit criteria:** a working geometry lab for a handful of cases, confirmed (or corrected) GPUI defaults, and a decision on reusing Blitz.

### Stage B: CSS research

|Phase|System|Priority|
|---|---|---|
|1|**Flexbox**|Very high|
|2|**Dimensions and box model**|Very high|
|3|**Colors, backgrounds and borders**|Very high|
|4|**Typography and text**|Very high|
|5|**Positioning and overflow**|High|
|6|**CSS Grid**|High|
|7|**Transforms and animations**|Medium|
|8|**Shadows and effects**|Medium|
|9|**Selectors and pseudo-classes**|Medium|

Notes:

- Phase 1 must prove space distribution under shortage, not just alignment.
- Phase 2 is where `box-sizing` and other default differences get compensated (S2) or rejected (S3).
- Phase 4 gets its own phase because text is the highest-risk area: compare **metrics**, not only pixels, and ensure the same font and metrics on both sides and on all three OSes.

### Stage C: HTML research

Once the CSS foundations are solid, the same lab method is applied to HTML:

- Define the **supported subset of elements** (structure, text, inline elements, lists, images) and reject the rest with diagnostics.
- Parsing and validation: malformed markup, entities, whitespace handling.
- Default (user-agent) styles per element, which must match the browser's.
- Mapping elements to GPUI constructs, with S1/S2/S3 entries per element and attribute.
- Document what happens with attributes and elements outside the subset.

**Exit criteria:** a contract entry (with test cases) for every supported element and attribute.

### Stage D: HTML + CSS together

- Full pipeline: parser → resolution (cascade, inheritance, variables, `rem`) → Style IR → GPUI generator.
- Validate against **real-world interface samples** (not only synthetic cases) to check the subset covers real UIs.
- Decide how to handle styles that change at runtime (open question), keeping the "no runtime" principle in mind.
- Confirm determinism: same input, same output.

**Exit criteria:** end-to-end translation of representative interfaces, with the lab passing and every unsupported construct rejected with a located diagnostic.

### Stage E: Reliable package

- Public API and CLI for the translator.
- Quality diagnostics (location, cause, suggested alternative when one exists).
- Contract published as documentation; every supported property links to its cases.
- CI running the lab on **Windows, macOS and Linux**.
- Pinned, documented GPUI version policy and an upgrade procedure (touching only the generator).
- First tagged release (**0.1**) with a stated compatibility guarantee.

### Stage F: What to build on top

Only after the library is demonstrated, choose how to use it, for example a Tauri-like tool without a WebView. This is deliberately **out of scope until the library is reliable**.

## Decision points

When the first phases finish, the results decide between three paths:

1. **GPUI covers the chosen subset with high equivalence** → a thin generator that maps almost one-to-one.
2. **GPUI covers nearly everything, with fixable differences** → a generator with compensation rules (level S2).
3. **Fundamental differences in layout or text** → compute layout outside GPUI (for example, Taffy configured separately) and emit already-resolved positions, or implement custom capabilities.

## Risks and mitigations

|Risk|Mitigation|
|---|---|
|GPUI's API changes often and there are several forks|Style IR with an isolated generator; pin a concrete version in the lab|
|`box-sizing` and other defaults differ from CSS|Measure them in Phase 0 and compensate in the generator (S2)|
|Text and fonts don't match across engines or OSes|Dedicated text phase; compare metrics, not just pixels|
|Antialiasing differences causing false negatives|Separate geometry from appearance; pixel tolerance|
|The subset grows out of control|Every new property requires an entry and test cases|
|Scope drifts toward a framework (state, events, components)|Keep the "what it is not" section as the boundary|
|Overlap with Blitz and similar projects|Evaluate in Phase 0 and decide what to reuse|

## Open questions

- Which GPUI base: the Zed git dependency, the 0.2.x crates.io release, or a fork?
- How does GPUI build the Taffy style (`box-sizing`, automatic minimum size, `align-items`)?
- How to reliably obtain each element's computed bounds?
- How to guarantee the same font and text metrics on both sides and on the three OSes?
- Reuse `blitz-dom` or Stylo for parsing and cascade, or write our own?
- Is the output generated Rust code or an interpreted IR?
- What happens with styles that change at runtime?

## Contributing

The project is at the research stage; the most useful help right now is **knowledge**:

- **GPUI or Taffy internals:** confirm or correct the hypotheses in the feasibility section.
- **Stylo, Blitz or layout engines:** weigh in on reusing them.
- **Real interfaces:** review whether the initial HTML/CSS subset covers UIs you already know.
- **Base version:** help decide which GPUI version to build on.

## License

MIT - License
