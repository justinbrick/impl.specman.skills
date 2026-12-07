---
name: checking-compliance
description: Use after specification, implementation, or dependency changes, or when checking SpecMan conformance; run specman compliance and status and interpret missing, orphaned, and passing constraint coverage.
---

# Checking/Ensuring Compliance

Use this skill after specification changes, implementation changes, dependency
updates, and whenever the user asks whether a workspace conforms to SpecMan.

[ENSURES: concept-compliance-reporting.interface:CHECK]
[ENSURES: concept-compliance-reporting.semantics:CHECK]
[ENSURES: concept-workspace-status.requirements:CHECK]

## Commands

Run commands from the implementation workspace root. Use the SpecMan CLI binary
(or the repository's equivalent invocation) rather than manually parsing Markdown.

```bash
# Map governing constraint groups to ENSURES validation anchors
specman compliance

# Emit machine-readable compliance output
specman compliance --json

# Run structure, reference, cycle, and compliance checks together
specman status

# Use local/offline reference validation when network access is unavailable
specman status --local

# Emit the aggregate status report as JSON
specman status --json
```

Use `specman --help` and the relevant subcommand's `--help` when a packaged CLI
uses different global-flag placement. Do not replace `status` with an ad hoc test:
its compliance category is required to check all mandatory governing groups.

## What to verify

- Compliance resolves specifications only from `impl.implements`; transitive
  specification dependencies must not be counted as implementation obligations.
- Every governing constraint group has at least one matching validation anchor.
- Every anchor has a real file path and line number in the report. Documentation
  examples must use prose such as `ENSURES: group.category:TEST` rather than a
  bracketed placeholder, because the scanner analyzes all text files.
- Orphaned anchors are investigated and removed or corrected. They should be
  reported as warnings, not ignored.
- The scanner starts at the git workspace root, recursively scans text files,
  respects `.gitignore`, and skips binary files.
- `status` passes structure, references, cycles, and compliance. A missing
  compliance anchor is a failure; an orphan warning alone is not a pass for a
  change that introduced it.

## Failure handling

Treat a failed compliance check as unresolved work. Inspect the exact constraint
identifier and report location, then add the missing test/anchor or correct the
anchor to the specification's exact group. If a proposed behavior conflicts with
the specification, return to [Changing Implementations](../changing-implementations/SKILL.md)
and halt for user direction; do not suppress the report or weaken the requirement.
