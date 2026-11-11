ASDG divides responsibility across the software lifecycle. Consider a team adding an export feature. “Export the report” leaves open who needs the file, what it must contain, and how the team will know it is correct. Those questions call for different kinds of work.

## Four pillars

| Pillar | What it means for the export |
| --- | --- |
| **Spec-driven** | Describe who will use the file and what a correct export contains. This gives design and testing a shared target. |
| **Knowledge-centric** | Keep the use case, sample output and rationale in the project. A reviewer can recover why column order matters. |
| **Iterative** | Try a representative report first, compare the result with the sample, and revise the design when the evidence warrants it. |
| **AI-assisted** | Ask a specialist to surface ambiguities or propose test cases. The engineer decides which behavior to accept and which changes to authorize. |

## Who owns what

**00 Governance** coordinates the work, checks project and sprint state, and brings evidence and decisions back to the human. Each of the twelve specialists owns a different engineering responsibility. A project may revisit any of these concerns as it learns.

| Stages | Responsibilities |
| --- | --- |
| 01–03 | **01** Context and domain analysis · **02** Purpose · **03** System model and use cases |
| 04–06 | **04** Benchmarks, test strategy and success criteria · **05** High-level design and architecture · **06** Viable proof of concept |
| 07–09 | **07** Planning · **08** Low-level design · **09** Build and test cycle |
| 10–12 | **10** Document, review and release · **11** Operational reality, DevOps and user acceptance · **12** Observability, insights and learning |

**ASDG Admin** maintains the methodology under explicit human authorization. Project specialists work within their assigned roles. The lifecycle baseline defines the stage names, and the catalogue points to each role’s entry and contract. [Lifecycle baseline](https://github.com/Elustondo-ai/asdg/blob/main/docs/lifecycle-baseline.md) · [Agent catalogue](https://github.com/Elustondo-ai/asdg/blob/main/00-governance/types/agent-catalog.json) · [Admin mandate](https://github.com/Elustondo-ai/asdg/blob/main/admin/AGENTS.md)

## Where judgment meets a deterministic check

In the export example, a specialist might notice that two customers share the same display name and propose a test. A deterministic check can then compare the exported identifiers with known expected values. ASDG uses that same distinction in its own tooling. A role can propose a change, the human can authorize a sprint with explicit scope, and the local checker can evaluate each requested implementation path against the recorded scope.

```mermaid
flowchart TD
    A["Specialist proposes a change and acceptance criteria"] --> B["Human authorizes a scoped sprint"]
    B --> C{"Is the requested path in scope?"}
    C -->|Yes| D["Build and Test implements and gathers evidence"]
    C -->|No| E["Return the scope question to the human"]
    D --> F["Human reviews the result against the criteria"]
```

*One client implementation decision.* Role ownership and runtime permissions also apply. A passing path check says nothing about whether the export contains the right data. [Sprint gate](https://github.com/Elustondo-ai/asdg/blob/main/00-governance/docs/sprint-gate.md) · [Role and runtime contract](https://github.com/Elustondo-ai/asdg/blob/main/00-governance/docs/runtime-contract.md)

## Reading capability claims

| Status | An example and its evidence |
| --- | --- |
| **Implemented** | The local CLI reads recorded state and checks sprint scope. Native hook enforcement also requires trust and verification in the actual client. [Usage](https://github.com/Elustondo-ai/asdg/blob/main/docs/usage.md) · [Native integration limits](https://github.com/Elustondo-ai/asdg/blob/main/docs/native-integration.md) |
| **Experimental** | Optional model-generated status advice depends on a compatible SDK and signed-in runtime. Its live behavior is unverified for this package. [Status guidance](https://github.com/Elustondo-ai/asdg/blob/main/docs/usage.md#optional-ai-advice) |
| **Proposed** | One design would let multiple roles draw on shared guidance for concerns such as cost or security. The design record describes the trade-offs and the proposed pilot. [Design proposal](https://github.com/Elustondo-ai/asdg/blob/main/docs/proposals/roles-concerns-and-focus/12-option-composition.md) |
| **Historical** | Earlier recordings use the name ASDLC and reflect that edition’s terminology. Use the current lifecycle baseline for role selection. [Presentation archive selection](https://github.com/Elustondo-ai/asdg/wiki/Presentations#historical-recording) |
