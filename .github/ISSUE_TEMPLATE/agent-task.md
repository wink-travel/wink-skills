---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The Wink public API docs (https://docs.wink.travel) and the MCP server the skills reference. Read AGENTS.md first.

<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**

- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Portable agent skills under `skills/`, TypeScript tooling, Prettier.

**Verify with:**

- `npm ci` and the scripts in package.json (lint/format/validate)

**Constraints for this repository:**

- Each skill is one directory under `skills/`: keep a change inside one skill unless the issue says otherwise.
- A skill must not state product behaviour that the public docs or API schemas do not support.
- Follow AGENTS.md.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
