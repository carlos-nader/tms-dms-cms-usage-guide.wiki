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

flowchart TD
    A[Start: Prerequisites] --> B[Install Git]
    B --> C[Install LaTeX (MiKTeX/TeX Live)]
    C --> D[Set Up IDE (VS Code/TeXstudio)]
    D --> E[Clone Repository]
    E --> F[Build PDF Locally]
    F --> G[Run Automation Scripts (optional)]
    G --> H[Ready to Contribute]
    style G fill:#f9f,stroke:#333,stroke-width:2px
    style H fill:#bbf,stroke:#333,stroke-width:2px

flowchart LR
    subgraph Ferramentas
        Git
        Python
        MiKTeX[MiKTeX/TeX Live]
        VSCode[VS Code/TeXstudio]
    end
    subgraph Tarefas
        Edicao[Edição LaTeX]
        Build[Build PDF]
        Automacao[Automação Scripts]
        GitOps[Git Operations]
    end
    Git -->|Clone, Commit| GitOps
    GitOps -->|Versionamento| Edicao
    MiKTeX -->|Compilar| Build
    VSCode -->|Editar| Edicao
    Python -->|Rodar scripts| Automacao
    Edicao -->|Salvar .tex| Build
    Build -->|PDF pronto| Automacao
    style Ferramentas fill:#e0e0ff,stroke:#333,stroke-width:2px
    style Tarefas fill:#ffe0e0,stroke:#333,stroke-width:2px

> _All technical claims and tables in the guide are cross-referenced to these official sources whenever possible._