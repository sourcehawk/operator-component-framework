---
name: review
description:
  Use when asked to review or audit an operator built on the operator-component-framework
  (github.com/sourcehawk/operator-component-framework) against the framework's guidelines.
argument-hint: "[path or scope, defaults to the whole repo]"
---

# Review an operator against the guidelines

Review this operator codebase against the operator-component-framework guidelines. Scope the user gave: $ARGUMENTS

If no scope follows the colon, or a literal placeholder does, take the scope from the user's message. If the message
names none, review the whole repository.

The plugin ships a reviewer agent, whose instructions are in `../../agents/reviewer.md` relative to the folder that
holds this `SKILL.md`. Resolve that path, and the path of the guidelines it audits against
(`../structuring-operators/references/guidelines.md`), to absolute paths. Then use the first option that your host
supports:

1. Dispatch the plugin's `reviewer` agent. Give it the scope and the absolute path of the guidelines.
2. If your host does not register the plugin's agents, dispatch a general-purpose subagent. Give it the scope and both
   absolute paths, and tell it to follow the reviewer instructions and to edit no files.
3. If your host has no subagents, read the reviewer instructions and do the audit yourself. Edit no files during the
   audit.

Relay the findings to the user unchanged, then offer to fix the violations, highest severity first.
