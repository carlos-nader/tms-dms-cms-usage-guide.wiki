# Governance & Standards

This section provides direct access and concise explanations for all core governance documents and standards that define how the Falcon BMS TMS/DMS/CMS Usage Guide is developed and maintained.

---

## Project Briefing

- **[Project Briefing (briefing)](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/briefing.md)**
  - Outlines the project’s scope, content structure, LaTeX style guidelines, and layout standards.
  - Defines the overall vision, chapter organization, and quality expectations.

## Naming & Workflow

- **[WIP File Naming Convention (wip-naming.md)](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/wip-naming.md)**
  - Details the naming rules for all work-in-progress (WIP) files.
  - Explains the WIP file lifecycle: dev → review → final → approved → deprecated.
  - Includes visual workflow diagrams for file creation, review, and integration (see below).

```mermaid
flowchart LR
    DEV --> REVIEW
    REVIEW --> FINAL
    FINAL --> APPROVED
    DEV -.- DEPRECATED
    REVIEW -.- DEPRECATED
    FINAL -.- DEPRECATED
    APPROVED -.- DEPRECATED

    DEV[dev]
    REVIEW[review]
    FINAL[final]
    APPROVED[approved]
    DEPRECATED[deprecated]
```

### WIP Filename Generator

  - **[WIP Filename Generator (interactive tool)](https://carlos-nader.github.io/tms-dms-cms-usage-guide/WIP-Snapshot-Generator-v3.1.html)**
  - Use this tool to generate compliant WIP file names according to the project’s naming convention.

## Versioning

- **[Version System (version-system.md)](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/version-system.md)**
  - Describes the version numbering scheme for both pre-publication (0.x.x.x) and post-publication (x.y.z) releases.
  - Provides decision tables for when and how to bump versions.

```mermaid
flowchart TD
    MINOR --> PATCH
    PATCH --> SUBPATCH
    MINOR --> GUIDE
    PATCH --> STRUCTURE
    SUBPATCH --> REFINEMENT
    GUIDE --> SNAPSHOT
    STRUCTURE --> SNAPSHOT
    REFINEMENT --> SNAPSHOT
    SNAPSHOT --> ARCHIVE
    SNAPSHOT --> TAG

    MINOR[MINOR]
    PATCH[PATCH]
    SUBPATCH[SUBPATCH]
    GUIDE[New chapter]
    STRUCTURE[Structural change]
    REFINEMENT[Refinement]
    SNAPSHOT[Snapshot]
    ARCHIVE[Archive]
    TAG[Tag/Release]
```

## Project Tracking

- **[Project Tracking (project-tracking.md)](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/project-tracking.md)**
  - Logs development sessions, WIP file status, milestones, and current priorities.
  - Links to the auto-generated [Integrated Files Report](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/INTEGRATED-FILES.md) for a complete overview of tracked files, commits, issues, and milestones.

---

> _All contributors must read and follow these documents. They ensure consistency, transparency, and high quality throughout the project._