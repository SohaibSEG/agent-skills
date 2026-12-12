# Modeling and repairing technical diagrams

## Recover a model before drawing

Start with one reader question and one scope: a system boundary, use case, stateful entity, schema, or deployment environment. Trace its source evidence. The diagram should make the answer visible without requiring the reader to reverse-engineer the page layout.

For anything beyond a trivial sketch, keep a small model in working notes or the authoring source. Use the native model when the tool provides one; do not introduce another JSON format merely for ceremony.

| Model item | Record what matters |
|---|---|
| View | Reader, question, abstraction level, boundary, scenario/environment, exclusions |
| Node | Stable ID, displayed name, kind, responsibility, owning boundary, evidence |
| Relationship | Stable identity if needed, source, target, meaning, direction, condition, evidence |
| Behavioral qualifiers | Sync/async, ordering, cardinality, retry, failure or uncertainty only where established |

Distinguish an import dependency from a runtime call, a call from a data transfer, and containment from execution order. Do not derive runtime relationships solely from directory layout or import graphs. Label hypotheses, proposed behavior, and unknowns where the reader encounters them. Prefer omitting an unsupported relationship with an explicit gap over drawing it as fact.

Groups carry actual meaning: deployment, trust, ownership, or logical containment. Identify which meaning applies. A shared color is not proof that elements share a process or transaction. Consistent IDs are useful across views; invented universal ownership is not.

## Match the model to the notation

| View | Semantic checks |
|---|---|
| C4 context/container/component | Title identifies level and scope. Each node has a clear role; external actors are distinct. Context hides internals; container shows runnable applications and stores; component zooms into one container. Do not equate folders, Docker containers, and C4 containers |
| Sequence | Lifelines are actual participants. Message order follows the scenario. Separate calls, returns, events, waits, alternatives, loops, and parallel activity. Do not turn asynchronous delivery into a synchronous return or imply success before confirmation |
| State machine | Nodes are states, not activities. Transitions name events and relevant guards/actions. Check initial/terminal states, transition writers, forbidden transitions, and conditional reachability. An error outcome need not be a persisted state |
| ER / data relationships | Declare logical or physical scope. Verify optionality and multiplicity from constraints and behavior. A foreign-key column name alone does not establish one-to-one cardinality. Separate ownership, references, and inheritance |
| Data flow | Identify data, direction, producers, consumers, stores, transformations, and relevant trust boundaries. Do not confuse control messages with payload movement |
| Deployment | Name the environment and evidence. Separate logical services from instances and execution hosts. Do not invent replicas, regions, failover, or network segmentation from generic framework defaults |

Use accepted notation consistently. If a custom line or shape encodes a distinction, explain it in a legend. Relationship labels should describe the action in the indicated direction; include protocol when it matters and is known. Avoid bidirectional arrows when two distinct operations need separate labels.

## Decompose without changing meaning

Use an overview to locate responsibilities, then a detail view for the behavior the reader needs to inspect. Keep the same names and boundaries. Explicitly mark omitted detail and where it lives. Do not compress different security or transaction boundaries into one node merely to reduce edge count.

Split by question before splitting by an arbitrary node limit. For example, an architecture view answers which units exist; a checkout sequence answers when payment and inventory operations happen. Combining both often produces an unreadable and ambiguous graph.

If an external dependency appears more than once for routing clarity, mark it as another visual occurrence of the same logical entity. Do not make repeated icons look like independent replicas. Avoid invisible semantic nodes or fabricated edges used only to force layout; use native layout constraints instead.

## Repair layout in this order

1. **Correct the view.** Remove irrelevant detail, separate mixed levels, and split independent scenarios. Preserve significant exceptions and failures in focused views rather than hiding them.
2. **Compose the reading path.** Put the entry or focal point where reading starts. Arrange stages consistently; keep related nodes close and boundary-crossing relationships visible. Choose direction for the destination, not a universal LR/TB rule.
3. **Improve labels.** Use short, specific names and action verbs. Move rationale into captions or prose. Increase available node space before reducing font size. Do not abbreviate away domain distinctions.
4. **Tune layout.** Adjust ranks, grouping, spacing, ports, or routing using supported controls. Keep labels off connectors and unrelated nodes. For D2, inspect available engines and their capabilities; for directed Graphviz graphs, consider dot, while other graph shapes may need another engine. Tool choice is not evidence of diagram correctness.
5. **Inspect the actual render.** At intended document width, verify edge endpoints, crossings, labels, boundaries, arrowheads, contrast, and padding. Split or recompose if readable labels require constant zoom. Inspect the exported file, not just an editor preview.

If a supported engine cannot express the needed layout, change the engine or representation only within the user's format constraints. Preserve the semantic model when creating a custom presentation. Do not use HTML cards and arrow characters to approximate complex topology; render a real graph or authored vector diagram and use text for its explanation.

## Review with concrete questions

Check meaning and communication independently. A reviewer should be able to identify the boundary and main path, understand what each arrow asserts, and locate a relevant exception. Check these against evidence before checking visual polish.

| Failure example | Correct response |
|---|---|
| Payment request times out; diagram shows a database write named failed | Show uncertainty/wait at the caller. Add a persisted failure only if the implementation writes one |
| README says exactly-once; consumer retries without deduplication evidence | Preserve the contract separately; show source-supported retry behavior and label the guarantee unresolved |
| Context diagram mixes customer, whole application, controller, and table | Retain customer/system/external dependencies in context; move internals into an appropriate detail view |
| Three deployment replicas are drawn because Kubernetes is present | Remove unsupported replica claims or label them proposed; inspect environment manifests before asserting them |
| Custom SVG retains nodes but reverses a refund edge | Reject the render; compare endpoints, direction, labels, guards, and boundary membership against the source model |

These are review examples, not a claimed automated test suite. For unfamiliar notation or renderer-specific features, consult the installed version's documentation and validate against that implementation.
