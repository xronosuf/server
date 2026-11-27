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

_None recorded yet. The next ID is `XR-BUG-0001`._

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
