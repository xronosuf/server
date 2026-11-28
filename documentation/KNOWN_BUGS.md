# Xronos Known Bugs and Observed Issues

This is the durable intake log for bugs, regressions, unexpected behavior, and possible defects noticed while using or reviewing Xronos—initially while manually editing the `mac1140` textbook.

**Purpose:** preserve observations for later triage. An entry here is **not** authorization to investigate deeply, modify code, or deploy a fix. Do not fix logged issues unless explicitly requested.

## Relationship to other tracking documents

- [Shared Xronos Future Work](page-runtime/TODO.md) is the broader engineering/feature/deferred-work backlog. It includes some historically known defects, but is not the intake log for new observations.
- Keep existing backlog entries where they are. Cross-reference related entries rather than silently duplicating, replacing, or treating a reported symptom as proof of a particular underlying cause.
- This file can hold symptoms whose owner is not yet known (Xronos server, browser runtime, XimeraLaTeX publication, SageCell, course source, configuration, etc.). Identify or link to the owning repository once established.

## Logging conventions

1. Give every report the next unused stable identifier, `XR-BUG-0001`, `XR-BUG-0002`, etc. Do not reuse identifiers, even after closure.
2. Record the user's description faithfully. Separate **observed facts** from hypotheses, inferences, and suspected causes.
3. Preserve partial reports. Use `Not yet known` where steps, environment, cause, or frequency were not provided; do not invent details.
4. Distinguish `Reported`, `Reproduced`, `Needs investigation`, `Resolved`, and `Closed / not a bug`. A user-reported symptom starts as `Reported` unless reproducibility has actually been verified.
5. Note location (course page, URL, repository path, macro, browser/device, dev vs. production) and minimal reproduction instructions whenever known. Screenshots, error strings, relevant commits, and related issues are useful evidence.
6. Avoid student-identifying information, session credentials, authentication tokens, private state, or raw sensitive logs. Summarize or redact before recording.
7. When the user gives follow-up observations, update the existing report rather than creating a duplicate; keep the original report date and note meaningful new evidence.
8. Do not silently mark a bug fixed based only on a code change. Record the fix reference and relevant verification separately.

## Open reports

### XR-BUG-0001 — Inline wordchoice dropdown options extend beyond the right viewport edge

- **First reported:** 2026-11-27
- **Status:** Reported
- **Severity / impact:** Usability issue; some answer options can become unreadable or difficult to select.
- **Observed in:** Online MAC1140 textbook, inline `wordchoice` multiple-choice dropdown. Exact activity, browser, viewport width, and deployment not yet known.
- **Expected behavior:** Preserve the compact fixed-width collapsed dropdown when it fits and its longest option can be displayed within the available horizontal space. If opening the dropdown at its inline position would extend past the right viewport edge, move the entire dropdown to the next line when that would allow the options to fit. This should work before the first selection, and account for changes in available width (e.g. browser resizing).
- **Actual behavior:** The compact collapsed box can fit at the far right of a text line even though the longer options cannot fit there. Opening it causes options to extend beyond the right edge of the browser window and become unreadable. Selecting an option replaces the compact box with the selected answer; this can cause the control to wrap onto the next line. If the answer is incorrect and the control remains selectable, reopening the menu from that new position works normally.
- **Steps to reproduce (reported scenario):**
  1. Find or author an inline `wordchoice` with at least one option substantially wider than the collapsed control.
  2. Adjust the browser width or surrounding text so the collapsed control appears near the right edge of the line/viewport, with enough room for the collapsed box but not the widest option.
  3. Open the dropdown before selecting any answer; observe the options overflowing the right edge.
  4. Select an option long enough to cause the control to wrap onto the next line. If the selected answer is incorrect and the control remains interactive, reopen it and observe that the options are now readable when sufficient space is available.
- **Frequency / conditions:** Reported when the dropdown is near the right edge and its options are longer than the remaining horizontal space. Frequency and browser-specific behavior not yet verified.
- **Evidence:** User observation during manual MAC1140 textbook review. No specific activity URL or screenshot supplied yet.
- **Suspected subsystem / cause:** Static source review identifies the likely mechanism: intrinsic toggle sizing and an absolutely positioned, independently sized Bootstrap menu. See the investigation and nonbinding proposal below. Live reproduction remains pending.
- **Workaround:** Reported incidental recovery after selecting a sufficiently long incorrect answer that wraps the control onto the next line. Resizing the browser may also change placement, but has not been verified.
- **Acceptance criteria / scope:** Measure or otherwise account for the longest rendered option (including any menu padding) when deciding whether to wrap the compact control; do not globally widen the collapsed control. Verify that an initial open and a subsequent open remain readable at normal inline positions and near the right edge, including after viewport resizing. An option that cannot fit even on an otherwise empty line is considered an authoring limitation for this report; no server-side fix for inherently oversized content is requested.
- **Related tracking / commits:** No matching wordchoice/viewport-overflow item found in the existing shared future-work backlog.

