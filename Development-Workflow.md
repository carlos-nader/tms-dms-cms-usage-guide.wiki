# Development Workflow

Complete guide to creating, reviewing, and integrating content in the Falcon BMS HOTAS Guide project.

---

## 📌 Workflow Overview

```
1. CREATE
   ├─ Copy template
   ├─ Follow naming convention
   └─ Set initial status: dev

2. DEVELOP & WRITE
   ├─ Author writes content
   ├─ Saves as WIP file
   └─ Updates status: review (when ready)

3. VALIDATE
   ├─ Technical review (vs Dash-34, BMS manuals)
   ├─ Structural check (LaTeX syntax)
   └─ Semantic review (clarity, consistency)

4. FINALIZE
   ├─ Address feedback
   ├─ Polish and redaction pass
   └─ Update status: final (ready for integration)

5. INTEGRATE
   ├─ Merge WIP content into guide-v.tex
   ├─ Update version macros and cross-refs
   ├─ Validate PDF output
   └─ Create GitHub Release tag

6. ARCHIVE & DEPLOY
   ├─ Move WIP to archive/approved/
   ├─ Update tracking document
   ├─ Push to GitHub
   └─ Update wiki status
```

---

## 🔧 Step 1: CREATE — Start a New WIP File

### 1.1 Choose Your WIP Type

| Type | Pattern | Example | Use When |
|------|---------|---------|----------|
| **Section** | `section-CN-SM-TITLE-STATUS-DATE.tex` | `section-C4-S2-dms-up-dev-2026-01-15.tex` | Writing a chapter section |
| **Chapter** | `chapter-CN-TITLE-STATUS-DATE.tex` | `chapter-C3-tms-fundamentals-dev-2026-01-20.tex` | Writing a full chapter |
| **Table** | `table-CN-CONTEXT-SWITCH-STATUS-DATE.tex` | `table-C4-AA-TMS-dev-2026-01-17.tex` | Creating a HOTAS reference table |
| **Visual** | `visual-CN-DESC-TYPE-STATUS-DATE.ext` | `visual-C7-layout-diagram-dev-2026-01-18.svg` | Creating diagrams or figures |
| **Notes** | `notes-CN-TOPIC-TYPE-DATE.md` | `notes-C4-dms-research-questions-2026-01-19.md` | Research, questions, planning |

**Legend:**
- `CN` = Chapter number (C1, C2, C3, etc.)
- `SM` = Section/Subsection marker (S1, S2, S3, etc.)
- `STATUS` = dev, review, final, approved, deprecated
- `DATE` = ISO format (YYYY-MM-DD)

### 1.2 Copy the Canonical Template

All `.tex` WIP files must copy from:
```
TEMPLATES/template-wip-V1.0.tex
```

**Why?** This template includes:
- Correct preamble (report class, twoside, titlesec, updated Session 17)
- Proper metadata structure
- Correct hotastable environment for HOTAS tables
- All necessary packages and macros

### 1.3 Create Your File

```bash
# Example: Creating a new DMS section
cp TEMPLATES/template-wip-V1.0.tex wip/section-C4-S4-dms-left-right-dev-2026-01-20.tex
```

### 1.4 Update Metadata

In your new file, update the preamble metadata:

```latex
% Metadata
\def\wiptitle{DMS Left/Right: Format Selection}
\def\wipchapter{4}
\def\wipsection{4}
\def\wipstatus{dev}
\def\wipauthor{Carlos Nader}
\def\wipdate{January 20, 2026}
\def\wipversion{0.3.2.0}
```

---

## ✍️ Step 2: DEVELOP & WRITE

### 2.1 Use Semantic Structure

Write using proper LaTeX sections:

```latex
\section{DMS Left/Right: Format Selection}

\subsection{Concept and Constraints}

Your content here...

\subsection{Usage by Master Mode}

\begin{hotastable}{Table title}
  \toprule
  Control & Effect & Nuance \\
  \midrule
  % Your table rows
  \bottomrule
\end{hotastable}

\subsection{Exception States}

Content about exceptions...
```

### 2.2 Reference Standards

- Use **Technical Glossary** for correct terminology
- Follow patterns from **Preamble Architecture** Section 11
- Check **Training Mission Abbreviations** when referencing missions
- Validate against **Source Materials**

### 2.3 HOTAS Table Format

All HOTAS tables follow this pattern:

```latex
\begin{hotastable}{DMS Down Usage Across Master Modes}
  \toprule
  Master Mode & Control & Effect & Nuance & Training References \\
  \midrule
  NAV & DMS Down & Cycles SOI between HUD and both MFDs & Increases SA during transitions & M-03, M-04 \\
  \midrule
  A-A & DMS Down & Cycles SOI between HUD and both MFDs & SA + defensive awareness & M-11, M-12 \\
  \bottomrule
\end{hotastable}
```

**Columns:**
1. Master Mode
2. Control (HOTAS switch/directional input)
3. Effect (what happens)
4. Nuance (tactical implications)
5. Training References (mission codes)

### 2.4 Save and Track Status

**Always save with consistent naming:**
```
wip/section-C4-S4-dms-left-right-dev-2026-01-20.tex
```

---

## 🔍 Step 3: VALIDATE

### 3.1 Self-Review Checklist

- [ ] **Technical accuracy:** Validated against Dash-34 and BMS Training Manual
- [ ] **LaTeX syntax:** File compiles without errors
- [ ] **Terminology:** Used consistent terms from glossary
- [ ] **Table formatting:** All HOTAS tables follow template
- [ ] **Cross-references:** Links to other sections are correct
- [ ] **Mission refs:** All mission codes are valid
- [ ] **Redaction:** Grammar, punctuation, clarity pass

