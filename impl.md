# Implementation — SpecMan Skills

Implementation of `specman.skills`, a set of procedural skills for agents working
with SpecMan specifications and implementations. The skills are Markdown documents
and are governed by the directly implemented SpecMan Core specification and the
SpecMan CLI specification declared in `specman.json`.

## Skill catalog

- [Changing Specifications](.agents/skills/changing-specifications/SKILL.md) — safely
  changes functional requirements while preserving SpecMan Markdown, heading,
  constraint-group, link, and metadata rules.
- [Changing Implementations](.agents/skills/changing-implementations/SKILL.md) — gates
  implementation changes against directly governed specifications, halts on
  conflicts, and requires behavior tests with exact validation anchors.
- [Checking/Ensuring Compliance](.agents/skills/checking-compliance/SKILL.md) — runs
  `specman compliance` and `specman status` with the appropriate JSON/offline
  options and interprets coverage, orphan, and failure results.

## Operating model

Every change begins by resolving the workspace and reading the governing
specification. Specification edits must preserve the declarative boundary and
use unique `!group.category:` constraint identifiers. Implementation edits must
be checked against the exact governing groups before work begins. A conflicting
implementation request is halted and returned to the user for an explicit
specification decision.

Every behavior change made to satisfy an existing constraint requires a meaningful
unit or integration test. The test carries an `ENSURES` validation anchor with the
exact constraint-group identifier and an optional `TEST`, `CHECK`, or `MANUAL` type.
The identifier must exactly match a group in a directly implemented specification.
Compliance is checked with the CLI rather than inferred from the presence of tests.

## Governing references

- [SpecMan Core](spec/core/spec.md)
- [SpecMan CLI](https://github.com/justinbrick/directory.justin.spec.specman.cli/blob/v3.0.0/spec.md)
