# Investigating an existing system

## Establish the evidence boundary

Record the repository, revision, working-tree changes, selected subsystem, intended reader, and exclusions. Treat existing docs as material to verify, while respecting applicable repository instructions. Do not fetch production data to compensate for missing source evidence.

For broad documentation, enumerate relevant surfaces with repository tools, `git ls-files`, `rg --files`, framework route metadata, or an existing parser. Include entry points and jobs, public contracts, configuration, storage, integrations, and build/deploy definitions. Exclude vendored and generated code from manual reading where its authoritative source is available. Record exclusions and discovery limits, especially dynamic registration.

A scanner gives candidates, not semantic truth. Do not estimate endpoint coverage from the proportion of files read. Scope coverage to a reproducible inventory and state whether discovery itself is complete or partial.

## Trace behavior

Start from the user's scenario or actual registration site. Follow inputs through validation, authorization, business decisions, transactions, persistence, messages, and responses. Inspect callers and consumers across boundaries. Large files are not automatically important; trace reachability and contract ownership.

Capture relevant branches: invalid input, missing access, duplicate requests, retries, timeouts, partial failure, rollback, cancellation, and recovery. Include concurrency and ordering only where they change the documented behavior. Avoid expanding this into an unsolicited security or performance audit.

For a domain rule, identify its trigger, preconditions, result, side effects, failure behavior, and source. Consolidate guards scattered across layers without losing their ordering or exceptions. Do not infer an invariant just because a UI usually supplies valid input.

For state machines, distinguish stored states from derived states. Nullable fields suggest candidate combinations, not proof every combination is reachable. Check transition writers, guards, and callers. Label unsupported transitions unknown rather than inventing them.

Map synonyms in a glossary, preserving real API and code names so readers can search them. Do not rename the codebase to enforce a preferred term. Separate domain concepts from storage details, but retain physical keys, indexes, isolation, and constraints when the audience needs a database reference or operational explanation.

## Resolve disagreements

| Conflict | Documentation response |
|---|---|
| README says retry; implementation returns immediately | State actual source-supported behavior and identify the stale description |
| Accepted contract requires retry; implementation returns immediately | Preserve the requirement and record the divergence |
| Test expects a behavior but no matching code path is found | Report competing evidence and investigate wiring; do not call it observed |
| Runtime disagrees with local source | Check revision, environment, flags, and configuration before generalizing |
| Name suggests obsolete code but registration reaches it | Document the reachable behavior and terminology mismatch |

## Evidence and coverage for broad work

A compact working ledger can use:

| Surface / stable ID | Evidence (revision, path, symbol or command) | Claim status | Owning document / section | Verification / gap |
|---|---|---|---|---|

Use stable domain identifiers such as method plus route or event name when possible. Record covered, partial, excluded, and unknown items separately. Counts must state the denominator, collection command, and date. Coverage of inventory items does not prove correctness or all possible behaviors.

Before completing a cross-system explanation, trace one representative scenario across the documented seams and inspect a material failure path. Report the extent checked. Preserve unanswered questions with what was searched and what evidence would resolve them; do not require an empty unknowns file for a small task.
