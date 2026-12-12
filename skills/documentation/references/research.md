# Source comparison and design rationale

Reviewed online on 2026-10-26. These are author assessments of published instructions, not execution benchmarks, independent user reviews, or endorsements. Upstream main branches can change. The package is an original synthesis; no upstream code, renderer, asset, or instruction file is bundled. The links document inspiration rather than runtime dependencies.

## Reverse engineering

| Source | Strengths | Limitations for this skill | Decision |
|---|---|---|---|
| [Nearform Unwind](https://github.com/nearform/unwind) | Deterministic inventory, layer analysis, stable coverage anchors, incremental refresh, and explicit open business questions | Node/pnpm and scanner orchestration add setup; supported languages receive stronger coverage than others; rebuild planning and execution exceed ordinary documentation scope; inventory coverage cannot establish behavior correctness | Use reproducible scoped inventories and coverage gaps for broad work. Do not require its scanner, rebuild phases, or pure-LLM fallback |
| [Riekelt: documenting legacy codebases](https://github.com/riekelt/technical-writer/blob/main/plugins/technical-writer/skills/documenting-legacy-codebases/SKILL.md) | Surveys interfaces before writing; distinguishes contracts from implementation; checks reachability and tracks evidence and unknowns | Blanket rejection of inline source references limits navigability; prescribed second-reader and campaign machinery are heavy for small tasks; prioritizing local HEAD cannot establish deployed behavior | Retain evidence and survey discipline; scale to scope; allow useful citations; distinguish source and runtime evidence |
| [Grid Dynamics Rosetta: reverse engineering](https://github.com/griddynamics/rosetta/blob/main/instructions/r3/core/skills/reverse-engineering/SKILL.md) | Extracts rules, preconditions, relationships, and implicit state machines; consolidates scattered logic | Filtering out workarounds or identity mechanics can hide important current behavior; instruction to describe intended outcomes creates tension with factual-only rules; compulsory terminology cleanup can expand scope | Separate actual behavior, requirements, and inferred intent; retain relevant technical contracts; map aliases without renaming code |
| [Magnus919: software architecture analysis](https://github.com/magnus919/agent-skills/blob/main/software-architecture-analysis/SKILL.md) | Explicit evidence labels, data-flow and ownership analysis, useful interface and coupling lenses | Largest-file heuristic can miss small critical entry points; redesign/provider implementation exceeds documentation; absence of ASCII is not a rendering test; Mermaid-only and no-source-snippet rules restrict outputs | Trace registered flows; label evidence; preserve documentation boundaries; use real renderer checks |

## Documentation authoring and maintenance

| Source | Strengths | Limitations for this skill | Decision |
|---|---|---|---|
| [Riekelt: technical writing](https://github.com/riekelt/technical-writer/blob/main/plugins/technical-writer/skills/technical-writing/SKILL.md) | Distinguishes descriptive, normative, historical, reference, and operational writing; sources claims and avoids duplicate ownership | Rigid punctuation and historical-edit rules can overrule local conventions; requiring every runbook step to run is unsuitable for destructive procedures; automatic project-memory changes exceed a prose request | Classify document sections and preserve history; use local style; report execution scope honestly; do not bootstrap agent configuration |
| [mthines: docs](https://github.com/mthines/agent-skills/blob/main/skills/authoring/docs/SKILL.md) | Clear init/update/readme/audit modes; Diátaxis organization; drift detection and topic ownership; progressive loading | Closely coupled to Claude configuration; init creates configuration and gitignore changes; marketing-style README requirements do not fit all engineering repos; broad read-all-docs behavior is costly for small updates | Keep task modes and document ownership; preserve existing repository structure; no automatic configuration or mandatory marketing elements |

## Technical diagramming

| Source | Strengths | Limitations for this skill | Decision |
|---|---|---|---|
| [Microsoft HVE: C4 architecture](https://github.com/microsoft/hve-core/blob/main/.github/skills/hve-core/c4-architecture/SKILL.md) | Separates architecture levels; evidence-based boundaries and deployment; preserves IDs during updates; renderer-specific validation | Default context/container/component trio may overproduce; shipped renderer support is Mermaid-only; full references add overhead to a tiny diagram | Choose only needed levels, keep evidence and update stability, use available target renderer |
| [EventHorizon: draw technical diagrams](https://github.com/eventhorizon-cli/skills/blob/main/draw-technical-diagrams/SKILL.md) | Faithful redraw versus new creation; semantic topology checks; static checks plus actual visual inspection; editable source and embedding checks | Blog-oriented aspect ratios, white background, and fixed palette are not universal; renderer download and automatic SVG fallback may violate environment or format constraints | Preserve semantics and inspect renders; adapt layout to destination; require explicit agreement before replacing a prescribed renderer. Raw URL returned 404 during this review; GitHub's indexed file view was readable, so current raw availability was not verified |
| [Cole Medin: Excalidraw diagram](https://github.com/coleam00/excalidraw-diagram-skill/blob/main/SKILL.md) | Editable visual explanations, concrete examples, reusable palette, render/view/fix workflow | Large instruction payload; mandatory visual variety and low boxed-text targets may conflict with consistent technical notation; Claude-specific renderer paths need adaptation; redistribution license not established in this review | Use editable outputs and visual verification; prefer consistent semantics; do not copy its assets, scripts, or prose |
| [Riekelt: diagramming processes](https://github.com/riekelt/technical-writer/blob/main/plugins/technical-writer/skills/diagramming-processes/SKILL.md) | Chooses notation by question; versioned source; diagrams treated as factual claims; meaningful failure paths and maintenance | Blanket exclusion of code diagrams and PlantUML/ArchiMate preference restrict legitimate tasks; renderer ownership requirements can add friction | Keep evidence, question-based selection, and synchronized updates; allow requested code views and existing repository formats |

## Decisions embodied in this package

1. One entry point routes to four focused references. Research is optional context for maintainers, not loaded during every documentation task.
2. Evidence status and document type are independent: observed behavior may violate a normative contract. Keep both visible.
3. Coverage is measured against an explicit inventory, with dynamic-discovery limits. No file-count proxy for semantic completeness.
4. Diagram semantics, syntax, rendering, and visual quality are separate checks. Use the actual destination tooling and retain editable source.
5. Scope follows the request. Missing required services stop the work; documentation never silently authorizes code fixes, configuration bootstrap, deployment, or publication.

## Validation boundary

Package validation and reference checks establish packaging integrity, not general agent performance. Behavioral evaluation should use a small real codebase and test whether the resulting docs correctly explain reachable paths, conflicts, and gaps. Do not claim an independent evaluation unless one actually occurred. No runtime renderer or upstream scanner is bundled or execution-tested here.

## Follow-up: technical diagramming, not HTML packaging

The user clarified that the core problem is technical diagramming: recovering correct relationships, choosing a useful view, composing readable topology, and checking the result. HTML is optional packaging. The follow-up below informed `diagram-modeling.md`; these remain instruction reviews, not tool benchmarks.

| Source | Strength | Limitation | Adaptation |
|---|---|---|---|
| [Magnus919: C4 diagramming](https://github.com/magnus919/agent-skills/blob/main/c4-diagramming/SKILL.md) | Explicit audience/communication gate, consistent abstraction, source and rendered review; distinguishes validity from communication quality | Prescribed artifact-pyramid paths and neighboring skill dependencies do not fit every repository | Retain audience, scope, and abstraction checks without importing directory conventions |
| [jonmagic: D2 diagrams](https://github.com/jonmagic/skills/blob/main/skills/d2-diagrams/SKILL.md) | Practical authoring, rendering, nested structures, engine selection, and broad syntax coverage | Installation-first behavior, lengthy syntax payload, and fixed width guidance do not establish semantic correctness or destination readability | Keep D2 as an available authoring choice, verify capabilities, and judge final destination size |
| [mblauberg: D2 diagrams](https://github.com/mblauberg/provenant/blob/main/skills/d2-diagrams/SKILL.md) | Simplifies conceptual problems before switching tools; source/export ownership and actual render inspection; avoids automatic installs | Publication and language defaults are specialized; delegates some work to sibling skills | Retain simplification-first layout repair and source ownership without specialized defaults |
| [ANU-HDRH: draw-diagram](https://github.com/ANU-HDRH/claude-goodies/blob/main/plugins/draw-diagram/_source/SKILL.md) | Distinguishes semantic source from custom presentation; checks node/edge correspondence and records render-input freshness | Governed approval stages and D2-centric machinery add overhead; node/endpoint equality cannot prove label, guard, or direction fidelity by itself | Preserve the semantic source and explicitly compare meaningful attributes when creating a custom render; use provenance only where worthwhile |

Authoritative references used to check the synthesis:

- [C4 review checklist](https://c4model.com/diagrams/checklist): makes view scope, element meaning, notation, and relationship intent reviewable. The new guidance paraphrases these concerns and adds code-evidence checks rather than copying its checklist.
- [Structurizr DSL](https://docs.structurizr.com/dsl): an option for maintaining a shared architecture model and multiple views. It is not a required runtime dependency.
- [D2 layout documentation](https://d2lang.com/tour/layouts/): engine capabilities differ; positioning controls cannot be assumed portable. The skill now requires capability checks when tuning layout.
- [Graphviz layout documentation](https://graphviz.org/docs/layouts/): multiple engines serve different graph structures. The skill separates engine selection from modeling decisions.

The resulting workflow is evidence → semantic model → focused views → layout → render → semantic and visual review. The text explains rationale and exceptions; it does not compensate for a confusing diagram. No new renderer, external package, or HTML framework is installed by this change.
