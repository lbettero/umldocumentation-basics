# UML Documentation Basics

A platform-independent AI skill for discovering software requirements and documenting existing implementations in separate, traceable parts with editable PlantUML source.

## What it delivers

- Requirements, business rules and acceptance criteria.
- A use-case catalog with main, alternate and error flows.
- Applicable use-case, class and sequence diagrams as standalone PlantUML blocks.
- Traceability between requirements, cases, code and test evidence.
- Scope, MVP, stages, decisions and open questions when requested.

The default artifacts are `REQUIREMENTS.md`, `USE_CASES.md`, `USE_CASE_DIAGRAM.md`, `CLASS_DIAGRAM.md`, `SEQUENCE_DIAGRAM.md` and `TRACEABILITY.md`. Existing project conventions take precedence. Narrow requests produce only the relevant parts.

This edition does not create a consolidated Markdown report or a PDF. Rendering diagrams is optional; source-only delivery is supported, with validation limits disclosed.

## Use with an AI assistant

Provide `SKILL.md` and the referenced resources through your platform's supported skill loader, project instructions or attachments. No specific AI vendor, model, plugin or installation path is required. The assistant needs access to the project sources or supplied evidence; shell access is optional.

Example request:

> Apply UML Documentation Basics to this project. Produce separate English documentation parts and independently copyable PlantUML source. Distinguish observed implementation, confirmed requirements, proposals and executed checks.

The skill and its own documentation are in English. Project documentation defaults to English unless another language is explicitly requested.

## Optional inventory helper

```text
python <skill-directory>/scripts/inventory.py <project-root> --output <project-root>/docs/CODE_INVENTORY.json
```

Requires Python 3.10+. It uses ripgrep when available and otherwise falls back to filesystem traversal without interpreting `.gitignore`. It inventories metadata, excludes common sensitive/generated paths and does not analyze behavior. It does not call an AI API. Review coverage and exclusions before sharing outputs.

PlantUML syntax checking uses a local installation when available. No public renderer is required; private code or diagrams must not be sent to one without authorization.

## Repository contents

- `SKILL.md`: portable workflow and delivery boundaries.
- `references/`: documentation, UML and requirements discovery guidance.
- `scripts/inventory.py`: optional source inventory helper.

Version: **1.0.1**. Platform independence describes the instructions, not a guarantee that every host has been tested. Applying the skill does not authorize commits, releases or publication.