#### Source investigation — 2026-11-27

Static review of server revision [`bc8f17d`](https://github.com/xronosuf/server/tree/bc8f17d200be17961a90615b650b2bc47bb4dbf1). No live browser reproduction or implementation changes were performed. The reported behavior is consistent with the following code:

- [`public/javascripts/word-choice.js`, lines 7–28](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/javascripts/word-choice.js#L7-L28): `createWordChoice()` builds a relatively positioned Bootstrap dropdown wrapper, a `btn btn-primary dropdown-toggle` button initially containing an em dash, and a `dropdown-menu` containing a button per authored choice. Choice contents are moved into the menu, not reduced to plain text.
- [Lines 51–90](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/javascripts/word-choice.js#L51-L90): the original node is replaced; the persistence listener clones selected choice contents into the toggle or restores the em dash. This changes the toggle's intrinsic width after selection/restoration and explains the reported incidental line wrap. The initial width is not a hard-coded pixel width.
- [`public/stylesheets/base.scss`, lines 200–246](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/stylesheets/base.scss#L200-L246): the wrapper is `display:inline-block`; the toggle pseudo-element is a status icon. Compiled [`base.css`, lines 4013–4025](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/stylesheets/base.css#L4013-L4025) sets ordinary intrinsic button sizing (including horizontal padding of 1rem on each side). [Lines 4415–4508](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/stylesheets/base.css#L4415-L4508) give the parent relative positioning, the menu absolute positioning at left:0/top:100%, a 10rem minimum width, and display:none until opened. Menu items use nowrap and horizontal padding of 1.5rem per side. The expanded menu does not contribute to inline line-breaking width. Its minimum width can also cause overflow even if individual options are short.
- [`package.json`](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/package.json#L15-L20) pins Bootstrap 4.0.0-alpha.6; [`bootstrap-ui.js`, lines 71–106](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/javascripts/bootstrap-ui.js#L71-L106) just calls `.dropdown()` with no placement logic. Do not assume newer Bootstrap/Popper positioning APIs are available.
- [`activity.js`, lines 300–304 and 362–365](https://github.com/xronosuf/server/blob/bc8f17d200be17961a90615b650b2bc47bb4dbf1/public/javascripts/activity.js#L300-L365) constructs wordchoices during activity initialization and installs Bootstrap UI afterward. [`CURRENT_PIPELINE.md`](page-runtime/CURRENT_PIPELINE.md) documents the independent initial saved-state and MathJax lifecycles. Measuring synchronously in the constructor alone is therefore insufficient for late rendering, hidden ancestors, or responsive layout.

#### Proposed solution path (nonbinding; not an approved implementation)

Prefer a localized wordchoice layout enhancement, not changes to global Bootstrap dropdown behavior, persistence, publishing, or the runtime coordinator. The following is a starting point for future investigation; select a different implementation if testing reveals a better approach.

1. **Measure actual rendered menu geometry.** After insertion into the document, measure the menu's natural required outer width (including Bootstrap's minimum width, option padding, borders, rendered math/HTML, and any overflow of individual option contents). Since a closed menu is display:none, use a temporary, invisible, noninteractive measurement state with natural/max-content sizing in the same styling context, or a carefully isolated equivalent probe. Restore all temporary styles immediately. Do not open the menu, invoke Bootstrap's toggle, alter ARIA state, duplicate active IDs or MathJax objects, or execute authored code during measurement. Do not estimate from character counts or text alone. Defer if the ancestor is hidden or the geometry is zero/unreliable.
2. **Test the unforced inline placement.** Compare the actual menu anchor's left coordinate plus its required width with the usable right boundary in the same coordinate system (documentElement.clientWidth for the viewport, and any relevant clipping/content boundary if it is narrower). Account for scrollbars and real layout, not just window.innerWidth. If the menu fits, leave the control's normal intrinsic width and surrounding inline flow unchanged.
3. **Wrap only when it helps.** If the natural position fails but a fresh line in the same flow can accommodate the menu, insert a layout-only conditional break immediately before the existing inline wrapper, or use an equivalent local CSS/DOM technique. Prototype the break with representative published HTML, including paragraphs, nested markup, and tables; preserve inline content after the control and do not convert the entire widget to a full-width block or reserve the full menu width on every line. Avoid moving/recreating the live control or introducing persistent IDs. If the menu cannot fit even on a fresh line, leave it in its natural position rather than repeatedly forcing useless breaks; inherently oversized authored choices are out of scope. A right-aligned or viewport-clamped menu is an alternate design if wrapping proves fragile, but differs from the requested behavior and should be evaluated explicitly.
4. **Make remeasurement reversible and stable.** On invalidation, determine the natural (unforced) placement before deciding whether to retain a break; otherwise the forced break can make the measurement appear to fit and oscillate between lines. Handle multiple wordchoices in the same paragraph in document order, batch/coalesce layout work, and avoid observer feedback or unnecessary reflows. Recompute after initial attachment, saved-response changes (including reset), completed MathJax/font rendering, relevant container/viewport changes, and when hidden content becomes visible. Use existing lifecycle signals or a scoped/coalesced observer as appropriate; keep a final pre-open check (Bootstrap's show event, subject to verification against the installed version) as a safety net, not the only trigger. Preserve focus, keyboard and touch interaction, correctness/status icons, saved response, completion, and TinCan reporting. Do not introduce a new coordinator readiness dependency for this optional layout behavior.
5. **Implementation and validation boundary.** Likely edit `public/javascripts/word-choice.js` plus a narrowly scoped rule in `public/stylesheets/base.scss` if necessary. `views/layouts/main.pug` serves the tracked compiled `base.css`; if CSS changes, rebuild and verify that artifact under the repository's normal build workflow (`npm run build:css`); rebuild JS with `npm run build:js`. Verify in the development container/browser before any production rollout.

Suggested regression coverage: narrow and wide viewports, an option longer than the remaining line space but fitting on a fresh line, short options where the 10rem menu minimum dominates, several controls in one line, wrap removal after enlargement, a control already at line start, a menu wider than the available full line, rendered mathematical options and late font/MathJax layout, hidden/revealed content, restored incorrect and correct selections, reset/Another where applicable, and mouse/keyboard/touch opening. Check that menu geometry fits whenever feasible, that normal buttons do not expand, and that answer state/attempts remain unchanged. Unit-test the fit decision and idempotence where useful; real-browser layout tests are essential because existing `test/bootstrap-ui.js` uses stub elements rather than actual layout. Exact reported page/browser still unknown.

### XR-BUG-0002 — Online LaTeX tabular tables unnecessarily fill the available text width

- **First reported:** 2026-11-28
- **Status:** Reported
- **Type / severity:** Presentation and responsive-layout improvement, rather than a confirmed functional defect; unnecessarily stretched tables diverge from ordinary LaTeX PDF tabular sizing and may be harder to read.
- **Observed in:** Online MAC1140 textbook, LaTeX `tabular` environment. Exact activity, browser, and deployment not yet known.
- **Expected behavior:** Ordinary tabular tables should use their natural content/column-specification width when that fits, rather than automatically stretching to the full text area. Tables that need more room should be constrained to the locally available text width wherever feasible, adapting to changes in the activity pane/browser width. Avoid reproducing PDF's undesirable off-page overflow behavior.
- **Actual behavior:** Online tabular tables are reported to occupy the full width of the browser's activity text section regardless of how little space their contents require.
- **Steps to reproduce (reported scenario):** Publish a short ordinary LaTeX tabular, e.g. two narrow columns with short text or small numbers. Compare its natural width in the PDF with its online width inside a wide activity text area. Resize the activity pane/browser and inspect both compact and content-heavy tables.
- **Frequency / conditions:** Reported as the default online behavior; exact generated markup and any author-defined width overrides not yet checked against a specific published activity.
- **Evidence:** User observation during manual textbook review; static stylesheet evidence below.
- **Suspected subsystem / cause:** Server-side SCSS/compiled browser CSS. `table.tabular` explicitly extends Bootstrap's full-width `.table` class.
- **Workaround:** None requested or verified.
- **Related tracking / commits:** No matching tabular sizing entry found in the shared future-work backlog.

#### Source investigation — 2026-11-28

Static review of server revision [`67f3ccd`](https://github.com/xronosuf/server/tree/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4). No live browser reproduction or implementation change was performed.

- [`public/stylesheets/tabular.scss`, lines 1–3](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/tabular.scss#L1-L3) defines `table.tabular { @extend .table; }`. The remaining rules suppress the default top cell border, implement authored horizontal-line styling via `tr.hline`, and set data-cell padding to zero. Retain these unrelated presentation rules.
- [`base.scss`](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/base.scss#L134) imports tabular styling after Bootstrap. [Compiled `base.css`, lines 3560–3564](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/base.css#L3560-L3564) contains `.table, table.tabular { width: 100%; max-width: 100%; margin-bottom: 1rem; }`. This is direct evidence of the full-width default. Do not change Bootstrap's global `.table` rule; ordinary gradebook/instructor/UI tables may depend on it.
- [`grid.scss`, lines 164–177](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/grid.scss#L164-L177) defines the activity pane with its own width, max-width, and padding. [Lines 639–691](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/grid.scss#L639-L691) define a contained two-pane layout including horizontal clipping on the activity pane. The relevant constraint is the local containing text area's width, not `100vw`; simply letting a wide table overflow may hide content.
- [`activity.scss`, lines 1–4](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/public/stylesheets/activity.scss#L1-L4) uses `text-align: center` for TeX4ht's `.center` class. A naturally sized block-level table is not necessarily centered by a parent's text-align alone. Check actual generated markup and preserve intentional author alignment; do not assume every table should be centered.

#### Proposed solution path (nonbinding; not an approved implementation)

Start with the smallest scoped CSS correction in `public/stylesheets/tabular.scss`:

```scss
table.tabular {
    @extend .table;
    width: auto;
    max-width: 100%;
}
```

The explicit width override should win over the inherited Bootstrap width. The automatic HTML table layout algorithm normally uses intrinsic content/column sizing and shrinks to available space when possible. Keep `table-layout: auto` (the default unless author styling overrides it); do not force equal columns, resize all tables, or replace table display with block/flex/grid. Keep existing border, horizontal-rule, cell padding, and semantic table behavior. Preserve intentional author-specified dimensions and placement; inspect actual TeX4ht markup and any course-specific styles before finalizing cascade behavior. The CSS-only change should be prototyped first.

**Important limitation:** CSS table layout cannot always shrink below its minimum intrinsic width. `max-width: 100%` alone is not a reliable hard cap when cells contain unbreakable mathematics, images, explicit widths, or numerous columns. Wrappable prose should be allowed to wrap normally, honoring authored column specs. Avoid globally applying aggressive word-breaking, scaling mathematics, hiding overflow, or changing cell content semantics to enforce the cap.

If real-browser tests show oversized tables still escape the containing area, evaluate a narrowly scoped responsive wrapper around published `table.tabular` elements (not a global table rule). A wrapper with `max-width: 100%; overflow-x: auto;` can keep the displayed area within the text width while allowing the minimum-width table to be scrolled locally. Prefer a markup solution if the publishing layer already has a suitable wrapper, otherwise consider an idempotent localized browser enhancement that moves the existing table without cloning it. Only use the overflow behavior as necessary; do not create a visible scrollbar for a fitting table. Preserve keyboard access and accessible table semantics, author-requested centering, nested tables, inline tabular positioning where supported, and interactive controls. Check that overflow containers do not clip wordchoice dropdowns or other overlays (related XR-BUG-0001), and avoid introducing runtime coordinator dependencies. The exact wrapper placement and alignment rules depend on generated markup and should be decided after testing.

Suggested regression coverage: compact numeric/text tables at desktop widths; many-column and long-prose tables at phone widths and with a TOC/sidebar; unbreakable mathematics or graphics that exceed the available width (no page-wide horizontal overflow or inaccessible clipped cells); explicit p-column widths, column alignment, multicolumn cells, horizontal/vertical rules, nested and centered tables; author CSS overrides; interactive content in cells; and unrelated Bootstrap UI tables unchanged. Include isolated activity and contained xourse layouts, resizing, and post-MathJax rendering. Use real-browser computed widths/scroll measurements with representative published fixtures, not just a stylesheet string test.

Implementation boundary: likely only `public/stylesheets/tabular.scss` and regenerated tracked `public/stylesheets/base.css` for the initial fix. [`gulpfile.js`, lines 141–146](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/gulpfile.js#L141-L146) compiles SCSS; [`views/layouts/main.pug`, line 27](https://github.com/xronosuf/server/blob/67f3ccd45ebdd07eb4e41ace4996d9cafb1581f4/views/layouts/main.pug#L27) serves base.css. Rebuild with `npm run build:css` in the appropriate development environment, review the compiled diff, and validate the simple fix before adding any wrapper or publication changes. No PDF/LaTeX change is proposed.

_Next unused ID: `XR-BUG-0003`._

## Report template

Copy this structure under **Open reports** when an issue is reported. Omit optional lines when they add no value.

```markdown
### XR-BUG-0001 — Brief symptom-based title

- **First reported:** YYYY-MM-DD
- **Status:** Reported
- **Severity / impact:** Not yet assessed
- **Observed in:** Course/page/URL, environment, browser, version if known
- **Expected behavior:** ...
- **Actual behavior:** ...
- **Steps to reproduce:** Not yet known
- **Frequency / conditions:** Not yet known
- **Evidence:** Exact messages, screenshots, source locations, links, etc.
- **Suspected subsystem / cause:** Not yet established (clearly label hypotheses)
- **Workaround:** Not yet known
- **Related tracking / commits:** None known
- **Follow-up notes:** ...
```

## Resolved / closed reports

_None yet. Move entries here without changing their IDs once disposition and verification are documented._
