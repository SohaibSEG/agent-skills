# Authoring useful documentation

Choose the reader's task before the format. Follow established repository structure and language. A brief overview can link to deeper references without repeating their contracts.

## Document types

| Type | Include | Do not confuse with |
|---|---|---|
| Tutorial | A bounded learning outcome, prerequisites, runnable progression, expected results | Exhaustive reference |
| How-to / runbook | Starting conditions, steps, success checks, failure handling, recovery where applicable | A conceptual essay |
| Reference | Exact supported interfaces, fields, defaults, constraints, errors, examples | Guessed usage or promotional prose |
| Explanation | System boundary, mechanisms, rationale where evidenced, trade-offs, diagrams | An implementation transcript |
| Proposal / design | Problem, options, chosen or proposed direction, consequences, unresolved decisions | Existing behavior |

An accepted contract is normative even when implementation diverges. Preserve historical decisions and release records; add a correction or superseding entry rather than rewriting what was previously decided. Mark mixed documents at section level when their descriptive and normative content differs.

## Contracts by surface

- **HTTP or RPC:** operation, route, version, authentication and authorization, request and response schemas, required/optional/nullable distinctions, defaults, errors, pagination, idempotency, and limits when evidenced.
- **Events or webhooks:** producer/consumer, event shape and version, delivery and ordering guarantees, deduplication, retry policy, failure destination, and verification mechanism where applicable. A queue dependency alone does not establish delivery guarantees.
- **CLI or configuration:** command/key, type, default, precedence, required conditions, validation, effects, examples, and restart/reload behavior. Describe secret inputs using placeholders. Distinguish documented environment keys from keys actually read.
- **Data:** ownership, relationships, constraints, lifecycle, migration source, deletion/retention, and transaction boundaries. Distinguish logical entities from physical storage when both views matter.
- **Integrations:** direction, protocol, responsibility, input/output, failure effects, and relevant trust boundary. Identify environment-specific behavior instead of generalizing it.

Make requested reference scope exhaustive; explicitly identify gaps rather than fabricating values. Prefer generated contracts when authoritative, but inspect custom middleware and behavior omitted by the generator. Update generation sources, not derived files alone.

## Writing and examples

Lead with the action or conclusion. Use concrete terms, descriptive headings, and short connected paragraphs. Preserve user voice and local style. Put branch-heavy behavior in a diagram or decision table; straightforward instructions can remain a numbered list.

Distinguish rationale supported by an ADR or history from your inference. Include exact paths and symbols when they help readers navigate. Keep changing implementation detail out of high-level explanations unless it answers the reader's question.

An example should show realistic, sanitized input and expected output. Verify syntax or execute it at the level the task requires and permissions allow. Report whether it was executed, statically checked, or remains unverified. Do not claim that all runbook steps ran just because a help command succeeded. Never run dangerous commands merely to make this status green.

Give each fact an authoritative home. Link from overviews, indexes, and related docs. Add a new document to an existing index where appropriate. Do not force a new documentation hierarchy on a repository for a one-page request.
