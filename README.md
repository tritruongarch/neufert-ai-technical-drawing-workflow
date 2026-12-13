# Neufert AI Technical Drawing Workflow

## Concept to Detail — A Professional AI-Assisted Architectural Drawing System

**Human-led AI · Neufert-based spatial intelligence · Dimension-checked drawings**

This repository is a professional working system for architects and architectural technologists. It uses artificial intelligence to accelerate analysis, option development and drawing review, while applying Neufert-based principles of human scale, function and spatial organisation as a design reference.

The architect remains responsible for every decision. AI does not replace local codes, licensed reference material, specialist engineering advice or professional judgement.

> **Core principle:** Resolve function at concept stage, resolve construction at detail stage, and make every dimension traceable to a source, a drawing and an approver.

---

## 1. Two Design Tracks

| Stage | Purpose | Inputs | Outputs | Approval Gate |
|---|---|---|---|---|
| **Concept Design** | Define the idea, function, proportion and spatial experience | Brief, survey, planning constraints, user needs, budget | Zoning diagrams, concept plans, principle sections, 3D views, area schedule, material direction | Selected option, areas, structural grid, levels and development direction approved |
| **Detail Design** | Convert the approved concept into clear, coordinated and buildable drawings | Approved concept, survey, structure, MEP, materials, manufacturer data | Detailed plans, elevations and sections, construction details, schedules and specifications | Clashes, dimensions, levels, materials and buildability checked |

## 2. End-to-End Workflow

```mermaid
flowchart LR
    A[Brief and Survey] --> B[Concept Design]
    B --> C{Concept Approval}
    C -->|Revise| B
    C -->|Approved| D[Design Development]
    D --> E[Detail Design]
    E --> F[AI and Human QA/QC]
    F -->|Issues found| E
    F -->|Passed| G[Issued Drawings]
```

1. **Brief and Survey:** Define users, functions, site limits, legal constraints, existing conditions and risks.
2. **Concept Design:** Organise space, circulation, daylight, ventilation, proportion and massing.
3. **Neufert Review:** Check circulation, operating clearances, stairs, doors, kitchens, bathrooms and furniture against a licensed reference.
4. **Design Development:** Freeze the structural grid, levels, setting-out axes, principal materials and building services strategy.
5. **Detail Design:** Draw construction layers, junctions, tolerances, fixings and installation sequence.
6. **Coordination:** Reconcile architecture with structure, electrical, plumbing, HVAC, fire safety and interiors.
7. **QA/QC:** Use AI for consistency review; the architect verifies sources, dimensions and final decisions.
8. **Issue:** Control file names, revisions, issue dates, drawing status and change history.

## 3. AI Operating Model

AI is an analysis and review assistant, not the drawing approver.

- Summarise briefs, structure requirements and identify missing information.
- Generate layout options and compare advantages, disadvantages and use scenarios.
- Build checklists by room, drawing type and construction detail.
- Detect inconsistencies between plans, sections, elevations, schedules and notes.
- Standardise professional English terminology, layer names, drawing codes and detail descriptions.
- Record assumptions, reference sources, open questions and approved decisions.

### Professional Prompt Framework

```text
Role: Senior architectural technologist
Context: [project type, location, stage, approved concept]
Inputs: [drawings, dimensions, constraints, reference source]
Task: [specific concept or detail task]
Constraints: [codes, budget, structure, materials, accessibility]
Output: [table / checklist / drawing notes / options]
Verification: List assumptions, conflicts, missing data and items
              requiring human approval. Do not invent dimensions.
```

## 4. Neufert-Based Principles

- Design from the human body, user behaviour and real operating clearances.
- Keep circulation clear and conflict-free; service spaces must support, not disrupt, principal spaces.
- Read every dimension in context: user, furniture, equipment, material and construction tolerance.
- Do not reproduce copyrighted Neufert tables. Verify decisions against a licensed edition, current standards and project conditions.
- Where Neufert guidance, local regulations and client requirements differ, record the selected source and the reason.

## 5. Repository Structure

- [`docs/01-concept-design.md`](docs/01-concept-design.md) — concept process, deliverables and approval checklist.
- [`docs/02-detail-design.md`](docs/02-detail-design.md) — detail process, construction logic and buildability checks.
- [`docs/03-ai-qa-qc-checklist.md`](docs/03-ai-qa-qc-checklist.md) — AI and human QA/QC checklist for drawing issue.
- Related project: [Arch Tristan — Technical Drawing AI](https://github.com/tritruongarch/tristan)

## 6. Professional Deliverables

- **Concept package:** brief, site analysis, zoning diagram, plans, sections, elevations, 3D views, area schedule and material direction.
- **Detail package:** coordinated plans, enlarged plans, wall sections, construction details, door and window schedules, finishes schedule, specifications and revision log.
- **Quality record:** assumptions log, reference log, clash and issue log, approval record and issued-drawing register.

## 7. Professional Guardrails

1. Never invent dimensions, standards, materials or manufacturer data.
2. Verify every AI recommendation against the source drawings and, where required, the physical site.
3. Issue drawings only with a revision, status, checker and approval date.
4. Structure, fire safety, electrical systems, waterproofing and life-safety details require confirmation by the responsible specialist.
5. Share client and project data with AI tools only where authorised and after removing sensitive information.

---

**Maintained by:** [Tri Truong Architecture](https://github.com/tritruongarch)  
**Positioning:** Concept with clarity. Detail with evidence. Drawings with accountability.
