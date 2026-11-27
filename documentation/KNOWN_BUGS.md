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
- **Suspected subsystem / cause:** Browser-side wordchoice layout/menu positioning; underlying implementation not inspected. The collapsed control's width apparently does not account for the expanded menu's required width when wrapping inline content.
- **Workaround:** Reported incidental recovery after selecting a sufficiently long incorrect answer that wraps the control onto the next line. Resizing the browser may also change placement, but has not been verified.
- **Acceptance criteria / scope:** Measure or otherwise account for the longest rendered option (including any menu padding) when deciding whether to wrap the compact control; do not globally widen the collapsed control. Verify that an initial open and a subsequent open remain readable at normal inline positions and near the right edge, including after viewport resizing. An option that cannot fit even on an otherwise empty line is considered an authoring limitation for this report; no server-side fix for inherently oversized content is requested.
- **Related tracking / commits:** No matching wordchoice/viewport-overflow item found in the existing shared future-work backlog.

_Next unused ID: `XR-BUG-0002`._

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