### 3.2 Structural Validation

Compile locally:
```bash
pdflatex wip/section-C4-S4-dms-left-right-dev-2026-01-20.tex
```

Check:
- No compilation errors
- All tables render correctly
- Headers/footers proper
- Cross-references resolve

### 3.3 Content Review

If working with AI:
- Provide the latest Project Tracking for context
- Reference the AI Context Guide
- Use templates from Prompt Templates

---

## ✅ Step 4: FINALIZE

### 4.1 Update Status to "review"

Rename file:
```bash
mv wip/section-C4-S4-dms-left-right-dev-2026-01-20.tex \
   wip/section-C4-S4-dms-left-right-review-2026-01-20.tex
```

### 4.2 Polish Pass

- Improve clarity and flow
- Fix any awkward phrasing
- Ensure consistency with rest of guide
- Validate all technical details one more time

### 4.3 Update Status to "final"

Rename file:
```bash
mv wip/section-C4-S4-dms-left-right-review-2026-01-20.tex \
   wip/section-C4-S4-dms-left-right-final-2026-01-20.tex
```

---

## 🔗 Step 5: INTEGRATE

### 5.1 Prepare Integration

1. Open `guide.tex` (repository root)
2. Locate the correct chapter/section
3. Copy content from WIP file (excluding preamble)

### 5.2 Merge Content

Insert WIP content into guide at proper location:

```latex
% In guide.tex, Chapter 4

\section{DMS Left/Right: Format Selection}

\subsection{Concept and Constraints}
% Content from WIP file here...

\subsection{Usage by Master Mode}
% HOTAS table from WIP file here...

\subsection{Exception States}
% Exception content from WIP file here...
```

### 5.3 Update Version Macros

In `guide.tex` preamble:
```latex
\def\majorversion{0}
\def\minorversion{3}
\def\patchversion{3}  % Incremented
\def\subpatchversion{0}
\def\builddate{\today}
```

Follow Version System rules:
- PATCH bump (0.x.x → 0.x.x+1): Minor integration, documentation fixes
- MINOR bump (0.x → 0.x+1): New section/feature
- MAJOR bump (0 → 1): Phase transition

### 5.4 Validate Integration

```bash
# Compile full guide
pdflatex guide.tex
```

Check:
- Entire document compiles
- All cross-references resolve
- Table of contents updated
- New section appears in PDF

### 5.5 Create GitHub Release

```bash
git add guide.tex
git commit -m "Integrate Section 4.4 (DMS Left/Right) - v0.3.3.0"
git tag -a v0.3.3.0 -m "Release v0.3.3.0: DMS Left/Right section"
git push origin main --tags
```

---

## 📦 Step 6: ARCHIVE & DEPLOY

### 6.1 Move WIP to Archive

```bash
mv wip/section-C4-S4-dms-left-right-final-2026-01-20.tex \
   archive/WIP/section-C4-S4-dms-left-right-approved-2026-01-20.tex
```

### 6.2 Update Tracking Document

In Project Tracking, add to "WIP Integration Timeline":

```
| 2026-01-20 | section-C4-S4-dms-left-right-final-2026-01-20.tex | v0.3.2.0 | v0.3.3.0 | INTEGRATED | section | DMS Chapter 4 Section 4.4... |
```

### 6.3 Update Wiki

Update Project Tracking wiki page with new status.

### 6.4 Push to GitHub

```bash
git add archive/WIP/
git add docs/PROJECT-TRACKING-v5.0.0.md
git commit -m "Archive Section 4.4 WIP (approved) - v0.3.3.0"
git push origin main
```

---

## 📋 Workflow Checklist

Use this checklist for each WIP file:

```
CREATION
☐ Chose correct WIP type (section, chapter, table, visual, notes)
☐ Copied from TEMPLATES/template-wip-V1.0.tex
☐ Followed naming convention: category-CN-SM-TITLE-STATUS-DATE.ext
☐ Updated metadata in file preamble

DEVELOPMENT
☐ Used semantic LaTeX structure
☐ Followed HOTAS table template (if applicable)
☐ Checked terminology against Technical Glossary
☐ Referenced mission codes correctly

VALIDATION
☐ Self-review checklist completed
☐ File compiles without errors
☐ PDF output verified
☐ Technical accuracy confirmed

FINALIZATION
☐ Updated status: dev → review
☐ Polish pass completed
☐ Updated status: review → final
☐ Ready for integration

INTEGRATION
☐ Merged into guide.tex
☐ Updated version macros
☐ Full guide compiles
☐ Created GitHub Release tag

DEPLOYMENT
☐ Moved WIP to archive/approved/
☐ Updated Project Tracking
☐ Updated wiki status
☐ Pushed to GitHub
```

---

## 🆘 Troubleshooting

**File won't compile?**
- Check LaTeX syntax (missing `\\`, unmatched braces)
- Verify all `\ref{}` and `\cite{}` commands reference valid labels
- See Preamble Architecture for package info

**Table looks broken?**
- Use the hotastable environment, not generic tabular
- Check Preamble Architecture Section 11.3.8 for table format

**Not sure about terminology?**
- Check Technical Glossary
- Reference Source Materials (Dash-34, BMS Manual, etc.)

**Need AI help?**
- Read AI Context Guide
- Use templates from Prompt Templates
- Provide project tracking and governance docs for context

---

*Last updated: January 19, 2026*

## CHARTS

![WIP Creation Workflow](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/WIP-creation-workflow.png)

![WIP Life Cycle](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/WIP-life-cycle.png)

![WIP Integration](https://github.com/carlos-nader/tms-dms-cms-usage-guide/blob/main/docs/WIP-integration-flow-chart.png)