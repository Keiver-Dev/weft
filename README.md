# Weft

> Write your UI in HTML + CSS. Get a native desktop UI in Rust. No WebView, no JavaScript engine.

**Weft** (working name) is a source-to-source translator from a well-defined subset of HTML + CSS to [GPUI](https://www.gpui.rs/), the GPU-accelerated UI framework behind the Zed editor. Its fidelity is not assumed: it is **measured against a real browser**.

**Status:** research stage. A first compatibility lab has run (21 cases, Gate A approved on 2026-11-22; see [Lab results so far](#lab-results-so-far)). The translator pipeline described below is still a plan. This document describes the goal, the approach, what has been verified and what still has to be proven.

---

## Table of contents

1. [The idea in one minute](#the-idea-in-one-minute)
2. [What Weft is, and what it is not](#what-weft-is-and-what-it-is-not)
3. [Why it exists](#why-it-exists)
4. [How it works](#how-it-works)
5. [How reliability is measured](#how-reliability-is-measured)
6. [The compatibility contract](#the-compatibility-contract)
7. [Scoping CSS with Tailwind as a reference](#scoping-css-with-tailwind-as-a-reference)
8. [Feasibility: what we know and what we don't](#feasibility-what-we-know-and-what-we-dont)
9. [Lab results so far](#lab-results-so-far)
10. [Prior work](#prior-work)
11. [Roadmap](#roadmap)
12. [Decision points](#decision-points)
13. [Risks and mitigations](#risks-and-mitigations)
14. [Open questions](#open-questions)
15. [Contributing](#contributing)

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

In the CSS scoping methodology below, the same three levels are described as _Compatible_ (S1), _Adaptable_ (S2) and _Not compatible_ (S3).

## Scoping CSS with Tailwind as a reference

Weft does not implement CSS as a full standard and does not build a browser engine. The research does not start from _everything CSS allows_, but from **the capabilities needed to build real interfaces**. To keep the research surface small without giving up complete, good-looking applications, Weft uses **Tailwind CSS as a reference catalog** of what is worth investigating.

### Who is responsible for what

|Element|Responsibility|
|---|---|
|**Tailwind CSS**|Reference for identifying utilities and visual capabilities|
|**Compatibility lab**|Investigate and verify behavior in GPUI|
|**Weft**|Define and translate the compatible capabilities|
|**GPUI**|Provide the native UI and rendering capabilities|

Tailwind does **not** decide what Weft supports. Its catalog only nominates what deserves investigation; final compatibility depends on GPUI's real capabilities and on the equivalences that can be built with its existing APIs.

### Initial catalog

Tailwind's utilities, grouped by functional area, form the initial universe of research. **It is not an obligation to implement any of it.**

|Area|Capabilities|
|---|---|
|Layout|Display, Flexbox and Grid|
|Dimensions|Width, height, min-width, max-width, aspect ratio|
|Spacing|Margin, padding and gap|
|Typography|Font size, weight, line-height and alignment|
|Colors|Text, background and border colors|
|Backgrounds|Backgrounds and their main properties|
|Borders|Width, style and radius|
|Effects|Shadows, opacity and visual effects|
|Overflow|Content control and scrolling|
|Position|Relative, absolute and positioning|
|Transforms|Translate, scale and rotate|
|Transitions|Transitions and animations|
|Interactivity|Hover, focus, active and disabled|
|Responsive|Adapting to different sizes|

### Keeping the scope small

- **No unnecessary CSS.** A capability enters the scope only when it has practical use for building desktop interfaces. Print-related properties, advanced editorial composition and browser-specific behaviors are out unless they bring value to the apps Weft targets.
- **Not because Tailwind has it.** Every selection must answer a concrete visual or functional need.
- **No arbitrary values at first.** Tailwind allows arbitrary values and custom properties; Weft does not need them initially. The first scope prioritizes common utilities, usual values, frequent combinations and the behaviors needed for complete interfaces. Arbitrary values can be investigated later, when there is a justified need and a viable GPUI equivalent.

### Reference for defaults: Tailwind or plain CSS

Tailwind's CSS is configured differently from a browser's default CSS, so the two cannot be mixed in the lab:

- **Preflight.** Tailwind injects a reset before any class: `box-sizing: border-box` everywhere, zeroed margins, unstyled headings and lists, block-level images, and so on. Chromium with plain CSS starts from the browser's own stylesheet (default body margin, `content-box`, heading margins).
- **Multi-property utilities.** A utility can set more than one property (for example, `text-xl` sets both font size and line height), and its values come from Tailwind's scales, not from arbitrary CSS lengths.
- **Version.** The same class name can resolve to different values between Tailwind versions.

If the oracle were Chromium with plain CSS and Weft's input were Tailwind-style utilities, the lab would report differences that are **not GPUI errors** but a mismatch of baselines.

**Working decision (conditional on Phase 0):** if GPUI's style helpers are confirmed to follow Tailwind's values (scales, defaults) rather than plain CSS, then **Tailwind, with a pinned version and Preflight included, is the reference for defaults**, and the oracle is **Chromium rendering Tailwind**. The case file then describes each test in that vocabulary, and both the reference HTML and Weft's input come from it. If it is not confirmed, the reference is plain CSS with an explicit reset shared by both sides. In either case the baseline is defined, pinned and recorded **before anything is measured**.

**Evidence so far (documentation only):** GPUI's `Styled` trait describes itself as a utility-CSS-like styling API, its doc comments link to Tailwind's documentation, and its helpers are named after Tailwind utilities (`flex_col`, `gap_4`, `rounded_lg`, `truncate`, `line_clamp`). Matching names do **not** prove matching values or a Preflight-like base: Phase 0 still has to check the scales (what `gap_4` measures) and individual cases such as `flex_1`, where Tailwind means `flex: 1 1 0%` (grow, shrink and a zero basis).

**Update from the first lab run:** it used plain CSS with explicit values and adopted universal `border-box` (decision D6), which is also what Preflight does. So the shared-reset branch is already in use for box sizing; what remains open is whether the _scales_ of GPUI's helpers (`gap_4`, `p_4`, ...) follow Tailwind.

### Lab method: whole components, not isolated utilities

A real interface never uses a CSS property on its own; it uses combinations that interact. So the lab does not stop at checking each utility in isolation (isolated cases remain useful to pin down individual behavior, starting with Flexbox). **The research focuses mainly on complete components that use several utilities at once**, for example:

```html
<div class="flex flex-col gap-4 p-4 min-w-0">
  <div class="flex items-center justify-between">
    <h2 class="text-xl font-bold">Dashboard</h2>
    <button class="rounded-lg px-4 py-2 bg-blue-600 text-white">
      Save
    </button>
  </div>
</div>
```

Two references are compared:

- **Chromium:** the reference behavior, rendering the same input with the chosen baseline (see above).
- **GPUI:** the behavior Weft will use as its native implementation.

The comparison looks for matches, dimension differences, alignment differences, distribution differences, visual rendering differences, and capabilities GPUI does not provide.

**Combinations that get special attention:**

|Combination|What to investigate|
|---|---|
|Flex + `min-width`|Minimum-size behavior|
|Flex-shrink + box sizing|Shrinking and resulting dimensions|
|Gap + padding|How space is distributed|
|Overflow + Flexbox|Clipping and scrolling|
|Absolute position + relative dimensions|Positioning|
|Grid + min/max dimensions|Distribution and constraints|
|Typography + width|Line breaks and measurements|
|Flex + alignment + responsive|Component adaptation|

More combinations are added as needs appear during the research.

**Reference components** representative of a desktop app: panels, sidebars, top bars, buttons, forms, cards, lists, menus, containers and multi-column layouts. Every element has an identifier so its dimensions and position can be located and compared individually; the visual comparison catches differences that an isolated measurement could miss.

### What gets into Weft

A utility or combination joins the supported surface when it meets all of these criteria:

1. It has real use for building interfaces.
2. It belongs to the surface selected using Tailwind as a reference.
3. Its behavior has been investigated in the lab.
4. There is a suitable equivalent in GPUI, or a viable adaptation.
5. It can be documented and maintained through compatibility tests.

An _Adaptable_ capability does not mean modifying GPUI: the adaptation lives **inside Weft's translation**, using the APIs and compositions GPUI already provides. If no adequate solution exists, the capability stays out of the supported scope. **No new functionality is implemented inside GPUI to match a CSS utility**: the goal is to adapt the visual intent, not to extend the native engine.

### Results log

The lab keeps a record of every capability investigated, so tests can be repeated when GPUI changes version and regressions can be detected. Each entry identifies:

- Utility or group of utilities, and the component used.
- Combinations investigated.
- GPUI version and relevant dependency versions.
- Tailwind version (or the shared reset) used on the reference side.
- Chromium result and GPUI result.
- Differences found and possible adaptation.
- Compatibility status (S1 / S2 / S3).

### Vocabulary, semantics and translation

Using Tailwind as a reference does not mean reproducing its infrastructure. Three concepts are kept apart:

1. **Utility vocabulary:** the classes and combinations used to describe an interface.
2. **Visual semantics:** the real meaning of those utilities and the CSS properties they represent.
3. **Native translation:** how Weft turns that visual intent into structures and operations compatible with GPUI.

This lets Weft use a Tailwind-inspired catalog without depending on its compiler, configuration, plugins or behavior. Whether to accept Tailwind's syntax directly or keep an own API based on its utilities **is decided later**.

### Expected outcome

- A delimited catalog of visual utilities.
- A classification of compatible, adaptable and not-compatible capabilities.
- A set of complete reference components.
- Evidence for every combination investigated.
- Translation rules backed by results.
- A lab able to detect GPUI changes and regressions.

The result is not a full implementation of CSS or a reproduction of Tailwind. It is **a controlled visual surface, broad and coherent enough to build complete desktop applications.**

> **Weft does not need to implement all of CSS to build good interfaces.** Less unnecessary surface, more demonstrated compatibility, and a scope that can be maintained in the long run.

## Feasibility: what we know and what we don't

**Provisional verdict:** viable as a bounded research project; no technical blocker has been found. Three uncertainties must be measured before promising fidelity: **layout defaults (mainly `box-sizing`), text, and GPUI API stability.**

> The first findings below were **documentary** (published docs, READMEs and docs.rs pages). Since then a first lab run (see [Lab results so far](#lab-results-so-far)) has tested part of them experimentally; rows marked _lab_ come from it.

|Question|Finding|Confidence|
|---|---|---|
|Does GPUI use Taffy for layout?|Yes. Taffy's README lists Zed (through GPUI) among its users. According to DeepWiki, GPUI's `Style` is converted to a Taffy style when layout is requested, and text/image nodes are measured with a custom function.|High for the general fact; detail comes from a secondary source|
|Does Taffy follow CSS rules?|Implements Block, Flexbox and Grid, and its README claims faithful behavior. **Lab:** Taffy 0.15.1 in isolation matched Chromium on every case except `c15` (no `order` property).|High for the layout cases tested (lab)|
|`box-sizing`|GPUI's `Style` has 38 fields and none is `box_sizing`. In Taffy 0.10.1 the style trait defaults to `border-box`, while CSS defaults to `content-box`. **Confirmed in the lab:** GPUI 0.2.2 and Zed 1.27 emit no `box-sizing`, so Taffy's `border-box` default applies; a `content-box` element with 20px padding and a 5px border comes out at 100px instead of 150px.|High (lab, finding H-01)|
|Flex defaults|GPUI docs indicate `flex_grow` 0.0 and `flex_shrink` 1.0, same as CSS. A lab audit of 15 properties found 8 identical and 2 geometric divergences (`box-sizing`, and `position` offering only `Relative`/`Absolute`); automatic minimum size matched (`c07`, `c18`).|Medium-high (lab); the other 5 audited properties are not detailed in the summary|
|Do GPUI's style helpers follow Tailwind?|The `Styled` trait presents itself as a utility-CSS-like API; its doc comments link to Tailwind's docs and its helpers use Tailwind names (`flex_col`, `gap_4`, `truncate`, `line_clamp`). Seen on docs.rs pages of GPUI builds and forks (gpui-ce, gpui-standalone, open-gpui), not yet on the upstream Zed crate.|Medium-high for the names; values, scales and base reset unverified|
|Text|`Style` has no line-height field; text goes through `TextStyleRefinement`, and GPUI has its own measuring and line-breaking system. On Windows, Zed uses DirectWrite for text and DirectX 11 for drawing, so text may vary per OS. **Lab (Linux/Wayland only):** in a real window GPUI uses `CosmicTextSystem`; line breaks matched, widths scaled by a constant ~1.065× and the default line height differed (compensated with an explicit `line-height`). Not tested on Windows or macOS.|Medium for Linux; unverified elsewhere; **risk still high**|
|Measuring per-element geometry|Each element goes through `request_layout`, `prepaint` (which receives its bounds) and `paint`. The `canvas` element exposes those bounds, and the community crate `woocraft` uses it for an `on_prepaint` hook. **Confirmed in the lab:** `debug_bounds` on `TestAppContext` returns the Taffy-computed bounds synchronously, with no draw calls.|High (lab)|
|Platforms|Zed, built on GPUI, runs on Windows, macOS and Linux; the stable Windows release shipped in October 2025.|High|
|Stability and license|GPUI docs show version 0.2.2, Apache-2.0, pre-1.0 with frequent breaking changes. Community forks exist (e.g. `gpuice`, `xgpui`). **Lab:** version 0.2.2 and Zed tag `v1.27.0` gave identical results on all 21 cases (zero layout drift).|High|

The practical consequence: **the first task is not writing the translator, it is Phase 0**: read the chosen GPUI version's code, confirm defaults, and build the geometry measurement. The first lab run completed most of this.

## Lab results so far

First run of the compatibility lab (report dated **2026-11-22**; the report names it _Webstyle Compatibility Lab_). **Gate A: approved.** The run used **plain CSS with explicit values, no Tailwind and no configuration**, and compared GPUI against Chromium at two levels: Taffy in isolation (L0) and GPUI (L1).

### Setup

|Component|Pinned version|
|---|---|
|GPUI (pin A)|`=0.2.2` from crates.io (`test-support` feature), with a local Linux GNU `xattr` patch|
|GPUI (pin B, evaluated)|Zed tag `v1.27.0` / `gpui-unofficial` 1.29.3|
|Taffy|0.15.1 (isolated harness)|
|Rust|`rustc 1.100.0` stable (`rust-toolchain.toml`)|
|Reference browser|Chromium 155.0.8059.84, Playwright 1.57.0|
|OS / display|Arch Linux (Linux 6.18.2-zen1), Wayland (Hyprland) + X11|

### Results

21 cases: **19 perfect parity** (`MATCH` / `MATCH_ROUND`), **1** `DIFF_DEFAULT` (`c08-box-sizing`), **1** `MISSING` (`c15-align-self-order`). The report's 95.2% "compliance" counts the compensable `box-sizing` difference as compliant. Note that one of the 21 cases (`smoke`) only validates the harness; over the 20 behavior cases, 18 match exactly, 1 is compensable and 1 is unsupported.

|Group|Cases|Result|
|---|---|---|
|Flexbox (grow, shrink, basis, wrap, nesting, minimum size, gap)|`c01`–`c07`, `c19`|Match|
|Box model and sizes|`c08`, `c10`, `c16`, `c17`, `c18`|Match, except `c08` (`box-sizing`)|
|Position, block flow, margins|`c09`, `c11`, `c12`|Match|
|Basic Grid and placement/span|`c13`, `c14`|Match|
|Fractional widths|`c20`|`MATCH_ROUND` (max 0.0313 device px at DPR 1.0–2.0)|
|`align-self` + `order`|`c15`|Differs on both Taffy and GPUI|

### Findings

|ID|Finding|Cause|Resolution|Contract|
|---|---|---|---|---|
|**H-01**|`box-sizing: content-box` is not reproduced|GPUI 0.2.2 and Zed 1.27 have no `box_sizing` field in `Style`; `to_taffy()` does not emit it, so Taffy's `border-box` default applies|Decision **D6**: universal `border-box`. When a rule specifies `content-box`, the adapter adds padding and borders to `width`/`height`|S2 (adapted)|
|**H-02**|`order` is missing|The property exists in neither `gpui::Style` nor `taffy::Style` 0.15|Reorder the children in Weft's IR before emitting them to GPUI|S2 (adapted)|

### Answers to the lab's questions

|Question|Answer|
|---|---|
|Can GPUI bounds be extracted automatically and reliably?|**Yes.** `debug_bounds` on `TestAppContext`, synchronously, with no draw calls|
|Does basic Flexbox match the web?|**Yes.** Pixel-exact in grow, shrink, basis, wrap, gap and nesting|
|Which defaults differ, and can the adapter correct them?|15 properties audited: 8 identical, 2 geometric divergences (`box-sizing`, `position` limited to `Relative`/`Absolute`), all correctable in the adapter|
|Does rounding explain all ±1 px differences?|**Yes** (fractional widths at DPR 1.0, 1.25, 1.5, 2.0)|
|Does the box model match?|**Yes**, under `border-box` or with padding/border compensation|
|Do absolute/relative positioning, block flow and margins match?|**Yes**|
|Does basic Grid match?|**Yes** (`repeat(3, 1fr)`, explicit placement, span)|
|Does text diverge, and can it be compensated?|**Constant, compensable differences** on Linux: line breaks match; width scales by ~1.065×; default line height is compensated with an explicit `line-height`. Headless mode uses a fixed mock (`NoopTextSystem`), so text is measured in a real window|
|How much does the result change between GPUI versions?|**Zero layout drift** between 0.2.2 and Zed `v1.27.0`; pin A is kept for crates.io publishability|

### Limits of these results

- **One OS.** Everything ran on Arch Linux with Wayland. Text on Windows (DirectWrite) and macOS is untested, and the ~1.065× factor was measured for one font and platform.
- **Plain CSS, explicit values.** Tailwind-named helpers (`gap_4`, `p_4`, ...) and their scales were not tested, so the question in [Reference for defaults](#reference-for-defaults-tailwind-or-plain-css) stays open.
- **`c15` mixes two features.** `align-self` and `order` are tested together, so it is not known whether `align-self` passes on its own.
- **Geometry only.** The report covers layout geometry; appearance (pixel diff) and resize behavior are not part of it.
- **Not covered:** the `blitz-dom` evaluation, and a detail of the 5 audited properties that are neither identical nor geometric divergences.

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

### Where we are

The first lab run (see [Lab results so far](#lab-results-so-far)) covers part of the plan:

- **Phase 0, mostly done:** GPUI pinned (`=0.2.2`), `box-sizing` confirmed, geometry measurement working, first findings recorded. **Pending:** the `blitz-dom` evaluation and the Tailwind-scale check.
- **Phases 1, 2, 5 and 6, first pass:** Flexbox, box model, position/block and basic Grid cases match; `order` is the open gap (H-02).
- **Phase 4, started:** text measured on Linux only.
- **Not started:** colors, backgrounds and borders, transforms, shadows, selectors and states, the HTML research, and the translator pipeline.

### Stage A: Foundations

**Phase 0: Prior verification** (priority: very high)

1. Pin the GPUI version, the font and the shared scale.
2. Read `style.rs` and `taffy.rs` of that version; confirm defaults (`box-sizing`, automatic minimum size, `align-items`). Also read the `Styled` helpers and check whether their scales and values follow Tailwind (for example `gap_4`, `flex_1`) or plain CSS.
3. Decide the reference baseline: Tailwind (pinned version, Preflight included) if GPUI follows its values; plain CSS with a shared reset if not.
4. Write the case format with 3–4 Flexbox cases.
5. Implement the web side (HTML rendered in Chromium with that baseline, plus `getBoundingClientRect` extraction) and the GPUI side with geometry measurement.
6. Compare, record results, create the first S1, S2 and S3 entries.
7. Test whether `blitz-dom` works as the translator's input.

**Exit criteria:** a working geometry lab for a handful of cases, confirmed (or corrected) GPUI defaults, the reference baseline decided, and a decision on reusing Blitz.

### Stage B: CSS research

The phases below follow the priority order from the research plan. **Tailwind's catalog (see [Scoping CSS with Tailwind as a reference](#scoping-css-with-tailwind-as-a-reference)) decides what is worth investigating inside each phase.**

|Phase|System|What to investigate (Tailwind areas)|Priority|
|---|---|---|---|
|1|**Flexbox**|Display, flex direction, grow/shrink, basis, alignment, justification, gap|Very high|
|2|**Dimensions and box model**|Width/height, min/max, padding, margin, aspect ratio, box sizing, percentages and relative dimensions|Very high|
|3|**Colors, backgrounds and borders**|Background/text/border colors, border width and radius, backgrounds, opacity|Very high|
|4|**Typography and text**|Font size, weight and family, line-height, alignment, wrapping, text overflow, letter spacing|Very high|
|5|**Positioning and overflow**|Relative/absolute, inset, overflow hidden/auto, scroll, clipping|High|
|6|**CSS Grid**|Basic grid, grid placement|High|
|7|**Transforms and animations**|Translate, scale, rotate, transitions, animations|Medium|
|8|**Shadows and effects**|Box shadow, visual effects|Medium|
|9|**States, selectors and responsive**|Hover, focus, active, disabled, pseudo-classes, responsive variants, adapting to window size|Medium|

Notes:

- Priorities may change with the research results and the needs of real components. The Tailwind-based methodology proposes basic Grid together with the layout fundamentals; the order here keeps the research plan's and is still open.
- Phase 1 must prove space distribution under shortage, not just alignment.
- Phase 2 is where `box-sizing` and other default differences get compensated (S2) or rejected (S3).
- Phase 4 gets its own phase because text is the highest-risk area: compare **metrics**, not only pixels, and ensure the same font and metrics on both sides and on all three OSes.
- Alongside the isolated cases of each phase, **component-level tests** (the reference components and combinations from the methodology) start as soon as the phases they depend on are done.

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
- Validate against the **reference components** and **real-world interface samples** (not only synthetic cases) to check the subset covers real UIs.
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
3. **Fundamental differences in layout or text** → compute layout outside GPUI (for example, Taffy configured separately) and emit already-resolved positions, or implement custom capabilities inside Weft (never by extending GPUI itself).

**Provisional reading of the first results:** for layout, they point to path 2 (almost everything matches and the differences found are compensable). Text is not decided yet.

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
|Tailwind's catalog gets treated as the spec and inflates the scope|Tailwind only nominates what to investigate; support requires the inclusion criteria and lab evidence|
|Utilities tested in isolation hide interaction bugs|Component-level lab with explicit combination tests|
|Tailwind's defaults (Preflight, scales, version) differ from the browser's plain CSS, so the oracle and the input disagree and the lab reports false negatives|Oracle = Chromium rendering the same input with the chosen baseline (pinned Tailwind or an explicit shared reset); record the version in the results log|

## Open questions

- Which GPUI base? Current pin: crates.io `0.2.2` (publishable; zero layout drift against Zed `v1.27.0` in the lab). Revisit when new versions appear.
- How does GPUI build the Taffy style? Answered for `box-sizing` (never emitted, so Taffy's `border-box` applies); the rest of the 15-property audit is not detailed in the summary.
- How to obtain each element's computed bounds? Answered for tests: `debug_bounds` on `TestAppContext`, with no draw calls.
- How to guarantee the same font and text metrics on both sides and on the three OSes?
- Reuse `blitz-dom` or Stylo for parsing and cascade, or write our own?
- Is the output generated Rust code or an interpreted IR?
- What happens with styles that change at runtime?
- What is the input syntax: plain HTML + CSS, Tailwind utility classes, or an own API based on Tailwind's utilities?
- Which baseline is the oracle: Tailwind (pinned version + Preflight) or plain CSS with a shared reset? It depends on whether GPUI's values follow Tailwind.
- Which reference components and combinations make up the first component-level lab?
- Does the text compensation (constant ~1.065× width, explicit `line-height`) hold on Windows (DirectWrite) and macOS?
- Does `align-self` pass on its own? Case `c15` mixes it with `order`, so only the combination is known to fail.

## Contributing

The project is at the research stage; the most useful help right now is **knowledge**:

- **GPUI or Taffy internals:** confirm or correct the hypotheses in the feasibility section.
- **Stylo, Blitz or layout engines:** weigh in on reusing them.
- **Real interfaces:** review whether the initial HTML/CSS subset covers UIs you already know.
- **Base version:** help decide which GPUI version to build on.

## License

MIT - License
