# AI Context Guide

How to effectively collaborate with AI on the Falcon BMS HOTAS Guide project.

---

## 🤖 What AI Needs to Know

When briefing an AI assistant on this project, ensure it has access to and understanding of:

### 1. **Project Governance** (Read First)
The AI should understand the "rules of the road":
- **Project Brief** — Scope, goals, structure
- **WIP File Naming Convention** — How files are organized
- **Version System** — How versions are incremented
- **Preamble Architecture** — LaTeX template specs

### 2. **Current Status** (Context)
What stage is the project at?
- **Project Tracking** — Current version, what's done, what's next
- **Latest Release Notes** — What changed in v0.3.2.0

### 3. **Technical Standards** (Reference)
What are the quality requirements?
- **Technical Glossary** — Terminology and HOTAS controls
- **Training Mission Abbreviations** — Mission codes for references
- **Source Materials** — Official references (Dash-34, BMS Manual)

---

## 📝 How to Brief the AI

### Template 1: "Create a WIP File"

```
I'm working on a Falcon BMS HOTAS guide project. Here's the context:

PROJECT STATUS:
- Current version: [get from Project Tracking]
- Current phase: [Phase 0 - Chapter Scaffolding]
- This is a LaTeX document following strict governance rules

TASK:
Create a WIP file for [Chapter/Section description]

REQUIREMENTS:
1. Use template: TEMPLATES/template-wip-V1.0.tex
2. Naming: section-CN-SM-TITLE-dev-YYYY-MM-DD.tex
   - CN = chapter number (C4 for Chapter 4)
   - SM = section/subsection (S4 for Section 4)
3. Structure: [describe what sections/content needed]
4. HOTAS tables: Use hotastable environment
5. Terminology: Reference Technical Glossary for correct terms
6. Validation: Content must align with [relevant source material]

GOVERNANCE DOCS PROVIDED:
[Paste relevant sections from Project Tracking and standards]

Please create the WIP file and explain your structure.
```

### Template 2: "Integrate a Section"

```
I have a WIP file ready for integration. Here's what I need:

CURRENT STATE:
- Guide version: [current]
- WIP file: [filename]
- Target chapter/section: [location]
- [Paste current Project Tracking section]

TASK:
Help me integrate this WIP file into guide.tex

REQUIREMENTS:
1. Update version macros (follow Version System rules)
2. Ensure cross-references work
3. Validate LaTeX syntax
4. Create GitHub Release tag for new version
5. Update Project Tracking document

GOVERNANCE:
[Paste relevant versioning rules from Version System]

Please walk me through the integration process.
```

### Template 3: "Validate Content"

```
I've written a section on [topic]. Can you validate it?

CONTEXT:
- Project: Falcon BMS HOTAS Guide (v0.3.2.0)
- Section: [Chapter/Section]
- Topic: [description]
- [Paste relevant governance docs]

VALIDATION CHECKLIST:
☐ Technical accuracy (vs Dash-34, BMS Training Manual)
☐ Terminology consistency (reference Technical Glossary)
☐ HOTAS table format (hotastable environment)
☐ LaTeX syntax correctness
☐ Cross-references valid
☐ Mission codes correct (Training Mission Abbreviations)

CONTENT TO REVIEW:
[Paste the section content]

Please validate and highlight any issues.
```

---

## 📚 Essential Context Files to Provide

Always include these when asking AI for help:

### **Minimum Context** (for quick tasks)
1. Relevant excerpt from Project Tracking
2. WIP File Naming Convention Section 1
3. Preamble Architecture (if creating LaTeX)

### **Full Context** (for major work)
1. Complete Project Tracking
2. Complete WIP File Naming Convention
3. Complete Version System
4. Complete Preamble Architecture
5. Relevant sections from Technical Glossary
6. Relevant sections from Training Mission Abbreviations

### **Reference Context** (for validation)
1. Development Workflow Step 3 (Validate section)
2. Relevant excerpts from Source Materials

---

## 🎯 Common AI Tasks & Prompts

### Task 1: Create a New Section WIP File

**Prompt:**
```
Create a new WIP file for [Chapter C4, Section S4]: DMS Left/Right - Format Selection

Follow the project standards:
- Naming: section-C4-S4-dms-left-right-dev-2026-01-20.tex
- Template: TEMPLATES/template-wip-V1.0.tex with this preamble:
  \documentclass[11pt, a4paper, twoside]{report}
  [preamble from Preamble Architecture Section 11.3.1-11.3.11]
  
- Structure required:
  1. Subsection: Concept and Constraints (explain DMS Left/Right vs DMS Down)
  2. Subsection: Usage by Master Mode (NAV, A-A, A-G)
  3. HOTAS Table: Master Mode | Control | Effect | Nuance | Training Refs
  4. Subsection: Exception States

- Use terminology from Technical Glossary
- Reference missions from Training Mission Abbreviations
- All content must be validated against Dash-34 and BMS Training Manual

Provide the complete .tex file.
```

### Task 2: Integrate a WIP into guide.tex

