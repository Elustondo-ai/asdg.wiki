ASDG separates enduring engineering responsibilities from the tools used to carry them out. GitHub is its primary engineering collaboration platform. It hosts the canonical Git repository and this Wiki. Teams can adopt the methodology in a local Git project without a cloud account. [Getting Started](https://github.com/Elustondo-ai/asdg/wiki/Getting-Started)

## Multiple coding agents, one engineering model

**Current integrations.** A project can initialize Codex, Claude Code or both. They read the same methodology, role definitions and skills. Codex has named role agents and a guard that requires human trust in the installed hooks. In Claude Code, a person selects a specialist through a skill; ASDG installs no equivalent guard. [Client integration contract](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/docs/client-integrations.md)

![A shared skill template supplies the Codex and Claude Code adapters. Both clients read the project’s AGENTS.md.](https://raw.githubusercontent.com/Elustondo-ai/asdg/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/docs/images/client-integrations.svg)

**Proposed adapters.** Cursor and GitHub Copilot are candidates. Each would need its own evidence for instruction loading, role selection and permission enforcement before a team could rely on it.

## Local context and synchronized working memory

Today, durable handoffs live in project artifacts and Git history. An agent can read the use case and test evidence in `docs/asdg/`, then check the project’s sprint state in `.asdg/sprint.json`. A chat’s role, focus and attitude belong to that conversation. The existing `promote` and `upgrade` commands synchronize reviewed methodology files only. [Session state](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/skills/asdg-focus/session-state.md) · [Synchronization scope](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/docs/synchronization.md)

**Proposed for Stage 07 Planning.** GitHub Issues would hold work items and their acceptance criteria. GitHub Projects would show priority and status across items. GitHub would own those published fields. Stage 07 would keep a local working snapshot with issue IDs, retrieval times and source versions, and record its own dependency analysis and proposed plans separately. If an issue changed after retrieval, the planner could flag its analysis as stale. The current distribution has no Issues or Projects connector.

Stage 07 already integrates priorities, gaps and dependencies. A report derives *Intended* from approved engineering artifacts, *Actual* from observed evidence and *Planned* from current Stage 07 items. Each specialist keeps one authoritative copy of its artifacts. [Planning contract](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/07-planning/types/contract.md) · [Stage perspectives](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/00-governance/docs/stage-perspectives.md)

## GitHub Actions and human authorization

The repository already supplies deterministic scripts for checking manifest hashes, running regressions and building a reproducible ZIP. The proposed GitHub Actions workflow would run those scripts on a pull request and attach the results to the revision under review. The source at `eb8b3a7` contains no Actions workflow. [Build and verification procedure](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/docs/distribution-build.md)

Moving an issue to *In progress* communicates a planning decision. Starting a client implementation sprint requires a human decision, an objective, an allowed path scope and acceptance criteria. An agent’s role further limits which files it may change. A passing check or a merged pull request supplies evidence; release publication and production deployment each require explicit authorization. [Sprint gate](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/00-governance/docs/sprint-gate.md) · [Review and Release contract](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/10-document-review-and-release/types/contract.md)

## Google Cloud as the first reference deployment

**Proposed for example applications.** A first reference implementation could use Firebase Hosting for a web interface, Cloud Run for its backend, Firestore where a document database fits, and Cloud Logging for operational evidence. Stage 05 Architecture would document the service choices, Stage 10 would review release readiness, Stage 11 would verify the authorized deployment in its target environment, and Stage 12 would feed observations back into planning. The portable distribution ships no cloud deployment. [Lifecycle baseline](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/docs/lifecycle-baseline.md) · [Operations contract](https://github.com/Elustondo-ai/asdg/blob/eb8b3a7e6144192a2aff8fc5f31e7f90829382b9/11-operational-reality-devops-and-user-acceptance/types/contract.md)

AWS and Azure are possible future implementations. A container may move between providers while a Firestore-dependent data model may need redesign. Documenting those dependencies, build inputs and environment settings gives a team a basis for deciding when a second implementation is worth maintaining.
