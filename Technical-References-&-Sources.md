# Technical References & Sources

This section provides quick access to all official documentation, training materials, and reference tables used in the development of the Falcon BMS TMS/DMS/CMS Usage Guide.

---

## Official Source Materials

- **Dash-34:**  
  [TO 1F-16CMAM-34-1-1 BMS (Avionics & Weapons Manual)](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/misc/fontes/TO%201F-16CMAM-34-1-1%20BMS.pdf)
- **Dash-1:**  
  Falcon BMS Simulator F-16C/D Flight Manual (not distributed in this repository)
- **Training Manual:**  
  Falcon BMS 4.38.1 Training Manual (not distributed in this repository)
- **Other:**  
  F-16 Combat Aircraft Fundamentals Handbook (MCH 11-F16 Vol 5)

## Additional Resources

- **[fig/](https://github.com/carlos-nader/tms-dms-cms-usage-guide/tree/main/fig)** — All images and figures used in the guide
- **[misc/fontes/](https://github.com/carlos-nader/tms-dms-cms-usage-guide/tree/main/misc/fontes)** — Source PDFs and reference documents

---

## Infrastructure Setup Charts

This section presents recommended diagrams for local infrastructure setup and workflow for contributors. For detailed step-by-step instructions, refer to the [SETUP.md](../SETUP.md) file in the repository.

Below are two visual guides to help understand the process and tool dependencies:

---

### 1. Setup Workflow Diagram

This flowchart illustrates the main steps required to prepare your local environment for contributing to the Falcon BMS TMS/DMS/CMS Usage Guide.

```mermaid
flowchart TD
    A[Start] --> OS
    OS --> Win[Windows]
    OS --> Mac[macOS]
    OS --> Linux[Linux]
    Win --> Git
    Mac --> Git
    Linux --> Git
    Git --> Latex
    Latex --> IDE
    IDE --> VSCode
    IDE --> TeXstudio
    VSCode --> Repo
    TeXstudio --> Repo
    Repo --> Build
    Build --> PythonCheck
    PythonCheck -- Yes --> Scripts
    PythonCheck -- No --> Ready
    Scripts --> Ready

    %% Node labels
    Git[Install Git]
    Latex[Install LaTeX]
    IDE[Choose IDE]
    VSCode[VS Code]
    TeXstudio[TeXstudio]
    Repo[Clone Repo]
    Build[Build PDF]
    PythonCheck{Python?}
    Scripts[Run Scripts]
    Ready[Ready to Contribute]
```

---

### 2. Tool Dependency Diagram

This diagram shows the relationship between the main tools used in the project and their roles in the workflow.

```mermaid
flowchart LR
    subgraph Tools
        Git
        Python
        LaTeX
        IDE[VS Code/TeXstudio]
    end
    subgraph Tasks
        Edit[Edit LaTeX]
        Build[Build PDF]
        Automate[Automation Scripts]
        GitOps[Git Operations]
    end
    Git -->|Clone, Commit| GitOps
    GitOps -->|Versioning| Edit
    LaTeX -->|Compile| Build
    IDE -->|Edit| Edit
    Python -->|Run scripts| Automate
    Edit -->|Save .tex| Build
    Build -->|PDF ready| Automate
```

---

> _All technical claims and tables in the guide are cross-referenced to these official sources whenever possible._