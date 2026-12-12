---
name: documentation
description: Create, update, or audit software documentation from repository evidence, including reverse engineering existing behavior, API and configuration references, architecture explanations, runbooks, and technical diagrams. Use when asked to draw or repair technical diagrams, document a system or flow, explain an unfamiliar codebase in durable docs, or repair documentation drift. Not for implementation, migration execution, security audits, or unrelated prose.
---

# Documentation

Produce documentation a reader can use to understand, integrate with, operate, or change the specified system. Ground descriptions in evidence and distinguish current behavior from requirements and proposals.

For technical diagramming, the primary task is to recover and communicate the correct system model. Work from evidence to model, model to focused views, and views to inspected renders. Text explains rationale, assumptions, and exceptions. Markdown, HTML, and other document formats are delivery choices, not reasons to change the model or add decorative interaction.

## Choose the smallest useful task

Infer scope, audience, destination, and desired outcome from the request and repository. Ask only when an unresolved choice materially changes the result. State consequential assumptions briefly. A single endpoint or diagram does not require a full repository survey.

| Request | Work mode | Read when needed |
|---|---|---|
| Document an unfamiliar system or trace a feature | Discover relevant surfaces and reconstruct behavior | [Investigation](references/investigation.md) |
| Write a README, guide, reference, runbook, or design explanation | Select the document type and write from verified sources | [Authoring](references/authoring.md) |
| Draw or update architecture, interaction, data, or state diagrams | Establish semantics, select notation, render and inspect | [Diagrams](references/diagrams.md) |
| Refresh documentation after a change | Map the diff to affected claims and update their owners | [Maintenance](references/maintenance.md) |
| Audit documentation | Report supported gaps and corrections; do not apply edits unless requested | [Maintenance](references/maintenance.md) |

Combine modes only as the request needs. These references are included in this skill; no other skill or plugin is required. For the source comparison and design rationale, read [Research](references/research.md) only when evaluating or modifying this skill.

## Evidence rules

- Separate **observed** (executed or measured in a named environment), **source-supported** (established by implementation or configuration), **reported** (stated by a person or document), **inferred**, and **unknown** claims. A test file expresses expectations; a passing test demonstrates only its exercised cases.
- Record the inspected revision and relevant uncommitted changes. Runtime results describe their environment and date, not every deployment. Source at HEAD does not establish deployed behavior.
- Preserve conflicts: describe what the implementation does, what an accepted contract requires, and where they differ. Never invent intended behavior to explain a bug, silently weaken a contract, or present a proposed fix as existing behavior.
- Support consequential claims with paths and symbols, immutable source links where available, or a compact evidence table. Verify line numbers when used. Keep citations close enough to audit without turning prose into a call-stack transcript.
- Labels and comments are leads, not proof. A missing reference search alone does not prove code unreachable; consider reflection, registration, plugins, exports, feature flags, and external callers.
- Include authentication mechanisms and security-relevant contracts where needed, but never credential values, tokens, private payloads, or personal data in examples.

## Workflow

1. **Orient.** Read applicable repository instructions and comparable docs. Find the existing owner of the topic. Identify generated documentation and its source. Record the requested scope and document type in working notes.
2. **Investigate.** Trace the relevant entry points through decisions, data changes, and external effects. Include meaningful failures and conditional paths. For a broad campaign, inventory surfaces before prose and retain a compact coverage ledger; for a narrow task, keep evidence beside the relevant claims.
3. **Author.** Write the answer the audience needs first. Add exact contracts, operational steps, and diagrams only where useful. Keep proposed architecture, observed behavior, and accepted requirements visibly separate. Extend existing docs rather than creating competing versions.
4. **Validate.** Check claims against their evidence, links and anchors against actual destinations, and examples against relevant tooling where safe. Render diagrams in the target renderer and inspect the output when delivering rendered diagrams. Record separate semantic, syntax, render, and visual statuses; none implies the others.
5. **Deliver.** Report the changed documents, checks actually performed, remaining gaps, and any required next action. Never claim complete system coverage from a file count or mark unexecuted examples as tested.

## Scope and execution boundaries

A documentation request authorizes the requested documentation edits and necessary local verification. It does not authorize application fixes, redesign implementation, repository bootstrap, global configuration, commits, pushes, publishing, or external messages. Follow explicit task authorization for those actions.

Use the repository's existing locations, naming, toolchain, and diagram formats. Do not add AGENTS.md, CLAUDE.md, CI, or dependencies merely because documentation is missing. Keep temporary inventories and execution notes in task scratch space unless the user requests a durable ledger. Preserve unrelated working-tree changes.

If Docker, Postgres, or another required local service is unavailable, stop and ask the user to start or fix it. Do not substitute mock services, SQLite, or fallback validation without explicit approval. If required rendering or validation tooling is missing, report the exact prerequisite and leave that check pending; do not silently replace the requested renderer. A source-only diagram request does not require a render unless the repository requires it.

Do not execute destructive examples, production mutations, or commands that send real messages merely to verify documentation. Mark them unexecuted and explain what authorized environment would be needed. Static investigation is appropriate when it is the requested work; it is not a substitute for a required runtime check.

## Completion criteria

The requested artifact exists in its agreed destination; claims and diagram relationships are traceable; affected references are consistent; checks are accurately reported; unresolved scope or evidence is visible. A blocked required check means the task remains incomplete. A narrow successful update need not generate indexes, ledgers, or extra diagrams.
