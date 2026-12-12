# Updating and auditing documentation

## Bound the change

For an update, identify the requested revision range, changed paths, or topic. Inspect both the diff and current implementation; a diff alone misses behavior supplied elsewhere. Do not invent a base branch. Where the scope is ambiguous, use repository context or ask for the comparison target.

Map changed behavior to existing document owners and diagrams. Include affected callers, schemas, setup commands, examples, indexes, and configuration. Preserve unrelated wording, IDs, anchors, and working-tree changes. A small change does not need an audit of every document.

## Audit before correcting

An audit returns findings unless edits were requested. For each finding provide the claim, evidence, reader consequence, owning location, and smallest correction. Separate incorrect guidance from missing coverage, stale rendering, broken navigation, and style preferences. Avoid numeric quality scores without a defined rubric.

Check semantics as well as mechanics: a working link can point to the wrong behavior, and a rendering diagram can describe a removed flow. Confirm generated-file ownership before editing. Compare accepted requirements and historical records differently from descriptions of current behavior.

## Verification

Use existing checks for Markdown, local links and anchors, generated references, examples, and diagrams where relevant. Inspect external sources if a claim depends on their current contents. Use the diagram reference for rendered artifacts; syntax success is insufficient visual evidence.

When a behavior changes, update its prose, diagram source, and requested derived images together. Do not leave an old image labeled current. If a required renderer is unavailable, stop for the prerequisite; preserve the draft and report the stale render as unresolved instead of claiming completion.

Report only checks actually run, their scope, and results. A documentation-only change usually does not require application-wide tests. If a required test needs an unavailable local service, stop and ask the user to restore it; do not substitute mocks or partial validation.

## Handoff

For a long campaign, retain the inspected revision, coverage denominator, completed documents, unresolved questions, and next evidence needed in the agreed working location. Keep campaign history out of product documentation unless requested. A short update can finish with changed paths, validation, and remaining limitations.
