# HepatoFusion — Final Design Report (CS 5001 Fall 2026)

**Course:** CS 5001 Senior Design I → CS 5002 Senior Design II (Spring 2027)  
**Partner:** Cincinnati Children’s Hospital  
**Repository:** documentation-only (no PHI, WSIs, DICOM, or identified Excel)  
**Tag for this deliverable:** `cs5001-final`  
**Presentation video:** [Fall 2026 talk](https://youtu.be/goQDQ8QKe7I)

This README **is** the Final Design Report. Sections 2–8 summarize work already in the repository and link to the single source of truth for each topic. Sections 1, 9, and 10 are written for this assignment.

---

## Table of contents

1. [Team names including the advisor, and a project abstract](#1-team-names-including-the-advisor-and-a-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team names including the advisor, and a project abstract

| Role | Name | Email |
|---|---|---|
| Student | Shivam Sinay Kharangate | sinayksp@mail.uc.edu |
| Student | Nipun Chandra | chandrnu@mail.uc.edu |
| Advisor | Dr. Kalyani Patel, Department of Pathology and Laboratory Medicine, Cincinnati Children’s Hospital | Kalyani.Patel@cchmc.org |

**Additional advisors:** Dr. Sangaranjan Ranganathan; Dr. Surya Prasath; Christopher Woods.

### Project abstract (≤ 400 ASCII characters)

HepatoFusion is a CCHMC research pipeline that surfaces existing pediatric liver-tumor localization as pathologist decision support and joins IHC, molecular, and cleaned outcomes on a 102-patient cohort. Fall locked requirements, D0-D2 design, tests, and ethics for a Spring build. Research prototype, not a diagnostic device.

**ASCII character count:** 326 (limit 400).

---

## 2. Project Description

**Source of truth:** [`Project-Description.md`](Project-Description.md)

HepatoFusion, with Cincinnati Children’s Hospital, keeps the existing pediatric liver-tumor localization available as pathologist decision support and collects complementary clinical modalities onto the same 102-patient / 248-WSI cohort. The Silver/Gold annotation stream (1,566 Silver / 1,546 Gold) and pathology U-Net baseline (0.96 mean-slide Dice, 0.98 tumor Dice, 0.99 tumor AUROC) are inherited, not rebuilt.

Fall 2026 scoped a realistic Must set after advisor review: model-ready outcomes cleanup, identifier-gate discipline, cohort case index / inventory (including IHC join investigation), and a QuPath-facing helper path — not a fused multimodal risk score this term. Radiology intake, genomics intake, modality integrator, and risk scorer remain specified but iced until Spring when modalities can sit under one roof.

---

## 3. User Stories and Design Diagrams

### 3.1 User stories

**Source of truth:** [`User_Stories.md`](User_Stories.md)

| ID | Title | Intent |
|---|---|---|
| US-01 | Pathologist helper | Existing tumor map as decision support in a viewer the pathologist already uses |
| US-02 | Case-level risk estimate | At most one score; name only inputs actually used |
| US-03 | Radiology link *(iced for Fall spoken scope; still in design)* | Exact-one cohort match or `not_linked` / `unmatched` — never guess |
| US-04 | Outcomes engineer | One cohort row; agreed fields coded or numeric |
| US-05 | PHI gate | Block identifier values from leaving approved storage / Git |

Advisor Week-12 presentation guidance removed radiology from the **spoken** Fall deck and foregrounded IHC + molecular; design documents keep US-03 / REQ-04 as Planned until DICOM returns.

### 3.2 Design diagrams (D0 / D1 / D2)

| Diagram | Purpose | Link |
|---|---|---|
| D0 High-level | Live-room pipeline: hospital sources → Identifier gate → Cohort case index → Outcomes cleaner; iced modality path; Review package → viewer | [`Design_Diagrams/D0_High_Level_Design.md`](Design_Diagrams/D0_High_Level_Design.md) · [PDF](Design_Diagrams/D0_High_Level_Design.pdf) |
| D1 Detailed | Data model, ALG-01 outcomes join/clean, `case_link.json` / outcomes schemas | [`Design_Diagrams/D1_Detailed_Design.md`](Design_Diagrams/D1_Detailed_Design.md) · [PDF](Design_Diagrams/D1_Detailed_Design.pdf) |
| D2 Detailed | Component contracts, error paths, partial-score rule, gate three-way decision | [`Design_Diagrams/D2_Detailed_Design.md`](Design_Diagrams/D2_Detailed_Design.md) · [PDF](Design_Diagrams/D2_Detailed_Design.pdf) |
| Peer review | Notes from design peer review | [`Design_Diagrams/Peer_Review_Notes.md`](Design_Diagrams/Peer_Review_Notes.md) |

**Conventions (unchanged from D0–D2):** solid boxes = components we specify; dashed boxes = external / iced systems; `study_id` is the only join key in schemas; forbidden keys on every JSON: patient name, MRN, DOB, street address.

### 3.3 Component purposes (brief)

| Component | Purpose |
|---|---|
| Identifier gate | Deidentify or block incoming radiology/molecular files; never store identifier **values** in status JSON or Git |
| Cohort case index | One `case_link.json` per inventoried `study_id`; localization pointer; modality link status |
| Outcomes cleaner (ALG-01) | Join spreadsheet (incl. Epic-derived fields) to cohort; keep only exact-one + coded rows; report `source_rows` / `kept` / `excluded` |
| Radiology / Genomics intake | Register linked modalities when thawed (Fall: Planned / iced) |
| Modality integrator + Risk scorer | Assemble inputs and emit one score or exact block reason (Fall: Could / iced) |
| Review package | Helper files + disclaimer for viewer; no automatic QuPath fallback |
| Existing pathology pipeline | Swappable `model_version` localization (REQ-10); inherited U-Net / compared architectures |

### 3.4 Linked engineering documents

| Document | Link |
|---|---|
| Requirements Document v1.0 | [`Requirements_Document.md`](Requirements_Document.md) |
| Technical Specification v1.1 | [`Technical_Specification.md`](Technical_Specification.md) |
| Test Plan v1.0 | [`Test_Plan.md`](Test_Plan.md) |

### 3.5 Traceability matrix (REQ / NFR / CON → design → test)

Canonical matrix lives in [`Technical_Specification.md`](Technical_Specification.md) §6 and is reproduced here for the design report. Every requirement and non-functional / constraint ID maps to a named D0/D1/D2 design element and at least one test case. Component names match D2 and the Technical Specification. No orphans either way.

| Req ID | Design Component (D0/D1/D2) | Test Case(s) |
|---|---|---|
| REQ-01 | Review package + viewer path (I14, I15); D2 §2.7 ReviewPackage | TC-001 |
| REQ-02 | Risk scorer (I12, I13); D2 §2.6 ScoreResult | TC-002 |
| REQ-03 | Scorer block when outcomes not model-ready; D2 `Blocked_NoOutcomes` | TC-003 |
| REQ-04 | Radiology intake (I3, I7); D2 §2.3 RadiologyRecord | TC-004 |
| REQ-05 | Outcomes cleaner (I5, I9); D1 ALG-01 | TC-005-1 … TC-005-4 |
| REQ-06 | Identifier gate (I1, I2); D2 GateRecord / RedactionEntry | TC-006-1 … TC-006-3 |
| REQ-07 | Modality assembler partial-score rule; D2 `Blocked_InsufficientModalities` | TC-007 |
| REQ-08 | Genomics intake / gate `E_UNKNOWN_FORMAT` (D0 D-05) | TC-008 |
| REQ-09 | Cohort case index (I6); D1 Case + ModalityLink | TC-015-1 … TC-015-4 |
| REQ-10 | Existing pathology pipeline; `localization.model_version` | TC-016 |
| NFR-01 | Outcomes cleaner performance (ALG-01) | TC-009 |
| NFR-02 | Gate + SSO/ACL + log sanitizer + Git hygiene | TC-010-1 … TC-010-3 |
| NFR-03 | Review package usability in existing viewer | TC-011 |
| NFR-04 | Atomic `.part` then rename writers | TC-012 |
| NFR-05 | `v1/` / `v2/` folder versioning | TC-013 |
| CON-01 | Disclaimer on review package / score result | TC-001 |
| CON-02 | Approved-share pipeline; gate; no PHI in Git | TC-010-* |
| CON-03 | Research-prototype disclaimer; files stay on approved share | TC-001 |
| CON-04 | Open-source stack; reuse Silver/Gold | TC-014 |
| CON-05 | Compliance-first; no pathology-only demo score | TC-007 |

**Orphan check (A10 reconciliation):** REQ-01…REQ-10, NFR-01…NFR-05, CON-01…CON-05 each have a design cell and a TC. TC-001…TC-016 each map back to at least one Req ID (see [`Test_Plan.md`](Test_Plan.md) § coverage table). No blank design cells.

---

## 4. Project Tasks and Timeline

**Sources of truth:** [`Tasklist.md`](Tasklist.md) · [`Planning/A5_A6_Implementation_Plan.md`](Planning/A5_A6_Implementation_Plan.md)

Sixteen canonical tasks (T1–T16), 50/50 effort matrix (114 h / 114 h planned), pathology-first order for Fall, and iced multimodal components until M36 (Spring). Fall Must checkpoint M17 (4 Dec 2026): Epic/IHC landing, eSlide inventory, Excel first-pass coding, U-Net outlier list, TMA keys handoff, identifier-gate rules freeze.

| Owner focus (Fall) | Task IDs (examples) |
|---|---|
| Shivam — pathology CV / clinical liaison | T1, T4, T6, T7, T9, T11, T14, T16 (iced) |
| Nipun — data engineering / systems | T2, T3, T5, T8, T10, T12, T13, T15 (iced) |

---

## 5. ABET Concerns Essay

**Sources of truth (individual constraints essays + team ethics):**

- [`Constraints_Essay_sinayksp.md`](Constraints_Essay_sinayksp.md) (Shivam; CON-01–CON-05 origin)
- [`Constraints_Essay_chandrnn.md`](Constraints_Essay_chandrnn.md) (Nipun)
- [`Ethics_Statement.md`](Ethics_Statement.md) (privacy table, security self-audit, licenses, AI-use)

**Central ABET-relevant trade-off (CON-05):** when privacy isolation conflicts with multimodal speed, **compliance wins**. Fall delayed fused scoring rather than skipping the identifier gate or emitting a pathology-only demo number. Ethical framing remains decision support only; Silver labels are never presented as ground truth; deliverables stay a research prototype with no FDA diagnostic claim.

---

## 6. PPT Slideshow

**Folder:** [`Presentation/`](Presentation/)

| Artifact | Link |
|---|---|
| Final deck PDF | [`Presentation/HepatoFusion_Presentation_Final.pdf`](Presentation/HepatoFusion_Presentation_Final.pdf) |
| Editable PPTX | [`Presentation/HepatoFusion_Draft_Deck.pptx`](Presentation/HepatoFusion_Draft_Deck.pptx) |
| Advisor feedback (md + PDF) | [`Presentation/Advisor_Feedback.md`](Presentation/Advisor_Feedback.md) · [`Presentation/Advisor_Feedback.pdf`](Presentation/Advisor_Feedback.pdf) |
| Run sheet + rehearsal log | [`Presentation/Run_Sheet.md`](Presentation/Run_Sheet.md) |
| Recorded talk | [YouTube](https://youtu.be/goQDQ8QKe7I) |

Week-12 advisor edits (IHC before radiology; remove PathPresenter from spoken deck; drop radiology US from slides; CCHMC IP wording) are logged in Advisor_Feedback and visible in the Final PDF.

---

## 7. Self-Assessment Essays

Individual **Team and Self Assessment** PDFs are submitted on Canvas by each student and are **not** committed to this repository (they contain peer ratings).

| Member | Notebook (committed) | Assessment |
|---|---|---|
| Shivam Sinay Kharangate | [`notebooks/kharangate_notebook.md`](notebooks/kharangate_notebook.md) | Canvas PDF only |
| Nipun Chandra | [`notebooks/chandra_notebook.md`](notebooks/chandra_notebook.md) | Canvas PDF only |

Shared team reflection themes (expanded in each assessment Part B/C): Fall began overscoped; advisor + access constraints forced a narrower Must set; presentation and conference-facing narrative are a pride point; least certain design element is full multimodal pipeline architecture under one roof — resolve in Spring by thawing iced intake/integrator only when modality files actually exist on approved storage.

---

## 8. Professional Biographies

- [`Professional_Biography_sinayksp.md`](Professional_Biography_sinayksp.md) — Shivam Sinay Kharangate  
- [`Professional-Biography_Nipun.md`](Professional-Biography_Nipun.md) — Nipun Chandra  

---

## 9. Budget

**Cash expenses to date:** none ($0.00). No receipts; no team purchases for HepatoFusion Fall 2026.

**Donated / in-kind items (no cash outlay):**

| Item | Source | Value / note |
|---|---|---|
| Approved research compute (GPU/CPU) and secure storage | Cincinnati Children’s Hospital | In-kind; required for PHI-adjacent work (CON-02, CON-04) |
| Existing Silver/Gold WSI annotation stream + pathology localization weights | CCHMC Pathology / prior UPRISE research | In-kind; reused rather than re-labeled or re-purchased (CON-04) |
| Pathologist / advisor clinical time | Dr. Kalyani Patel and collaborators | In-kind advising and validation time |
| Viewer accounts (QuPath / hospital tools) | CCHMC / open-source tooling | In-kind; no commercial pathology platform purchase |

UC course tooling (GitHub, Canvas, office productivity) is assumed available to students and not itemized as project cost.

---

## 10. Appendix

### 10.1 References (selected)

1. Requirements Document v1.0 — [`Requirements_Document.md`](Requirements_Document.md)  
2. Technical Specification v1.1 — [`Technical_Specification.md`](Technical_Specification.md)  
3. Test Plan v1.0 — [`Test_Plan.md`](Test_Plan.md)  
4. D0 / D1 / D2 — [`Design_Diagrams/`](Design_Diagrams/)  
5. Implementation plan — [`Planning/A5_A6_Implementation_Plan.md`](Planning/A5_A6_Implementation_Plan.md)  
6. Ethics Statement — [`Ethics_Statement.md`](Ethics_Statement.md)  
7. Team Contract — [`Team_Contract.md`](Team_Contract.md)  

### 10.2 Repository links

- Team documentation repository (this repo): root `README.md` (this report)  
- Private CCHMC code repository: separate; not mirrored here (PHI-adjacent; CON-02)  
- Presentation video: https://youtu.be/goQDQ8QKe7I  

### 10.3 Meeting notes / advisor evidence

| Record | Location |
|---|---|
| Team Contract signed (incl. advisor) | [`Team_Contract.md`](Team_Contract.md) (KP 17 Sep 2026) |
| Tech Spec advisor / team review log | [`Technical_Specification.md`](Technical_Specification.md) §7 (21 Oct & 29 Oct 2026) |
| Week-12 deck advisor feedback | [`Presentation/Advisor_Feedback.md`](Presentation/Advisor_Feedback.md) |
| Project Advisor Assessment (signed form) | [`CS5001_HepatoFusion.pdf`](CS5001_HepatoFusion.pdf) |
| Peer review of design | [`Design_Diagrams/Peer_Review_Notes.md`](Design_Diagrams/Peer_Review_Notes.md) |

### 10.4 Evidence of ≥ 45 hours effort per member

| Member | Notebook total | Cross-check |
|---|---|---|
| Shivam Sinay Kharangate | See [`notebooks/kharangate_notebook.md`](notebooks/kharangate_notebook.md) **Total hours** line | Majority of document commits (Requirements, Tech Spec, Test Plan, D2, Ethics, Presentation run sheet, A10 report); clinical liaison meetings with Dr. Patel |
| Nipun Chandra | **58 hours** — [`notebooks/chandra_notebook.md`](notebooks/chandra_notebook.md) | Constraints essay, presentation deck/video, documentation review passes, repo hygiene |

### 10.5 AI-use disclosure (report)

AI tools (Cursor / Composer; Claude earlier in the semester) assisted formatting, link assembly, and draft prose for this README and related markdown. Requirement IDs, component names, test IDs, advisor decisions, hours claims, and technical content were authored or verified by the team against the committed sources above. Full per-member disclosure: [`Ethics_Statement.md`](Ethics_Statement.md).
