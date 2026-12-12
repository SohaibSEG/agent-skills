# Technical diagrams

Use [Modeling and layout](diagram-modeling.md) when deriving a diagram from code, splitting a complex view, or repairing confusing topology. It provides the semantic model, notation-specific checks, and layout repair order.

## Establish meaning before layout

Identify the question, audience, evidence boundary, nodes, relationships, direction, conditions, and abstraction level. Separate existing and proposed architecture. When faithfully redrawing an existing image, preserve its observable topology and labels; disclose ambiguous parts rather than silently redesigning them. When updating a diagram, preserve stable IDs and unrelated structure.

| Reader question | Suitable view |
|---|---|
| Who uses the system and what surrounds it? | C4 system context |
| What runnable units and stores make it up? | C4 container; a container is not necessarily Docker |
| What responsibilities exist within one unit? | Component view scoped to that unit |
| In what order do parties exchange messages? | Sequence diagram, including relevant failure or asynchronous paths |
| What decisions or state transitions occur? | Flowchart or state machine |
| How does data relate or move? | ER diagram for relationships; data-flow diagram for movement |
| Where does it run? | Deployment view for a named, evidenced environment |

Choose only the views the task needs. Allow code-level views for navigation or debugging when requested; do not generate them by default. Do not mix deployment instances with logical components without a clear distinction.

## Choose source and renderer

Use the repository's established format or the user's requested format. Otherwise prefer Mermaid for ordinary repository diagrams. Use Structurizr when several maintained C4 views need shared identities and relationships; D2 for declarative architecture drawings with selectable layout engines; PlantUML for an established UML/ArchiMate workflow; Graphviz for layout-heavy graphs; or editable Excalidraw for visual explanation when suitable tooling is available. Direct SVG can support precise layouts when format choice is open. A prescribed format is a constraint, not a suggestion.

Choose notation and layout engine separately. C4 defines modeling abstractions; Mermaid, D2, and Structurizr are authoring options, not substitutes for choosing the right abstraction. Check installed engine capabilities rather than assuming all engines support the same positioning controls.

Keep editable source with the documentation. Inline Mermaid is suitable when the host renders it; separate source files are useful for exported images and multiple consumers. Avoid maintaining two competing logical sources. Record how any exported view is regenerated.

For Mermaid, inspect the target renderer/version before using specialized syntax such as C4. Ordinary subgraphs can convey C4 concepts if clearly labeled; do not claim specialized syntax support without checking. Use stable node IDs and quote human labels. Render with repository tooling or an already available compatible renderer. Missing required tooling is a pending prerequisite, not permission to change format or silently install dependencies.

For Excalidraw, use supported element schemas and bindings from the available renderer/library. Preserve IDs, groups, and arrow bindings during edits. Deliver the editable file with requested exports. Do not upload private architecture to a hosted editor merely to obtain a render.

## Semantic and visual review

1. Check each node and edge against evidence: owner, direction, message/event, guard, and environment. An unlabeled arrow must not conceal whether it means dependency, data, control, or time.
2. Check success and failure semantics. Timeout is absence of a response, not proof of a failure write. Keep retries, terminal states, concurrent work, and transaction boundaries accurate.
3. Run the actual target parser/renderer when rendering is required. A valid JSON file, Markdown fence, or absence of ASCII characters does not prove diagram validity.
4. Open the rendered output at its destination size. Check clipping, overlap, label readability, arrowheads, routing, contrast, and accidental connections to group borders. Revise and re-render affected outputs.
5. Check embedding paths and provide a short accessible caption or textual equivalent. Use labels and shapes as well as color. Report semantic, syntax, render, and visual checks separately.

Split a crowded diagram by reader question or abstraction level before shrinking text. Prefer consistent notation over mandatory visual variety. Use layout direction, aspect ratio, and palette appropriate to the destination rather than fixed blog-only dimensions.

If source-only output was requested, validate semantics and available syntax checks and state that no render was performed. If rendering or visual review was required but unavailable, keep that requirement pending. Never describe an uninspected image as visually verified.

## Deliver the diagram as an engineering artifact

Include the requested rendered view, its editable source, a concise caption explaining the point, and relevant assumptions or exclusions. Keep evidence locators in adjacent prose or a compact ledger rather than overloading node labels. If the user asks for a diagram, do not deliver only source code unless source-only output was requested or rendering is blocked.

For a set of views, preserve node identities, ownership, and terminology across zoom levels. A detail view refines an overview element; it must not silently change its relationships. Existing source/model remains authoritative. A bespoke SVG or other presentation derived from it must preserve nodes, edge endpoints, direction, labels, guards, and grouping; compare these explicitly before accepting the prettier result. An endpoint-set match alone does not prove semantic equivalence.

Record the renderer version, layout engine, command, and relevant style/font dependencies when reproducibility or future regeneration matters. Source hashes can reveal stale output, but cannot prove that the source accurately describes the system. Do not add a pipeline or provenance script for a one-off diagram unless needed.