**Prompt:**
```
I have section-C4-S4-dms-left-right-final-2026-01-20.tex ready for integration.

Current guide.tex is at v0.3.2.0. After integration, this should be v0.3.3.0 (MINOR bump).

Help me:
1. Extract the content (excluding preamble) from the WIP file
2. Insert into guide.tex at Chapter 4, after Section 4.3
3. Update version macros:
   \def\majorversion{0}
   \def\minorversion{3}
   \def\patchversion{3}
   \def\subpatchversion{0}
4. Verify all \ref{} and \cite{} work
5. Provide the git commit message

[Provide WIP file content]
```

### Task 3: Create/Update Project Tracking Entry

**Prompt:**
```
Add an entry to Project Tracking for this integration:
- WIP file: section-C4-S4-dms-left-right-final-2026-01-20.tex
- From version: v0.3.2.0
- To version: v0.3.3.0
- Date: 2026-01-20
- Status: INTEGRATED
- Notes: Refined intro explaining DMS Left/Right format selection

Use the Project Tracking format:
[Paste relevant row format from Project Tracking]
```

### Task 4: Generate HOTAS Table

**Prompt:**
```
Generate a HOTAS table for [topic] in hotastable format.

Requirements:
- Format: \begin{hotastable}...\end{hotastable}
- Columns: Master Mode | Control | Effect | Nuance | Training References
- Rows needed: [list rows]
- Technical accuracy: Must align with Dash-34 and BMS Training Manual
- Mission references: Use codes from Training Mission Abbreviations

[Provide source material details]
```

### Task 5: Validate Section for Integration

**Prompt:**
```
Validate this section for integration. Check against:

1. Technical Accuracy:
   - F-16 avionics behavior (Dash-34)
   - BMS 4.38.1 implementation (Training Manual)
   
2. Terminology:
   - Use only terms from Technical Glossary
   - HOTAS controls correctly named
   
3. Structure:
   - Follows Preamble Architecture template
   - LaTeX syntax valid
   - hotastable format correct (if tables)
   
4. References:
   - Mission codes valid
   - Cross-references correct
   - Grammar and clarity

[Provide section content]

Provide:
- Pass/Fail on each criterion
- Specific issues found
- Recommended fixes
```

---

## 🔄 AI Workflow Integration

### When to Use AI:

✅ **Content Creation**
- Writing initial sections or chapters
- Structuring complex explanations
- Generating HOTAS tables from specs

✅ **Quality Assurance**
- Grammar and clarity review
- Consistency checks
- Terminology validation

✅ **Documentation**
- Wiki page creation
- Tracking updates
- Release notes

✅ **Workflow Support**
- Template generation
- File naming verification
- LaTeX debugging

❌ **Avoid (These Need Human Decision)**
- Technical accuracy decisions (use source materials)
- Version bumping strategy (use Version System rules + human judgment)
- Content integration decisions (author review required)
- Governance changes (requires project lead approval)

---

## 💡 Best Practices for AI Collaboration

### 1. **Be Specific**
✅ "Create a section on DMS Left/Right format selection with 3 subsections: concept, usage by mode, and exceptions"
❌ "Create a section about DMS"

### 2. **Provide Context**
✅ Include relevant Project Tracking section
✅ Include Technical Glossary excerpts
❌ Assume AI remembers previous conversations

### 3. **Reference Standards**
✅ "Follow Preamble Architecture Section 11.3.8 for HOTAS tables"
✅ "Use terminology from Technical Glossary"
❌ "Make it look good"

### 4. **Validate Results**
✅ Review AI output against source materials
✅ Test LaTeX files locally
✅ Check technical accuracy
❌ Accept output without review

### 5. **Iterative Refinement**
✅ "That's good, but please make the Effect column clearer"
✅ "Can you add more mission references?"
❌ "Start over from scratch"

---

## 🔗 AI-Friendly Files to Always Reference

| File | Purpose |
|------|---------|
| Project Tracking | Current status and decisions |
| WIP Naming | File organization rules |
| Version System | Versioning rules |
| Brief (Section 11) | LaTeX template specs |
| template-wip-V1.0.tex | Canonical WIP template |
| Training Missions | Mission codes |
| Technical Glossary | Terminology |

---

## 📞 Asking for Help

**When providing AI with a question/task:**

1. **Start with:** Current project version and context
2. **State:** Exact task or question
3. **Provide:** Relevant governance docs (paste, don't link)
4. **Ask for:** Specific output format
5. **Request:** Explanation of choices

**Example:**
```
Project: Falcon BMS HOTAS Guide (v0.3.2.0, Phase 0)

Task: I need to create a new section WIP for DMS Left/Right format selection.

Context: [Paste Project Tracking excerpt]

Requirements:
- WIP filename: section-C4-S4-dms-left-right-dev-2026-01-20.tex
- Structure: 4 subsections as documented in Development Workflow
- HOTAS table: 3 rows (NAV, A-A, A-G modes)
- Terminology: Reference Technical Glossary

Please:
1. Generate the complete .tex file
2. Explain the structure
3. List any assumptions you made
```

---

*Last updated: January 19, 2026*