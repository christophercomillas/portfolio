# Spec Kit Comprehensive Guide

> A complete reference and practical playbook for using **GitHub Spec Kit (`v1.3.2`)** in this repository (`christophercomillas.github.io`), including what every folder and file does, how to build a project step-by-step, and how to handle requirement changes and feature retractions cleanly.

---

## Table of Contents

1. [Introduction & Core Concepts](#1-introduction--core-concepts)
   - [What Is Spec-Driven Development (SDD)?](#what-is-spec-driven-development-sdd)
   - [How This Repository Is Configured](#how-this-repository-is-configured)
   - [End-to-End Lifecycle](#end-to-end-lifecycle)
2. [Quick Reference: All 9 Spec Kit Commands](#2-quick-reference-all-9-spec-kit-commands)
3. [Complete Folder & File Reference](#3-complete-folder--file-reference)
   - [Repository Map](#repository-map)
   - [`.agents/skills/` — AI Agent Skills](#agentsskills--ai-agent-skills)
   - [`.specify/` — Root & Configuration Files](#specify--root--configuration-files)
   - [`.specify/integrations/` — Integrity & Provenance Manifests](#specifyintegrations--integrity--provenance-manifests)
   - [`.specify/memory/` — Project Governance Memory](#specifymemory--project-governance-memory)
   - [`.specify/scripts/powershell/` — Automation & Resolution Scripts](#specifyscriptspowershell--automation--resolution-scripts)
   - [`.specify/templates/` — Core Document Scaffolds](#specifytemplates--core-document-scaffolds)
   - [`.specify/workflows/` — Orchestrated Workflow Definitions](#specifyworkflows--orchestrated-workflow-definitions)
   - [Runtime-Generated Folders & Files](#runtime-generated-folders--files)
   - [Optional Customization & Extension Points](#optional-customization--extension-points)
   - [Quick Ownership & Git Matrix](#quick-ownership--git-matrix)
4. [Step-by-Step Guide: Implementing a Project with Spec Kit](#4-step-by-step-guide-implementing-a-project-with-spec-kit)
   - [Step 0: Prerequisites & Environment Setup](#step-0-prerequisites--environment-setup)
   - [Step 1: Define Project Principles (`/speckit-constitution`)](#step-1-define-project-principles-speckit-constitution)
   - [Step 2: Write the Feature Specification (`/speckit-specify`)](#step-2-write-the-feature-specification-speckit-specify)
   - [Step 3: Resolve Ambiguities (`/speckit-clarify`)](#step-3-resolve-ambiguities-speckit-clarify)
   - [Step 4: Create the Technical Plan (`/speckit-plan`)](#step-4-create-the-technical-plan-speckit-plan)
   - [Step 5: Validate Requirements Quality (`/speckit-checklist`) *(Optional)*](#step-5-validate-requirements-quality-speckit-checklist-optional)
   - [Step 6: Generate Executable Tasks (`/speckit-tasks`)](#step-6-generate-executable-tasks-speckit-tasks)
   - [Step 7: Pre-Implementation Audit (`/speckit-analyze`) *(Recommended)*](#step-7-pre-implementation-audit-speckit-analyze-recommended)
   - [Step 8: Execute Implementation (`/speckit-implement`)](#step-8-execute-implementation-speckit-implement)
   - [Step 9: Verify & Close Gaps (`/speckit-converge`)](#step-9-verify--close-gaps-speckit-converge)
   - [Managing Multiple Features & Switching Active Context](#managing-multiple-features--switching-active-context)
   - [End-to-End Worked Example](#end-to-end-worked-example)
5. [Handling Feature Changes, Pivots, and Retractions](#5-handling-feature-changes-pivots-and-retractions)
   - [Change & Retraction Decision Matrix](#change--retraction-decision-matrix)
   - [Workflow 1: Changing Requirements Before Implementation](#workflow-1-changing-requirements-before-implementation)
   - [Workflow 2: Pivoting or Changing Scope Mid-Implementation](#workflow-2-pivoting-or-changing-scope-mid-implementation)
   - [Workflow 3: Partially Retracting a User Story or Requirement](#workflow-3-partially-retracting-a-user-story-or-requirement)
   - [Workflow 4: Fully Retracting an Unshipped Feature](#workflow-4-fully-retracting-an-unshipped-feature)
   - [Workflow 5: Fully Retracting an Already-Shipped Feature](#workflow-5-fully-retracting-an-already-shipped-feature)
   - [Workflow 6: Changing or Retracting Project Principles](#workflow-6-changing-or-retracting-project-principles)
   - [Common Pitfalls & Troubleshooting](#common-pitfalls--troubleshooting)

---

## 1. Introduction & Core Concepts

### What Is Spec-Driven Development (SDD)?

**Spec Kit** implements **Spec-Driven Development (SDD)** — an engineering workflow where **written specifications, architecture plans, and verifiable task lists are the primary source of truth**, and application code is generated from them rather than improvised directly from ad-hoc chat prompts.

SDD separates work into four distinct concerns:

1. **Governance (`constitution.md`)** — Permanent project-wide principles, architectural boundaries, and quality bars that every feature must obey.
2. **Intent (`spec.md`)** — *What* users need and *why*, written in technology-agnostic business language with prioritized, independently testable user stories.
3. **Design (`plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`)** — *How* the system will fulfill the spec technically, resolving unknowns before coding starts.
4. **Execution & Verification (`tasks.md`, `checklists/`, `/speckit-implement`, `/speckit-converge`)** — Concrete, file-scoped tasks executed phase-by-phase and audited against the codebase until zero gaps remain.

### How This Repository Is Configured

Inspecting `.specify/init-options.json` and `.specify/integration.json` shows the exact Spec Kit configuration initialized for this repository:

| Setting | Configured Value | What It Means |
| :--- | :--- | :--- |
| `speckit_version` | `1.3.2` | Core Spec Kit version installed |
| `integration` / `ai` | `agy` | Antigravity AI skills integration (`.agents/skills/speckit-*`) |
| `ai_skills` | `true` | Commands are exposed as agent skills (`SKILL.md` files) |
| `invoke_separator` | `-` | Commands use hyphens (e.g., `/speckit-specify`, not `/speckit.specify`) |
| `feature_numbering` | `sequential` | Features are numbered `001-<name>`, `002-<name>`, `003-<name>`, etc. |
| `script` | `ps` | Automation helper scripts are PowerShell (`.ps1`) under `.specify/scripts/powershell/` |
| `allow_symlinks` | `false` | Files are copied directly rather than symlinked |

### End-to-End Lifecycle

```mermaid
flowchart LR
    C["/speckit-constitution<br/>(Once per project, amend as needed)"] --> S["/speckit-specify<br/>(Create specs/NNN-name/spec.md)"]
    S --> CL["/speckit-clarify<br/>(Optional: resolve up to 5 ambiguities)"]
    CL --> P["/speckit-plan<br/>(plan.md + Phase 0/1 design docs)"]
    S --> P
    P --> CH["/speckit-checklist<br/>(Optional: domain requirements audit)"]
    CH --> T["/speckit-tasks<br/>(Generate phased tasks.md)"]
    P --> T
    T --> A["/speckit-analyze<br/>(Optional: read-only cross-artifact audit)"]
    A --> I["/speckit-implement<br/>(Write code & check off tasks)"]
    T --> I
    I --> CV["/speckit-converge<br/>(Audit code vs. spec/plan/tasks)"]
    CV -- "Gaps found<br/>(appends Phase N: Convergence)" --> I
    CV -- "Zero gaps<br/>(Converged)" --> PR["Review / Merge PR"]
```

---

## 2. Quick Reference: All 9 Spec Kit Commands

All commands below use the hyphen separator (`-`) configured in `.specify/integration.json`.

| Command | Stage | Purpose | Prerequisites | Primary Output(s) | Writes App Code? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/speckit-constitution` | Project Setup | Create or amend project-wide engineering principles and governance rules | `.specify/` initialized | `.specify/memory/constitution.md` | No (strict scope guard) |
| `/speckit-specify` | 1. Specify | Turn a natural-language feature idea into a structured, tech-agnostic spec and quality checklist | `.specify/` initialized | `specs/NNN-name/spec.md`, `checklists/requirements.md`, `.specify/feature.json` | No |
| `/speckit-clarify` | 2. Clarify | Ask up to 5 targeted questions (one at a time) to eliminate high-impact spec ambiguities | Active `spec.md` | Updates `spec.md` (`## Clarifications` + affected sections) & re-validates `checklists/requirements.md` | No |
| `/speckit-plan` | 3. Plan | Design technical architecture, resolve technical unknowns, define data model, contracts, and validation guide | Active `spec.md` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` | No |
| `/speckit-checklist` | 3.5 Quality Gate | Generate custom "unit tests for English" to audit requirements quality in a domain (UX, security, API, etc.) | Active `spec.md` & `plan.md` | `specs/NNN-name/checklists/<domain>.md` | No |
| `/speckit-tasks` | 4. Tasks | Break design docs into dependency-ordered, user-story-grouped tasks with exact file paths | Active `spec.md` & `plan.md` | `specs/NNN-name/tasks.md` | No |
| `/speckit-analyze` | 4.5 Audit | Strictly read-only consistency, coverage, duplication, and constitution check across spec, plan, and tasks | `spec.md`, `plan.md`, `tasks.md` | In-chat Specification Analysis Report | No (read-only) |
| `/speckit-implement` | 5. Build | Execute `tasks.md` phase-by-phase, honoring checklist gates, ignore files, dependencies, and TDD order | `plan.md`, `tasks.md` | Application source code, tests, ignore files, `[X]` marks in `tasks.md` | **Yes** |
| `/speckit-converge` | 6. Verify | Audit actual codebase against `spec.md`, `plan.md`, `tasks.md`, and `constitution.md`; append remaining work | `spec.md`, `plan.md`, `tasks.md` (after implement) | Appends `## Phase N: Convergence` tasks to `tasks.md` (or no-op if converged) | No (append-only to `tasks.md`) |

---

## 3. Complete Folder & File Reference

### Repository Map

Below is the complete layout of Spec Kit files — both the files already initialized in this repository and the runtime/optional paths created during active development:

```text
christophercomillas.github.io/
├── .agents/                                   # AI agent integrations
│   └── skills/                                # Antigravity skill definitions
│       ├── speckit-analyze/SKILL.md           # /speckit-analyze instruction prompt
│       ├── speckit-checklist/SKILL.md         # /speckit-checklist instruction prompt
│       ├── speckit-clarify/SKILL.md           # /speckit-clarify instruction prompt
│       ├── speckit-constitution/SKILL.md      # /speckit-constitution instruction prompt
│       ├── speckit-converge/SKILL.md          # /speckit-converge instruction prompt
│       ├── speckit-implement/SKILL.md         # /speckit-implement instruction prompt
│       ├── speckit-plan/SKILL.md              # /speckit-plan instruction prompt
│       ├── speckit-specify/SKILL.md           # /speckit-specify instruction prompt
│       └── speckit-tasks/SKILL.md             # /speckit-tasks instruction prompt
│
├── .specify/                                  # Spec Kit core infrastructure & state
│   ├── .gitignore                             # Ignores machine-local state (e.g., feature.json)
│   ├── init-options.json                      # Options chosen during `specify init`
│   ├── integration.json                       # Active integration & command separator settings
│   ├── feature.json                           # [RUNTIME, GITIGNORED] Active feature pointer
│   ├── integrations/                          # Installed package manifests & SHA-256 checksums
│   │   ├── agy.manifest.json                  # Manifest for .agents/skills/speckit-* files
│   │   └── speckit.manifest.json              # Manifest for core .specify/ scripts & templates
│   ├── memory/                                # Persistent project-level governance
│   │   ├── constitution.md                    # Active project constitution (YOUR rules)
│   │   └── .constitution-template.json        # Checksum/source of template that seeded constitution.md
│   ├── scripts/                               # Helper scripts invoked by agent skills
│   │   └── powershell/
│   │       ├── check-prerequisites.ps1        # Unified path resolver & artifact validator
│   │       ├── common.ps1                     # Shared PowerShell library & template composition engine
│   │       ├── create-new-feature.ps1         # Scaffolds numbered/timestamped feature directories
│   │       ├── resolve-template.ps1           # Resolves templates through the 4-tier override stack
│   │       ├── setup-plan.ps1                 # Initializes plan.md for the active feature
│   │       └── setup-tasks.ps1                # Validates prerequisites & prepares tasks template
│   ├── templates/                             # Core Markdown templates for SDD artifacts
│   │   ├── checklist-template.md              # Scaffold for custom requirements checklists
│   │   ├── constitution-template.md           # Scaffold for project constitution
│   │   ├── plan-template.md                   # Scaffold for technical implementation plans
│   │   ├── spec-template.md                   # Scaffold for feature specifications
│   │   ├── tasks-template.md                  # Scaffold for phased implementation task lists
│   │   └── overrides/                         # [OPTIONAL] Project-specific template overrides
│   ├── workflows/                             # Multi-step SDD workflow definitions
│   │   ├── workflow-registry.json             # Catalog of installed workflows
│   │   └── speckit/
│   │       └── workflow.yml                   # Bundled "Full SDD Cycle" workflow with review gates
│   ├── presets/                               # [OPTIONAL] Reusable composable template/command packs
│   ├── extensions/                            # [OPTIONAL] Installed Spec Kit extensions
│   └── extensions.yml                         # [OPTIONAL] Lifecycle hook bindings (before_*/after_*)
│
├── specs/                                     # [RUNTIME] Created automatically on first /speckit-specify
│   └── 001-<feature-short-name>/              # One directory per feature
│       ├── spec.md                            # Feature specification (WHAT & WHY)
│       ├── plan.md                            # Technical implementation plan (HOW)
│       ├── research.md                        # Phase 0 technical decisions & rationale
│       ├── data-model.md                      # Phase 1 entities, fields, validation, states
│       ├── quickstart.md                      # Phase 1 runnable end-to-end validation guide
│       ├── contracts/                         # Phase 1 interface contracts (API, CLI, UI, schemas)
│       ├── tasks.md                           # Phased, user-story-grouped implementation checklist
│       └── checklists/                        # Requirements quality review artifacts
│           ├── requirements.md                # Built-in spec quality checklist (auto-maintained)
│           └── <domain>.md                    # Custom reviewer-owned checklists (e.g., ux.md, security.md)
│
└── docs/
    └── spec-kit/
        └── README.md                          # This guide
```

---

### `.agents/skills/` — AI Agent Skills

- **`.agents/` and `.agents/skills/`**
  - **What it is**: The skill discovery root used by the Antigravity (`agy`) integration.
  - **Why it exists**: Antigravity automatically discovers each subdirectory containing a `SKILL.md` file and exposes it as a slash-invocable agent workflow (`/speckit-<name>`). Each `SKILL.md` contains YAML frontmatter (name, description, compatibility) plus strict execution instructions, pre/post extension hook checks, and completion criteria.

| File | What It Is | Why It Exists / What It Enforces |
| :--- | :--- | :--- |
| `.agents/skills/speckit-constitution/SKILL.md` | Skill for `/speckit-constitution` | Governs creation and semantic-versioned amendments of `.specify/memory/constitution.md`. Enforces a strict **Scope Guard** preventing the agent from writing application code during governance updates, and emits a temporary HTML Sync Impact Report for review. |
| `.agents/skills/speckit-specify/SKILL.md` | Skill for `/speckit-specify` | Converts a user feature description into a numbered directory under `specs/`, scaffolds and populates `spec.md` using `resolve-template.ps1`, writes `.specify/feature.json`, creates `checklists/requirements.md`, and runs up to 3 self-validation loops (capping `[NEEDS CLARIFICATION]` markers at 3). Enforces **WHAT/WHY only — no tech stack**. |
| `.agents/skills/speckit-clarify/SKILL.md` | Skill for `/speckit-clarify` | Scans `spec.md` across a 10-category ambiguity taxonomy (scope, data model, UX, NFRs, integrations, edge cases, constraints, terminology, completion signals, placeholders). Asks **at most 5 questions, one at a time**, updates `spec.md` atomically after each answer, and automatically re-validates `checklists/requirements.md`. |
| `.agents/skills/speckit-plan/SKILL.md` | Skill for `/speckit-plan` | Runs `setup-plan.ps1`, fills Technical Context, checks Constitution gates (failing on unjustified violations), runs **Phase 0** (`research.md` to resolve unknowns) and **Phase 1** (`data-model.md`, `contracts/`, `quickstart.md`), then re-checks the Constitution post-design. |
| `.agents/skills/speckit-checklist/SKILL.md` | Skill for `/speckit-checklist` | Generates domain-specific checklists (`checklists/<domain>.md`) that act as **"unit tests for English"** — testing whether requirements are complete, clear, consistent, and measurable (explicitly prohibiting implementation/QA test items). Leaves all generated items unchecked (`[ ]`) because checkbox state is reviewer-owned. |
| `.agents/skills/speckit-tasks/SKILL.md` | Skill for `/speckit-tasks` | Runs `setup-tasks.ps1`, reads `spec.md`, `plan.md`, and any optional Phase 0/1 docs, and writes `tasks.md` organized by phase (Setup → Foundational → User Stories P1/P2/P3... → Polish). Enforces the strict `- [ ] T### [P?] [US#?] Description with file path` format. |
| `.agents/skills/speckit-analyze/SKILL.md` | Skill for `/speckit-analyze` | Performs a **strictly read-only** audit across `spec.md`, `plan.md`, `tasks.md`, and `constitution.md` looking for duplication, ambiguity, underspecification, constitution violations (`CRITICAL`), coverage gaps, and cross-file inconsistencies. Never modifies files. |
| `.agents/skills/speckit-implement/SKILL.md` | Skill for `/speckit-implement` | Runs `check-prerequisites.ps1`, scans `checklists/` as a **read-only gate** (pausing to ask permission if any checklist item is unchecked), verifies/creates project ignore files (`.gitignore`, `.dockerignore`, etc.), executes `tasks.md` phase-by-phase respecting dependencies and `[P]` parallelism, and marks finished tasks `[X]`. |
| `.agents/skills/speckit-converge/SKILL.md` | Skill for `/speckit-converge` | Audits the **actual codebase** against `spec.md`, `plan.md`, `tasks.md`, and `constitution.md` (ignoring checkbox claims — verifying real code). Classifies gaps as `missing`, `partial`, `contradicts`, or `unrequested`, and **append-only** adds a new `## Phase N: Convergence` section to `tasks.md` (or leaves `tasks.md` untouched if converged). Never writes application code. |

---

### `.specify/` — Root & Configuration Files

- **`.specify/`**
  - **What it is**: The primary marker directory for a Spec Kit project. All helper scripts locate the repository root by walking upward until they find `.specify/`.
  - **Why it exists**: Keeps all Spec Kit configuration, memory, scripts, templates, and workflows self-contained so it works even inside monorepo subdirectories without colliding with parent Git repositories.

- **`.specify/.gitignore`**
  - **What it is**: A scoped Git ignore file specifically for files inside `.specify/`.
  - **Why it exists**: Keeps machine-local, per-checkout state out of version control while allowing shared Spec Kit configuration to be committed. Specifically ignores:
    - `feature.json` (changes every time a developer switches active features)
    - `extensions/*/local-config.yml` (per-machine extension overrides)
    - `integrations/packages/` and `integrations/packages.json` (local executable adapter packages and provenance)
  - **Safe to edit?**: Yes — Spec Kit preserves manual edits on refresh.

- **`.specify/init-options.json`**
  - **What it is**: JSON record of the options passed when `specify init` initialized this repository (`ai`, `ai_skills`, `allow_symlinks`, `feature_numbering`, `here`, `integration`, `script`, `speckit_version`).
  - **Why it exists**: Skills and scripts read this file at runtime — for example, `/speckit-specify` checks `feature_numbering` (`"sequential"` vs. `"timestamp"`) here to decide whether new folders are named `001-feature` or `20261129-140000-feature`.

- **`.specify/integration.json`**
  - **What it is**: Integration state schema (`version`, `installed_integrations`, `integration_settings`, `integration`, `default_integration`).
  - **Why it exists**: Tells Spec Kit which AI integration is active (`agy`), which script flavor it uses (`ps`), and which command separator (`invoke_separator: "-"`) to use when formatting slash commands like `/speckit-plan`.

---

### `.specify/integrations/` — Integrity & Provenance Manifests

- **`.specify/integrations/agy.manifest.json`**
  - **What it is**: Installation manifest recording the timestamp, version (`1.3.2`), and SHA-256 checksum of every `.agents/skills/speckit-*/SKILL.md` file installed by the `agy` integration.
  - **Why it exists**: Lets the Specify CLI detect local modifications, cleanly upgrade skill prompts, or cleanly uninstall the `agy` integration without deleting user-authored files.

- **`.specify/integrations/speckit.manifest.json`**
  - **What it is**: Installation manifest recording the version and SHA-256 checksums of all core `.specify/` files (the 6 PowerShell scripts, the 5 core templates, and `.specify/.gitignore`).
  - **Why it exists**: Enables safe core Spec Kit upgrades and integrity checks across shared infrastructure files.

---

### `.specify/memory/` — Project Governance Memory

- **`.specify/memory/constitution.md`**
  - **What it is**: The **living project constitution** — currently initialized with placeholder tokens (`[PROJECT_NAME]`, `[PRINCIPLE_1_NAME]`, etc.) ready to be populated via `/speckit-constitution`.
  - **Why it exists**: Serves as the **non-negotiable architectural and engineering authority** for the entire repository. Every major Spec Kit command (`specify`, `clarify`, `plan`, `checklist`, `tasks`, `analyze`, `implement`, `converge`) loads this file at runtime. Violations of `MUST` principles are flagged as `CRITICAL` blockers.

- **`.specify/memory/.constitution-template.json`**
  - **What it is**: Metadata file storing `{ "sha256": "...", "source": "core" }` for the template used to seed `constitution.md`.
  - **Why it exists**: Helps Spec Kit distinguish an untouched starter template from an authored project constitution and track template provenance during upgrades.

---

### `.specify/scripts/powershell/` — Automation & Resolution Scripts

> **Note on PowerShell (`pwsh`)**: Because this repository was initialized with `"script": "ps"`, every skill invokes `.specify/scripts/powershell/*.ps1`. On Windows these run with PowerShell; on Linux or macOS, **PowerShell 7+ (`pwsh`)** must be installed so the scripts can execute.

| File | What It Is | Why It Exists / Key Capabilities |
| :--- | :--- | :--- |
| `common.ps1` | Shared PowerShell utility library sourced (`. "$PSScriptRoot/common.ps1"`) by all other scripts | Provides core helpers: `Find-SpecifyRoot` / `Get-RepoRoot` (honors `SPECIFY_INIT_DIR`), `Get-FeaturePathsEnv` (resolves active feature via `SPECIFY_FEATURE_DIRECTORY` or `.specify/feature.json`), `Save-FeatureJson` (respects `-NoPersist` / `SPECIFY_FEATURE_NO_PERSIST`), `Format-SpecKitCommand`, and `Resolve-Template` / `Resolve-TemplateContent` (the 4-tier template composition engine supporting `replace`, `prepend`, `append`, and `wrap` strategies). |
| `create-new-feature.ps1` | Feature directory scaffolding script | Computes the next sequential (`001`, `002`, …) or timestamp (`YYYYMMDD-HHMMSS`) prefix, cleans/filters stop words to build a concise name, enforces GitHub's 244-byte branch-name limit, creates `specs/<branchName>/spec.md` from the resolved `spec-template`, and updates `.specify/feature.json`. Supports `-Json`, `-DryRun`, `-AllowExistingBranch`, `-ShortName`, `-Number`, and `-Timestamp`. |
| `setup-plan.ps1` | Plan phase bootstrapper (called by `/speckit-plan`) | Resolves the active feature directory via `Get-FeaturePathsEnv`, ensures the directory exists, copies the composed `plan-template` to `plan.md` (skipping if `plan.md` already exists so existing work isn't overwritten), and outputs `FEATURE_SPEC`, `IMPL_PLAN`, `FEATURE_DIR`, and `BRANCH` in text or `-Json`. |
| `setup-tasks.ps1` | Task phase bootstrapper (called by `/speckit-tasks`) | Verifies that both `spec.md` and `plan.md` exist in the active feature directory, scans for optional Phase 0/1 design docs (`research.md`, `data-model.md`, `contracts/`, `quickstart.md`), resolves `tasks-template` through the override stack, and returns everything as JSON. |
| `check-prerequisites.ps1` | Consolidated prerequisite validator (called by `clarify`, `checklist`, `analyze`, `implement`, `converge`) | Unified gatekeeper supporting `-PathsOnly` (pure read-only path lookup without mutating `feature.json`), `-RequireSpec`, `-RequireTasks`, `-IncludeTasks`, `-Template <name>`, and `-Json`. Fails fast with actionable error messages telling you which `/speckit-*` command to run first. |
| `resolve-template.ps1` | Standalone template resolution CLI (called by `constitution`, `specify`, etc.) | Takes a `<template-name>` (e.g., `constitution-template`, `spec-template`) and runs `Resolve-TemplateContent` to output the fully composed template in raw text or `-Json`. |

---

### `.specify/templates/` — Core Document Scaffolds

These 5 files define the canonical structure of Spec Kit documents. **Do not edit these core files directly** if you plan to upgrade Spec Kit; instead, place custom versions in `.specify/templates/overrides/`.

| File | What It Is | Why It Exists / Sections Included |
| :--- | :--- | :--- |
| `constitution-template.md` | Governance template | Defines Core Principles (`I`–`V+`), optional constraint/workflow sections, Governance amendment rules, and semantic versioning footer (`Version | Ratified | Last Amended`). |
| `spec-template.md` | Feature specification template | Structures User Scenarios & Testing (prioritized `P1`/`P2`/`P3` stories with `Independent Test` and `Given/When/Then` Acceptance Scenarios), Edge Cases, Functional Requirements (`FR-###`), Key Entities, technology-agnostic Success Criteria (`SC-###`), and Assumptions. |
| `plan-template.md` | Implementation plan template | Captures Summary, Technical Context (language, dependencies, storage, testing, target platform, performance/scale constraints), Constitution Check gates, Feature Documentation & Source Code directory layouts, and Complexity Tracking (justifying any justified constitution deviations). |
| `tasks-template.md` | Task breakdown template | Enforces phased execution (Phase 1 Setup → Phase 2 Foundational blocking prerequisites → Phase 3+ User Story phases starting with `P1 MVP` → Final Polish), strict `- [ ] T### [P] [US#]` format, dependency graph, parallel execution examples, and incremental delivery strategy. |
| `checklist-template.md` | Requirements quality checklist template | Structures reviewer-owned `CHK###` items grouped by quality category, explicitly documenting that `[x]` means requirements quality was reviewed and approved (not that code is implemented). |

#### How the 4-Tier Template Resolution Stack Works

Whenever Spec Kit resolves a template (via `resolve-template.ps1` or `common.ps1`), it evaluates layers from **highest priority (1) to lowest (4)**:

1. **`.specify/templates/overrides/<name>.md`** — Project-level override (always `replace`; wins immediately).
2. **`.specify/presets/<preset-id>/templates/<name>.md`** — Installed presets (sorted by priority in `.specify/presets/.registry`; supports `replace`, `prepend`, `append`, and `wrap` composition via `preset.yml`).
3. **`.specify/extensions/<ext-id>/templates/<name>.md`** — Extension-provided templates (always `replace`).
4. **`.specify/templates/<name>.md`** — Core built-in templates (fallback base).

---

### `.specify/workflows/` — Orchestrated Workflow Definitions

- **`.specify/workflows/workflow-registry.json`**
  - **What it is**: Machine-readable registry of installed Spec Kit workflows (currently containing the bundled `speckit` workflow v`1.0.1`).
  - **Why it exists**: Allows workflow runners and CLI tools to discover available multi-step workflows and track their version and source.

- **`.specify/workflows/speckit/workflow.yml`**
  - **What it is**: The bundled **"Full SDD Cycle"** declarative workflow definition.
  - **Why it exists**: Encodes the canonical end-to-end execution pipeline with human review gates:
    `specify` → **`review-spec` gate (approve/reject)** → `plan` → **`review-plan` gate (approve/reject)** → `tasks` → `implement`.

---

### Runtime-Generated Folders & Files

These paths do **not** exist in a fresh repo — they are automatically created as you run Spec Kit commands:

| Path | Created By | What It Is & Why It Exists |
| :--- | :--- | :--- |
| `.specify/feature.json` | `/speckit-specify` or scripts | Machine-local, gitignored JSON file storing `{"feature_directory": "specs/001-..."}`. Tells all downstream commands (`clarify`, `plan`, `checklist`, `tasks`, `analyze`, `implement`, `converge`) which feature you are currently working on without relying on Git branch naming. |
| `specs/<NNN-feature-name>/` | `/speckit-specify` | Self-contained specification & design workspace for a single feature (e.g., `specs/001-portfolio-showcase/`). Committed to Git alongside the code it describes. |
| `specs/<NNN-feature-name>/spec.md` | `/speckit-specify` (updated by `/speckit-clarify`) | Single source of truth for *what* the feature must do and *how* success is measured. |
| `specs/<NNN-feature-name>/plan.md` | `/speckit-plan` | Concrete technical blueprint, stack choices, repository structure, and Constitution Check verification. |
| `specs/<NNN-feature-name>/research.md` | `/speckit-plan` (Phase 0) | Technical research log documenting **Decision**, **Rationale**, and **Alternatives considered** for every unknown or technology choice. |
| `specs/<NNN-feature-name>/data-model.md` | `/speckit-plan` (Phase 1) | Entities, fields, types, relationships, validation constraints, and state transitions. |
| `specs/<NNN-feature-name>/contracts/` | `/speckit-plan` (Phase 1) | External interface specifications (OpenAPI/REST endpoints, GraphQL schemas, CLI argument schemas, UI component contracts, file formats). Skipped for purely internal tooling. |
| `specs/<NNN-feature-name>/quickstart.md` | `/speckit-plan` (Phase 1) | Runnable end-to-end validation scenarios (prerequisites, setup/test commands, expected outcomes) used during Phase N polish/verification. |
| `specs/<NNN-feature-name>/tasks.md` | `/speckit-tasks` (updated by `/speckit-implement` & `/speckit-converge`) | Executable checklist of tasks grouped by phase and user story. Tasks are checked off `[X]` during implementation, and convergence appends `## Phase N: Convergence` at the bottom if gaps remain. |
| `specs/<NNN-feature-name>/checklists/requirements.md` | `/speckit-specify` (re-validated by `/speckit-clarify`) | Built-in spec quality checklist validating that `spec.md` is complete, unambiguous, measurable, and free of implementation leakage. |
| `specs/<NNN-feature-name>/checklists/<domain>.md` | `/speckit-checklist` | Custom reviewer-owned checklists (e.g., `ux.md`, `security.md`, `api.md`, `performance.md`). Unchecked `[ ]` items pause `/speckit-implement` until resolved or explicitly bypassed. |

---

### Optional Customization & Extension Points

You can add these inside `.specify/` when your project needs custom templates or automated pre/post hooks:

- **`.specify/templates/overrides/`**: Drop a custom `spec-template.md`, `plan-template.md`, `tasks-template.md`, `checklist-template.md`, or `constitution-template.md` here to override core templates safely across Spec Kit upgrades.
- **`.specify/presets/`**: Houses installed template/command presets (with a `.registry` file and per-preset `preset.yml` supporting `replace`, `prepend`, `append`, and `wrap` composition). Note: preset manifest composition uses Python 3 + `PyYAML`.
- **`.specify/extensions/` & `.specify/extensions.yml`**: Registers lifecycle hooks (`hooks.before_<command>` and `hooks.after_<command>`, such as `before_specify` for automatic Git branch creation or `after_implement` for automated commits). Every Spec Kit skill checks `.specify/extensions.yml` before and after running, distinguishing `optional: true` (prompted) vs. `optional: false` (executed automatically).

---

### Quick Ownership & Git Matrix

| Path | Who Edits It? | Commit to Git? |
| :--- | :--- | :--- |
| `.agents/skills/speckit-*/SKILL.md` | Managed by Spec Kit CLI | **Yes** (shared team workflows) |
| `.specify/init-options.json`, `integration.json`, `integrations/*.manifest.json` | Managed by Spec Kit CLI | **Yes** |
| `.specify/scripts/**`, `.specify/templates/*.md`, `.specify/workflows/**` | Managed by Spec Kit CLI (customize via `overrides/`) | **Yes** |
| `.specify/memory/constitution.md` | You + `/speckit-constitution` | **Yes** |
| `.specify/.gitignore` | Managed by Spec Kit (manual edits preserved) | **Yes** |
| `.specify/templates/overrides/**`, `.specify/extensions.yml` | You (optional) | **Yes** |
| `specs/<NNN-feature-name>/**` | You + Spec Kit commands | **Yes** (versioned alongside code) |
| `.specify/feature.json` | Auto-managed locally | **No** (gitignored) |
| `.specify/extensions/*/local-config.yml` | You (machine-local) | **No** (gitignored) |

---

## 4. Step-by-Step Guide: Implementing a Project with Spec Kit

### Step 0: Prerequisites & Environment Setup

1. **Initialize Git** (recommended before starting so every feature and phase can be cleanly committed or reverted):
   ```bash
   git init
   ```
2. **Verify PowerShell (`pwsh`) is available** (required because this repo uses `.specify/scripts/powershell/*.ps1`):
   ```bash
   pwsh --version
   ```
   *(If `pwsh` is not installed on Linux/macOS, either install PowerShell 7 or re-initialize Spec Kit with bash scripts via `specify init --script sh`.)*
3. **Commit the clean baseline** (`.agents/`, `.specify/`, and `docs/`) before creating your first feature so diffs stay clean.

---

### Step 1: Define Project Principles (`/speckit-constitution`)

Do this **once at the beginning of a project** (and amend whenever project-wide rules evolve).

```text
/speckit-constitution Build christophercomillas.github.io as a fast, accessible static portfolio site.
Principles:
1. Static-First & Zero-Backend: Site MUST deploy cleanly to GitHub Pages with no server runtime.
2. Performance Budget: Lighthouse Performance >= 95; avoid unnecessary JS frameworks or heavy bundles.
3. Accessibility (NON-NEGOTIABLE): WCAG 2.1 AA contrast, semantic HTML, full keyboard navigation.
4. Responsive Design: Must work seamlessly from 360px mobile to 1440px+ desktop.
5. Maintainable Content: Projects and posts stored in structured data/Markdown files for easy updates.
```

**What happens:**
- Resolves `constitution-template` via `resolve-template.ps1`.
- Populates `.specify/memory/constitution.md` with concrete declarative rules, ISO dates, and `Version: 1.0.0`.
- Inserts a temporary HTML **Sync Impact Report** comment at the top of `constitution.md`.
- **Action for you**: Review `.specify/memory/constitution.md`, delete the temporary `<!-- Sync Impact Report ... -->` HTML comment, and commit (`docs: ratify project constitution v1.0.0`).

---

### Step 2: Write the Feature Specification (`/speckit-specify`)

Describe **WHAT** you want to build and **WHY** — intentionally **leave out** programming languages, frameworks, libraries, and database schemas (those belong in `/speckit-plan`).

```text
/speckit-specify Create a portfolio homepage and filterable projects showcase where visitors can
quickly learn who I am, browse featured engineering projects by category or technology tag,
inspect project details (problem solved, architecture highlights, live demo and source links),
and reach my contact/social links within one click.
```

**What happens:**
1. Generates a concise 2–4 word short name (e.g., `portfolio-projects-showcase`).
2. Creates `specs/001-portfolio-projects-showcase/spec.md` using the next sequential number (`001`).
3. Writes `{"feature_directory": "specs/001-portfolio-projects-showcase"}` to `.specify/feature.json`.
4. Populates prioritized User Stories (`P1` MVP, `P2`, `P3`), Edge Cases, Functional Requirements (`FR-001`, …), Key Entities, Measurable Success Criteria (`SC-001`, …), and Assumptions.
5. Creates `specs/001-.../checklists/requirements.md` and self-validates the spec (up to 3 passes).
6. If any critical ambiguities exist (max 3 `[NEEDS CLARIFICATION]` markers), presents option tables (`A`/`B`/`C`/`Custom`) and updates the spec once you reply.

---

### Step 3: Resolve Ambiguities (`/speckit-clarify`)

**Strongly recommended before `/speckit-plan`** to eliminate hidden assumptions that cause expensive mid-implementation rework.

```text
/speckit-clarify
```
*(You can also pass focus hints, e.g., `/speckit-clarify focus on project filtering behavior and mobile navigation`.)*

**What happens:**
- Scans `spec.md` across 10 requirement categories and asks **up to 5 high-impact questions, one at a time**, with a recommended default for each.
- You can reply with an option letter (`A`), `yes`/`recommended`, a short phrase (`<= 5 words`), or `done` to stop early.
- After each answer, immediately writes the Q&A to `## Clarifications -> ### Session YYYY-MM-DD`, updates the relevant spec sections (removing contradictory phrasing), and re-validates `checklists/requirements.md`.

---

### Step 4: Create the Technical Plan (`/speckit-plan`)

Now specify **HOW** you want to build it — tech stack, tooling, hosting, testing strategy, and architectural constraints.

```text
/speckit-plan Use Astro (static output) with TypeScript and Tailwind CSS, Markdown content collections
for projects, Vitest for unit tests and Playwright for basic e2e/a11y smoke checks, deployed via
GitHub Actions to GitHub Pages.
```

**What happens:**
1. Runs `setup-plan.ps1 -Json` to initialize `specs/001-.../plan.md`.
2. Loads `spec.md` and `.specify/memory/constitution.md`.
3. Fills **Technical Context** and evaluates the **Constitution Check** gate (halts if any principle is violated without justification).
4. **Phase 0**: Researches unknowns and writes `research.md` (Decision, Rationale, Alternatives considered).
5. **Phase 1**: Generates:
   - `data-model.md` (e.g., `Project` content collection schema, field constraints, tag taxonomy)
   - `contracts/` (e.g., JSON/frontmatter schemas, URL route contracts, UI component contracts)
   - `quickstart.md` (runnable setup, build, and end-to-end validation steps)
6. Re-evaluates the **Constitution Check** post-design.

**Action for you**: Review `plan.md`, `data-model.md`, and `contracts/`. This is the cheapest place to adjust architecture before writing code.

---

### Step 5: Validate Requirements Quality (`/speckit-checklist`) *(Optional)*

Use this for high-stakes domains (security, accessibility, UX, API contracts, data migration) where you want to double-check that your *requirements* don't have blind spots before coding.

```text
/speckit-checklist accessibility and responsive UX requirements
```

**What happens:**
- Asks up to 3 brief scoping questions, then generates `specs/001-.../checklists/ux.md` (or appends to an existing domain checklist).
- Every item tests **requirements quality** (e.g., *"Are keyboard focus-trap and skip-link requirements defined for the project filter controls? [Coverage, Gap]"*), **never** implementation verification.
- All items start unchecked (`- [ ]`). **You (the reviewer)** review each item, update `spec.md`/`plan.md` if you uncover a gap, and check items `[x]` once satisfied.

> **Important Gate Behavior**: `/speckit-implement` scans every file in `checklists/`. If *any* item remains `[ ]`, implementation pauses and asks whether you want to proceed anyway.

---

### Step 6: Generate Executable Tasks (`/speckit-tasks`)

Translate your approved spec and design artifacts into an ordered, file-specific task checklist:

```text
/speckit-tasks
```
*(Pass extra guidance if needed, e.g., `/speckit-tasks include TDD test tasks before implementation`.)*

**What happens:**
- Runs `setup-tasks.ps1 -Json` to confirm `spec.md` + `plan.md` exist and discover `research.md`, `data-model.md`, `contracts/`, and `quickstart.md`.
- Generates `specs/001-.../tasks.md` following a strict structure:
  - **Phase 1: Setup** — Project scaffolding, dependencies, linting/formatting.
  - **Phase 2: Foundational** — Blocking shared infrastructure required before *any* user story.
  - **Phase 3: User Story 1 (`P1`) 🎯 MVP** — Complete, independently testable vertical slice.
  - **Phase 4+: User Story 2 (`P2`), User Story 3 (`P3`)…** — Independent vertical slices.
  - **Final Phase: Polish & Cross-Cutting Concerns** — Performance, accessibility pass, docs, `quickstart.md` validation.
- Every task line follows: `- [ ] T012 [P] [US1] Create Project schema in src/content/config.ts`
  - `T###`: Sequential ID
  - `[P]`: Safe to run in parallel (touches different files, no blocking dependency)
  - `[US#]`: Traceability back to the User Story in `spec.md`

---

### Step 7: Pre-Implementation Audit (`/speckit-analyze`) *(Recommended)*

Before writing any code, run a read-only sanity check across all artifacts:

```text
/speckit-analyze
```

**What happens:**
- Checks `spec.md`, `plan.md`, `tasks.md`, and `constitution.md` for:
  - **Constitution violations** (`CRITICAL`)
  - **Coverage gaps** (requirements with zero tasks, or orphan tasks not tied to any requirement)
  - **Inconsistencies** (terminology drift, entities in `plan.md` missing from `spec.md`, task ordering bugs)
  - **Ambiguities & duplications** (vague words like "fast"/"intuitive", leftover `TODO`s)
- Outputs a compact **Specification Analysis Report** with severity ratings (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) and coverage percentage.
- **Does not modify any files.** Fix any `CRITICAL` or `HIGH` issues before moving to Step 8.

---

### Step 8: Execute Implementation (`/speckit-implement`)

Now let Spec Kit build the feature according to `tasks.md`:

```text
/speckit-implement
```
*(Tip: For large features, you can deliver incrementally — e.g., `/speckit-implement Execute Phase 1, Phase 2, and Phase 3 (User Story 1 MVP) only, then stop for validation`.)*

**What happens:**
1. Validates prerequisites (`plan.md`, `tasks.md`) via `check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks`.
2. Checks all files in `specs/001-.../checklists/` (pauses for confirmation if any item is unchecked).
3. Verifies or creates project ignore files (`.gitignore`, `.dockerignore`, `.eslintignore`, etc.) matching the tech stack in `plan.md`.
4. Executes tasks phase-by-phase, respecting dependencies, running tests before code when TDD tasks exist, and marking each completed task `- [X]` in `tasks.md`.
5. Validates the finished build against `spec.md`, `plan.md`, and test suites.

---

### Step 9: Verify & Close Gaps (`/speckit-converge`)

Never rely solely on `[X]` checkboxes — run `/speckit-converge` to verify the **actual codebase** against the specification, plan, and constitution:

```text
/speckit-converge
```

**What happens:**
- Inspects real source files referenced by `plan.md` and `tasks.md` and checks every `FR-###`, `SC-###`, Acceptance Scenario, Plan decision, and Constitution `MUST` rule.
- Categorizes any discrepancy into 4 gap types:
  - `missing` — Required behavior is not in the code.
  - `partial` — Implemented, but misses edge cases, constraints, or acceptance criteria.
  - `contradicts` — Code conflicts with the spec, plan, or constitution.
  - `unrequested` — Extra code exists that wasn't asked for (flagged to review, justify, or remove).
- **If gaps exist**: Appends a new `## Phase N: Convergence` section at the bottom of `tasks.md` (strictly append-only — never rewrites prior tasks or edits app code). You then run `/speckit-implement` to resolve those appended tasks, and re-run `/speckit-converge`.
- **If zero gaps exist**: Leaves `tasks.md` byte-for-byte unchanged and reports **`✅ Converged`**, signaling you are ready to review and merge your PR.

---

### Managing Multiple Features & Switching Active Context

Real projects consist of many features built over time (`001-...`, `002-...`, `003-...`). Here is how Spec Kit tracks which feature is active:

1. **Creating the next feature**: Running `/speckit-specify <next feature>` automatically scans `specs/`, increments the prefix (`002-...`), scaffolds the new folder, and updates `.specify/feature.json`.
2. **Switching back to an earlier feature**:
   - **Persistent switch (for your local session)**: Update `.specify/feature.json`:
     ```json
     {"feature_directory":"specs/001-portfolio-projects-showcase"}
     ```
   - **One-off / CI / multi-agent override**: Set the `SPECIFY_FEATURE_DIRECTORY` environment variable (takes precedence over `.specify/feature.json`):
     ```bash
     export SPECIFY_FEATURE_DIRECTORY="specs/001-portfolio-projects-showcase"
     ```
   - **Read-only override (preventing writes to `.specify/feature.json`)**: Set `SPECIFY_FEATURE_NO_PERSIST=1` when running parallel agents or CI checks.
   - **Monorepo / nested project root override**: Set `SPECIFY_INIT_DIR=/path/to/project` when invoking scripts from outside the project directory.

---

### End-to-End Worked Example

Building a complete feature in `christophercomillas.github.io` from start to finish:

```text
# 1. One-time project governance
/speckit-constitution Static GitHub Pages portfolio. Static-first, WCAG 2.1 AA accessibility, Lighthouse >= 95, clean Markdown-driven content.
# → Review .specify/memory/constitution.md, remove Sync Impact Report HTML comment, commit.

# 2. Specify Feature 001 (WHAT & WHY only)
/speckit-specify Portfolio homepage and filterable projects showcase with tag filtering, project detail pages, and social/contact links.
# → Creates specs/001-portfolio-projects-showcase/spec.md & checklists/requirements.md.

# 3. Clarify ambiguities
/speckit-clarify
# → Answer 2–5 targeted questions (e.g., multi-tag OR vs AND filtering, empty-state behavior).

# 4. Technical Plan (HOW)
/speckit-plan Astro static site, TypeScript, Tailwind CSS, Markdown content collections, Vitest + Playwright smoke tests.
# → Creates plan.md, research.md, data-model.md, contracts/, quickstart.md.

# 5. Optional domain requirements checklist
/speckit-checklist accessibility and keyboard navigation
# → Review specs/001-portfolio-projects-showcase/checklists/accessibility.md and mark [x] after verifying spec coverage.

# 6. Generate Tasks
/speckit-tasks
# → Creates specs/001-portfolio-projects-showcase/tasks.md (Phases 1–N).

# 7. Pre-implementation audit
/speckit-analyze
# → Confirm 0 CRITICAL issues and 100% requirement-to-task coverage.

# 8. Implement
/speckit-implement
# → Builds the site phase-by-phase and marks tasks [X].

# 9. Converge until clean
/speckit-converge
# → If gaps are appended to Phase N: Convergence, run /speckit-implement, then /speckit-converge again until "✅ Converged".
```

---

## 5. Handling Feature Changes, Pivots, and Retractions

Requirements inevitably change: stakeholders pivot, a sub-feature gets cut, or an already-shipped feature needs to be retired. **The golden rule of SDD applies to changes and retractions too: update the spec/plan first, then let Spec Kit drive the code changes** — never silently delete or hack code while leaving `spec.md` and `plan.md` claiming the old behavior still exists.

### Change & Retraction Decision Matrix

| Situation | Recommended Strategy | Spec Kit Commands Used |
| :--- | :--- | :--- |
| **Requirement tweak *before* coding starts** | Edit `spec.md` in place, refresh plan & tasks | Edit `spec.md` → `/speckit-clarify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-analyze` |
| **Scope change or pivot *mid-implementation*** | Update `spec.md` + `plan.md`, let `converge` compute the delta against current code | Edit `spec.md` & `plan.md` → `/speckit-analyze` → `/speckit-converge` → `/speckit-implement` |
| **Partial retraction** (cutting 1 user story or requirement from an active feature) | Remove/mark story retracted in `spec.md` & `plan.md`, clean checklists, let `converge` flag leftover `unrequested` code for removal | Edit `spec.md` & `plan.md` → clean `checklists/` → `/speckit-converge` → `/speckit-implement` |
| **Full retraction of an *unshipped* feature** (still on a feature branch / uncommitted) | Discard or revert git branch, archive or delete `specs/NNN-.../`, reset `.specify/feature.json` | Git revert/branch delete + update `spec.md` status (or delete folder) + update `.specify/feature.json` |
| **Full retraction of an *already-shipped* feature** (merged to `main` / live in production) | Create a **new dedicated removal feature** so removal, migrations, redirects, and regression tests are planned and auditable | `/speckit-specify` (`NNN-remove-<feature>`) → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement` → `/speckit-converge` + mark original spec `Retracted` |
| **Changing or removing a project-wide engineering rule** | Amend the constitution with semantic versioning, then audit active features | `/speckit-constitution` → `/speckit-analyze` / `/speckit-converge` on active features |

---

### Workflow 1: Changing Requirements Before Implementation

Use this when you have written `spec.md`, `plan.md`, or `tasks.md` — **but have not started `/speckit-implement` yet**.

1. **Ensure the right feature is active** in `.specify/feature.json` (or `SPECIFY_FEATURE_DIRECTORY`).
2. **Update `specs/NNN-feature/spec.md`**:
   - Modify affected User Stories, Acceptance Scenarios, Functional Requirements (`FR-###`), or Success Criteria (`SC-###`).
   - Add a short note in `## Clarifications` or `## Assumptions` if a decision changed (so future reviewers know why).
3. **Run `/speckit-clarify`** if the change introduces new edge cases or ambiguity (this also automatically re-validates `checklists/requirements.md`).
4. **Update technical design**:
   - If the change alters architecture, entities, or interfaces, re-run `/speckit-plan <what changed>` (or edit `plan.md`, `data-model.md`, `contracts/`, `research.md`, and `quickstart.md` directly).
5. **Regenerate `tasks.md`**:
   - Because implementation hasn't started, re-run `/speckit-tasks` to produce a clean, accurate task list aligned with the updated plan.
6. **Run `/speckit-analyze`** to confirm zero drift between the updated `spec.md`, `plan.md`, and `tasks.md` before running `/speckit-implement`.

---

### Workflow 2: Pivoting or Changing Scope Mid-Implementation

Use this when `/speckit-implement` has **already written code** and requirements change partway through.

> **Why not just overwrite `tasks.md`?** Overwriting `tasks.md` loses track of which tasks were already completed (`[X]`) and can cause duplicate work. Instead, use **`/speckit-converge`** — it compares the *updated* `spec.md` + `plan.md` against the *actual code on disk* and appends only the delta tasks needed.

1. **Pause implementation** and commit your current working state to Git (a clean checkpoint before pivoting).
2. **Update `spec.md`** to reflect the new requirements (replace obsolete requirements rather than leaving contradictory text).
3. **Update `plan.md`** (and `data-model.md`, `contracts/`, `research.md`, `quickstart.md` if affected) so technical design matches the updated spec.
4. **Update any custom checklists** in `checklists/` if requirements changed so reviewer gates stay accurate.
5. **Run `/speckit-analyze`** to confirm `spec.md` and `plan.md` are internally consistent and comply with `constitution.md`.
6. **Run `/speckit-converge`**:
   - `/speckit-converge` inspects the current codebase against the updated `spec.md` and `plan.md`.
   - Old code that violates the new spec is flagged as **`contradicts`**.
   - Old code no longer backed by any requirement is flagged as **`unrequested`**.
   - New requirements not yet built are flagged as **`missing`** or **`partial`**.
   - All remediation work is appended under a new `## Phase N: Convergence` section at the end of `tasks.md`.
7. **Run `/speckit-implement`** to execute the appended convergence tasks (updating code, removing obsolete code, updating tests).
8. **Re-run `/speckit-converge`** until it reports `✅ Converged`.

---

### Workflow 3: Partially Retracting a User Story or Requirement

Example: Your `001-portfolio-projects-showcase` feature originally had `User Story 3 (P3): Visitor Comments on Projects`, and you decide to drop comments while keeping the rest of the feature.

1. **Update `specs/001-.../spec.md`**:
   - Remove the retracted User Story / `FR-###` items (or, if you want an explicit audit trail, remove them from active sections and add a brief `## Retracted Scope` note explaining what was removed and why — do **not** leave active `MUST` requirements for retracted features, or `/speckit-converge` will try to rebuild them!).
2. **Update `plan.md`, `data-model.md`, `contracts/`, and `quickstart.md`**:
   - Remove the retracted entity (`Comment`), its API/UI contracts, and its validation scenarios so design docs don't contradict `spec.md`.
3. **Clean up `checklists/`**:
   - Remove or update checklist items in `checklists/requirements.md` and custom `checklists/<domain>.md` that applied only to the retracted story. Leaving unchecked `[ ]` items for deleted scope will block `/speckit-implement`.
4. **If code for the retracted story was *not* yet written**:
   - Mark those untouched tasks in `tasks.md` as removed/strikethrough or regenerate `tasks.md` with `/speckit-tasks`, then run `/speckit-analyze`.
5. **If code for the retracted story *was* already written**:
   - Run **`/speckit-converge`**. It will detect the leftover comment components, routes, models, and tests as **`unrequested`** (or **`contradicts`**) and append explicit cleanup/removal tasks under `## Phase N: Convergence` in `tasks.md`.
   - Review the appended removal tasks to confirm nothing shared is accidentally deleted.
   - Run **`/speckit-implement`** to cleanly remove the dead code, unused dependencies, and obsolete tests.
   - Run **`/speckit-converge`** again to verify the codebase is clean and all remaining stories still pass tests.

---

### Workflow 4: Fully Retracting an Unshipped Feature

Use this when a feature is **still in progress on a local/feature branch** and has never been merged to `main` or released to users.

1. **Revert or discard the code changes via Git**:
   - If working on a dedicated feature branch: switch back to `main` (`git checkout main`) and delete the unmerged branch (`git branch -D <feature-branch>`), or keep it archived as a tag if you may revisit it later.
   - If commits were made on a shared branch: revert them cleanly with `git revert <commit-range>` rather than rewriting history.
2. **Decide whether to Archive or Delete `specs/NNN-<feature>/`**:
   - **Option A — Archive (Recommended for team visibility)**: Keep `specs/NNN-<feature>/spec.md`, change `**Status**: Draft` (or `In Progress`) to `**Status**: Retracted`, and add a short `## Retraction Reason` note at the top explaining why it was abandoned. Keeping the directory also prevents future features from reusing the number `NNN`, preserving unambiguous references in PRs and issues.
   - **Option B — Delete (Clean slate for personal/early spikes)**: Delete `specs/NNN-<feature>/` completely. Note that `create-new-feature.ps1` auto-numbers based on the highest remaining number in `specs/`, so deleting the latest feature folder allows its number to be reused.
3. **Reset `.specify/feature.json`**:
   - Delete `.specify/feature.json` (if no other feature is active) or update `feature_directory` to point to the feature you are switching to next. Otherwise, the next `/speckit-plan` or `/speckit-implement` command will fail trying to read the retracted feature directory.

---

### Workflow 5: Fully Retracting an Already-Shipped Feature

When a feature is **already merged into `main` or live in production**, simply deleting files or running `git revert` is often unsafe — later features may depend on shared modules, users may have bookmarked URLs or stored data, and CI/tests may reference the feature.

**Best Practice: Treat the removal of a shipped feature as a first-class Spec Kit feature.**

1. **Create a dedicated removal spec with `/speckit-specify`**:
   ```text
   /speckit-specify Retire and remove the legacy blog comments feature (originally 002-blog-comments):
   remove comment UI and submission endpoints, archive existing comment data safely, return clean 410/404
   responses for deprecated comment routes, and ensure zero broken links or regressions on blog posts.
   ```
   This creates `specs/005-remove-blog-comments/spec.md` with clear acceptance criteria and edge cases (e.g., broken links, data export, clean build).
2. **Plan the safe teardown with `/speckit-plan`**:
   - Identify every file, dependency, schema, route, CI step, and test to remove or update.
   - Document any data migration, redirect, or rollback strategy in `plan.md` and `research.md`.
   - Define post-removal verification checks in `quickstart.md`.
3. **Generate removal & regression tasks with `/speckit-tasks`** and audit with `/speckit-analyze`.
4. **Execute the teardown with `/speckit-implement`** (removes code, uninstalls unused packages, updates docs/tests, runs full test suite & build).
5. **Verify completeness with `/speckit-converge`** until `✅ Converged` (ensuring no orphaned files, dead imports, or broken tests remain).
6. **Cross-reference the original spec for auditability**:
   - Open the original `specs/002-blog-comments/spec.md` and update its header:
     ```markdown
     **Status**: Retracted (removed by `specs/005-remove-blog-comments`)
     ```
   - Do **not** delete `specs/002-blog-comments/` — keeping both specs gives future contributors a complete history of why the feature existed and how it was safely retired.

---

### Workflow 6: Changing or Retracting Project Principles

When a project-wide architectural rule or constraint changes (for example, switching from "Zero-Backend" to allowing serverless API routes, or dropping an obsolete constraint):

1. **Run `/speckit-constitution`** describing the principle to modify, add, or remove:
   ```text
   /speckit-constitution Remove Principle I (Zero-Backend) and replace it with "Static-First with Optional Edge Functions" so contact forms can use lightweight serverless handlers.
   ```
2. **Verify semantic versioning**:
   - **MAJOR (`X.0.0`)** — Removing or redefining a principle in a backward-incompatible way.
   - **MINOR (`x.Y.0`)** — Adding a new principle or materially expanding guidance.
   - **PATCH (`x.y.Z`)** — Wording clarifications or typo fixes.
3. **Review and remove the temporary `Sync Impact Report`** HTML comment at the top of `.specify/memory/constitution.md` before committing.
4. **Audit active features**:
   - Run `/speckit-analyze` on any in-flight feature specs/plans to catch new `CRITICAL` constitution conflicts.
   - Run `/speckit-converge` on recently implemented features if a stricter `MUST` principle was added and needs remediation tasks.

---

### Common Pitfalls & Troubleshooting

| Symptom / Error | Root Cause | How to Fix |
| :--- | :--- | :--- |
| `ERROR: Feature directory not found. Set SPECIFY_FEATURE_DIRECTORY or run the specify command...` | `.specify/feature.json` is missing (e.g., fresh clone, since `feature.json` is gitignored) or points to a deleted feature folder. | Create/update `.specify/feature.json` with `{"feature_directory":"specs/NNN-your-feature"}` or set `SPECIFY_FEATURE_DIRECTORY`. |
| Commands modify the **wrong** feature | `.specify/feature.json` still points to a previous feature. | Check `.specify/feature.json` (or run `.specify/scripts/powershell/check-prerequisites.ps1 -PathsOnly`) before running `plan`, `tasks`, `implement`, or `converge`. |
| `/speckit-implement` stops and asks `"Some checklists have unchecked items..."` | A custom checklist in `specs/NNN-.../checklists/` (or `requirements.md`) has `[ ]` items, possibly from retracted scope. | Review the unchecked items, remove items belonging to retracted requirements, mark verified items `[x]`, or explicitly confirm `"yes"` to override. |
| PowerShell script fails on Linux/macOS (`pwsh: command not found`) | Repo was initialized with `"script": "ps"` in `.specify/init-options.json`. | Install PowerShell 7 (`pwsh`) or re-initialize Spec Kit with `--script sh` if your team prefers Bash scripts. |
| Custom edits to `.specify/templates/*.md` get overwritten or flagged on Spec Kit upgrade | Core templates are tracked by `.specify/integrations/speckit.manifest.json`. | Move custom templates to `.specify/templates/overrides/<template-name>.md`, which always takes Priority 1 and survives upgrades. |
| `/speckit-converge` keeps re-adding tasks for a feature you retracted | The retracted requirement is still present as an active `FR-###`, User Story, or `plan.md` item. | Remove the retracted requirement from active sections of `spec.md` and `plan.md` (document it under `Retracted Scope` or mark the spec `Retracted`), then re-run `/speckit-converge`. |
| Temporary HTML comment left in `.specify/memory/constitution.md` | `/speckit-constitution` writes a temporary Sync Impact Report comment for human review. | Read the report to verify version bump and changes, then delete the `<!-- ... -->` comment block before committing. |
