---
name: docs
description:
  Use when asked to look up operator-component-framework (github.com/sourcehawk/operator-component-framework)
  documentation for a topic, or to answer a question about the framework with a cited source.
argument-hint: "<topic>"
---

# Look up framework documentation

Look up operator-component-framework documentation for the topic the user gave: $ARGUMENTS

If no topic follows the colon, or a literal placeholder does, take the topic from the user's message.

Resolution order:

1. Search the bundled references first. They live in the sibling skill folders, at `../*/references/` relative to the
   folder that holds this `SKILL.md`:
   - `../building-components/references/component.md`: component builder, lifecycle, status model, guards, declared data
   - `../building-components/references/observability.md`: dashboards, alert rules, metrics, rendering
   - `../using-primitives/references/primitives.md`: primitive concepts, mutation system, editors, selectors
   - `../using-primitives/references/primitives/<kind>.md`: per-kind primitive builders and mutators
   - `../custom-resource-wrappers/references/custom-resource.md`: wrapping CRD-backed types with pkg/generic
   - `../structuring-operators/references/guidelines.md`: operator structuring best practices
   - `../structuring-operators/references/compatibility.md`: supported version policy
   - `../testing-operators/references/testing.md`: mutation tests, golden snapshots, goldengen
2. If the topic is not covered there, fetch the published documentation at
   https://sourcehawk.github.io/operator-component-framework/
3. For exact signatures, verify against the version the consumer actually uses: read `go.mod` for the
   `github.com/sourcehawk/operator-component-framework` version, then run
   `go doc github.com/sourcehawk/operator-component-framework/pkg/<package> <Symbol>`.

Answer the question directly, citing which reference file or URL each claim came from. If the bundled references and
`go doc` disagree, trust `go doc` and say the plugin docs may lag the consumer's framework version.
