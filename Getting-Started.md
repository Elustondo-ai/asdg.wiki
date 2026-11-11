Start with an existing Git project and one engineering question worth answering. A useful first question is “Which use case are we trying to support, and what evidence would show that it works?” Governance 00 can help you identify the appropriate specialist before anyone changes application code.

## Before you install

The portable methodology lives under `asdg/` in the consuming project. The installation guide covers macOS and Linux with Git and Python 3.9 or later. Choose Codex, Claude Code, or both according to the clients your team actually uses. [Canonical installation guide](https://github.com/Elustondo-ai/asdg/blob/main/docs/installation.md) · [Client integrations](https://github.com/Elustondo-ai/asdg/blob/main/docs/client-integrations.md)

**Choosing a version.** Use a reviewed source revision or distribution that passes the installer’s integrity checks. At the November 11, 2026 review, published revision `426e6783` had 26 differences from its delivery manifest, and the canonical repository had no published GitHub release. If you are evaluating that snapshot, wait for a reviewed installation input with a matching manifest. [Reviewed source revision](https://github.com/Elustondo-ai/asdg/tree/426e6783cccd3a9285776473fb0a98de83c6a0ae) · [Canonical releases](https://github.com/Elustondo-ai/asdg/releases)

## What to expect

![A verified ZIP and a pinned clone feed the same installation engine, preview and human approval step.](https://raw.githubusercontent.com/Elustondo-ai/asdg/main/docs/images/installation-engine.svg)

*The two supported inputs share one installer. Team readiness is checked after file verification.*

1. **Preview in the target project.** Follow the canonical installation guide. For a reviewed clone, its copy-ready prompt identifies the source commit, target repository and client. The preview lists proposed files, configuration and team setup. [Clone installation prompt](https://github.com/Elustondo-ai/asdg/blob/main/docs/install-clone-prompt.md)
2. **Review the complete plan.** Check the target, generated changes and requested client setup. Approve the exact plan if it matches your intent. A changed plan needs a fresh review. [Initialization workflow](https://github.com/Elustondo-ai/asdg/blob/main/skills/asdg-init/SKILL.md)
3. **Verify files and client readiness.** The local verifier checks the installation. The client workflow separately establishes team readiness. Codex prepares Governance and twelve specialist chats. Claude Code provides role adapters with manual specialist selection. Review Codex hook trust in the client. [Client behavior and verification](https://github.com/Elustondo-ai/asdg/blob/main/docs/client-integrations.md)

## Your first working session

Ask Governance for the project’s recorded status. Then give a specialist a bounded question, such as “Read the existing use cases and identify which parts of the report export still lack acceptance criteria.” The specialist can save evidence within its documentation ownership. Application implementation requires a human-started sprint with an agreed objective, file scope and acceptance criteria.

You will find reader-facing evidence in `docs/asdg/` and durable workflow state in `.asdg/`. Start there when a later session needs to recover a decision. [Working with ASDG](https://github.com/Elustondo-ai/asdg/blob/main/docs/usage.md)
