---
name: changing-specifications
description: Use when changing functional requirements in a SpecMan specification; preserve Markdown, heading, slug, constraint-group, link, and metadata rules, then run compliance checks.
---

# Changing Specifications

Use this skill when changing the functional requirements of a SpecMan specification.

[ENSURES: concept-specifications.formatting:CHECK]
[ENSURES: concept-constraints.groups.formatting:CHECK]
[ENSURES: concept-constraints.identifiers.formatting:CHECK]

## Procedure

1. Read the complete specification document identified by `spec.index` in the root
   `specman.json`. Do not infer requirements from a summary, implementation, or
   transitive dependency.
2. Identify the concept or entity being changed and all directly related constraint
   groups. Preserve the specification's declarative, implementation-independent
   boundary.
3. Update the Markdown specification and, when applicable, its `specman.json`
   metadata. Never put project metadata in Markdown front matter.
4. Review every affected implementation and test before finalizing the change. A
   specification MUST NOT mutate or contradict a dependency.
5. Run the compliance and workspace checks described in
   [Checking/Ensuring Compliance](../checking-compliance/SKILL.md).

## Required specification syntax

- The specification MUST be Markdown.
- Every heading MUST be an ATX heading and headings MUST be unique within the
  document. Use `Concept: <name>` for concepts and `Entity: <name>` for key
  entities.
- Keep requirements declarative and implementation-independent. Use RFC 2119
  normative terms (`MUST`, `MUST NOT`, `SHOULD`, `MAY`, and so on) consistently.
- Put constraints below the concept or entity they govern, or in a standalone
  `Constraints` section. In either case, the first identifier group must identify
  the governed concept/entity slug.
- A constraint identifier line MUST have exactly this shape:

  ```markdown
  !<group>.<category>[.<subcategory>...]:
  ```

  The line must contain nothing else. It must start with `!`, end with `:`, have
  at least two groups, and use only slug-compatible plain-text groups. The second
  group is a short category such as `formatting`, `ordering`, or `referencing`.
- Constraint group sets MUST be unique within the document. A constraint section
  ends at the next constraint identifier or any ATX heading.
- Express constraint statements as unordered-list items. Put additional clauses
  immediately below their parent item as nested list items. Paragraphs, tables,
  and code blocks directly below an identifier are part of that constraint
  section.
- Use inline links for referenced concepts/entities. Ensure links resolve and
  use the SpecMan heading-slug rules; do not invent fragment identifiers.
- When changing a heading, recalculate every affected link and constraint first
  group. Heading slugs are Unicode NFKD, case-folded, filtered, hyphenated, and
  duplicate-disambiguated by SpecMan tooling.

## Change checklist

Before handing off a specification change, verify that the document still has a
valid `specman.json`, exactly one top-level `spec` or `impl` object as appropriate,
unique headings, unique constraint identifiers, complete normative statements,
and no dependency contradiction. Run the compliance checks even when the change
only appears editorial: formatting and identifier changes can invalidate anchors.
