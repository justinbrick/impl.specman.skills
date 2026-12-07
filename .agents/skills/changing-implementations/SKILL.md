---
name: changing-implementations
description: Use before changing implementation code or tests; compare planned behavior with directly governed specifications, halt on conflicts, and require tests with exact ENSURES validation anchors.
---

# Changing Implementations

Use this skill whenever implementation code, tests, or implementation behavior is
added or changed.

[ENSURES: concept-implementations.specification-coverage.requirements:CHECK]
[ENSURES: concept-validation-anchors.definition:CHECK]
[ENSURES: concept-compliance-reporting.coverage:CHECK]

## Specification gate

1. Resolve the implementation workspace and read its root `specman.json`.
2. Read every specification in `impl.implements`, including the directly governed
   constraint groups. Transitive specifications provide context, but do not add
   compliance obligations unless directly listed in `implements`.
3. Locate the exact constraint groups affected by the planned change. Compare the
   proposed behavior against every applicable `MUST` and `MUST NOT` requirement,
   including dependency and CLI requirements.
4. If the change conflicts with a specification, STOP. Do not edit code or tests.
   Tell the user which specification, concept/entity, and constraint group blocks
   the change, explain the conflict, and ask whether they want to change the
   specification first. Never silently reinterpret a requirement.

## Implementation and test procedure

For each behavior added or updated to comply with an existing requirement:

1. Implement the smallest change that satisfies the governing constraint.
2. Add or update a unit or integration test that exercises that behavior.
3. Put a validation anchor in the test file, preferably at the top when the file
   is dedicated to the constraint. The anchor must reference the exact constraint
   group and may use `TEST` (the default), `CHECK`, or `MANUAL`:

   Write the marker in the form `ENSURES: full.constraint.group:TEST` inside
   square brackets in the test source. The `ENSURES` keyword is case-insensitive.
   The identifier must be the full, dot-delimited constraint group from the
   governing specification; do not use a heading slug alone or a guessed
   identifier.
4. If one test covers multiple groups, add one anchor per group. If a behavior is
   verified in multiple test files, retain all anchors so the compliance report
   records every location.
5. Run the focused test(s), then run the compliance and workspace checks.

An anchor asserts that the satisfying logic is present at or near its location;
it is not a substitute for an assertion. Tests must contain real assertions for
the requirement and must remain meaningful if the anchor is removed.

## Safety checklist

- Keep implementation metadata in `specman.json`; do not add Markdown front
  matter. Preserve the `impl.implements` entries and their references.
- Do not add behavior that is only justified by a transitive specification.
- Do not leave an anchor orphaned. If a specification rename changes a group,
  update the corresponding test anchor in the same change.
- Confirm the scanner can see the test: it scans recursively from the git
  workspace root, respects `.gitignore`, and skips binary files.
- If compliance reports missing groups or orphaned anchors, fix the implementation,
  tests, or exact identifiers before declaring the change complete.
