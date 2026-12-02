# Design Notebook — Nipun Chandra

**Student:** Nipun Chandra (chandrnu@mail.uc.edu)
**Project:** HepatoFusion
**Teammate:** Shivam Sinay Kharangate
**Advisor:** Dr. Kalyani Patel, Department of Pathology and Laboratory Medicine, Cincinnati Children's Hospital
**Additional advisors:** Dr. Sangaranjan Ranganathan, Dr. Surya Prasath, Christopher Woods
**Course:** CS 5001, Fall 2026
**Role on team:** Data engineering / systems; pipeline reliability; documentation and repository hygiene

> **Note on reconstruction:** Weeks 1–11 below were written at the end of the semester from commit history, email threads, meeting notes, and personal recollection rather than from a contemporaneous weekly log. They are labeled **[Reconstructed]** at the top of the entry. Weeks 12–14 are contemporaneous.

---

## Week 1 — Aug 24–30, 2026 [Reconstructed]

**Worked on:** Course kickoff; reviewing the senior-design handbook, deliverable schedule, and the ABET student outcomes the capstone maps to. Initial conversations with Shivam about forming a two-person team, since we had worked together previously and our strengths were complementary (his ML/CV depth, my data-engineering and systems background from the InfoTrust co-op).

**Decisions:** Agreed to form a two-person team with Shivam and to look for a project at the intersection of data engineering and ML rather than pure web/app work.

**Hours:** 2

**Blockers:** None yet; waiting for the project-description assignment to concretize what we would actually build.

---

## Week 2 — Aug 31–Sep 6, 2026 [Reconstructed]

**Worked on:** Project-selection discussions. Shivam surfaced HepatoFusion through his existing contact with Dr. Kalyani Patel at Cincinnati Children's. Read background material on pediatric liver-cancer pathology, Silver/Gold annotation workflows, and multimodal fusion to understand what I was signing up for. Drafted questions for the first advisor conversation: scope, data-use agreement constraints, what "done" looks like for a two-semester window.

**Decisions:** Pick HepatoFusion over a greenfield alternative because (a) the pathology backbone was already validated (0.96 mean slide Dice), so Fall could focus on design/scoping rather than chasing first results, and (b) the data-engineering and documentation work matched my role.

**Hours:** 3

**Blockers:** Scope ambiguity — the full HepatoFusion vision is large (segmentation + radiology + genomics + outcomes); needed Dr. Patel's input on what was realistic for a student team in two semesters.

---

## Week 3 — Sep 7–13, 2026 [Reconstructed]

**Worked on:** Wrote my professional biography (committed Sep 9 as `Professional-Biography_Nipun.md`); reviewed Shivam's. Co-drafted the initial Project Description with Shivam, nailing down the language about Silver/Gold throughput, the pathology U-Net baseline metrics, and the multimodal-fusion goal. First informal advisor meeting with Dr. Patel to align on scope.

**Decisions:** Frame the Fall deliverable as "design, scope, and traceable requirements for HepatoFusion," not "ship code." This freed Fall to focus on documentation rigor and let the Spring code work start from a locked spec rather than a moving target.

**Hours:** 3

**Blockers:** None material.

---

## Week 4 — Sep 14–20, 2026 [Reconstructed]

**Worked on:** Team Contract drafting and review (committed Sep 16–17). Worked through the roles-and-responsibilities table with Shivam: he owns WSI pipeline / U-Net training / clinical liaison; I own ingestion, pipeline reliability, secure compute workflows, and documentation/repo hygiene. Pushed for the explicit no-PHI / no-WSI / no-DICOM repo policy because I had seen in my InfoTrust co-op how easy it is for sensitive data to leak into a shared repo if the rule is implicit.

**Decisions:** Lock in biweekly standups + 2–3 advisor meetings per week cadence; make the no-PHI repo policy a signed contract item, not a verbal norm.

**Hours:** 3

**Blockers:** Coordinating Dr. Patel's signature around her clinical schedule at CCHMC; she signed Sep 17.

---

## Week 5 — Sep 21–27, 2026 [Reconstructed]

**Worked on:** User-stories work. Reviewed Shivam's draft of the user stories, use cases, and acceptance criteria before he committed it (committed Sep 28). My pass focused on data-engineering and systems stories — ingestion, pipeline reruns, repo-hygiene checks — to make sure my side of the system was represented in the story set rather than only the pathologist-facing stories.

**Decisions:** Agreed to keep each user story testable with explicit acceptance criteria so that the Week-10 test plan could trace directly back to stories without requiring a translation layer.

**Hours:** 3

**Blockers:** None material.

---

## Week 6 — Sep 28–Oct 4, 2026 [Reconstructed]

**Worked on:** Drafted my Project Constraints Essay (`Constraints_Essay_chandrnn.md`). Worked through the four constraint families (ethical, security/privacy, legal/regulatory, economic) as they apply to HepatoFusion. The economic-vs-multimodal-scale trade-off is the one I pushed hardest: full end-to-end joint training across pathology WSIs, radiology, DNA, and outcomes would blow the GPU budget, so a staged fusion architecture is the realistic path. This framing carried forward into the Week-9 technical specification.

**Decisions:** Commit to the staged-fusion framing (pathology U-Net trained once, features reused downstream) over joint end-to-end training, both in my essay and as the baseline for the team's design.

**Hours:** 4

**Blockers:** None material.

---

## Week 7 — Oct 5–11, 2026 [Reconstructed]

**Worked on:** Assignment 5 and Assignment 6 review. Shivam owned the drafting of the task list and the A6 implementation-plan material; I reviewed before he committed (A5 verified Oct 2, A6 Oct 8). Pushed on the sixteen-task list to make sure my data-engineering tasks (ingestion, reruns, DUA-compliant transport, repo hygiene) were first-class entries with their own IDs, not buried under "misc."

**Decisions:** Agreed on the canonical sixteen-task list that would later anchor the WBS and traceability matrix; agreed that task IDs would persist unchanged through the semester so downstream documents could reference them stably.

**Hours:** 3

**Blockers:** None material.

---

## Week 8 — Oct 12–18, 2026

**Worked on:** D1 / D2 design-diagram iteration and repo organization. Reviewed Shivam's D2 Detailed Design draft before his Oct 14 commit, suggested edits to the case-lifecycle and component-error-path diagrams so they matched the ingestion and rerun flows we'd committed to in the constraints essay. Did a repo cleanup pass and committed on Oct 14 ("Added a few things") — README polish, cross-document link checks, and some housekeeping on the Design_Diagrams folder.

**Decisions:** Component names in D2 would match the component names used in the (then still-draft) Technical Specification exactly, to keep the Week-10 traceability matrix one-to-one with no translation table.

**Hours:** 5

**Blockers:** Keeping the D-level diagrams, requirements, and task list from drifting against each other — easy for one to update without the others following.

---

## Week 9 — Oct 19–25, 2026 [Reconstructed]

**Worked on:** Requirements Document and Tasklist work in preparation for Shivam's Oct 28–30 commit batch (Tasklist, Requirements, Tech Spec). Fed data-engineering requirements in: REQ language around ingestion determinism, pipeline reruns, repo-hygiene controls, and DUA-aligned data handling. Argued for versioning the Requirements Document (v1.0) so downstream documents could pin to a known version.

**Decisions:** Lock Requirements Document at v1.0 before Tech Spec and Test Plan trace against it; any later change requires a version bump, not an in-place edit.

**Hours:** 4

**Blockers:** None material.

---

## Week 10 — Oct 26–Nov 1, 2026 [Reconstructed]

**Worked on:** Technical Specification review. Shivam drafted and committed on Oct 30; my review pass focused on the ingestion/pipeline sections and on the traceability-matrix structure. Checked that every REQ-ID had at least one component mapping and that the component names matched D2. Flagged a few orphans (components with no requirement mapping) and gaps (requirements with no component) that Shivam resolved before the commit.

**Decisions:** Traceability matrix lives in the Technical Specification (not duplicated in the Test Plan or elsewhere); any new row requires both a component and a requirement at insertion time, so orphans can't accumulate.

**Hours:** 5

**Blockers:** None material.

---

## Week 11 — Nov 2–8, 2026 [Reconstructed]

**Worked on:** Test Plan review. Shivam drafted and committed Nov 4; I reviewed for traceability — every TEST-ID had to map back to a REQ-ID and (through the matrix) to a component. Pushed back on a couple of test cases that duplicated coverage without adding independent evidence. Also reviewed the Tech Spec version bump to 1.1 that accompanied the Test Plan commit.

**Decisions:** Test Plan is Version 1.0 pinned against Requirements Document v1.0 and Tech Spec v1.1; later test additions bump the Test Plan version, not the Requirements version.

**Hours:** 4

**Blockers:** None material.

---

## Week 12 — Nov 9–15, 2026

**Worked on:** Heavy week. Submitted Assignment 11 (committed Nov 10). Built the Assignment 12 slide deck (committed Nov 10 as `HepatoFusion_Draft_Deck.pptx` / `.pdf` in the Presentation folder). Reviewed Shivam's Ethics Statement draft before his Nov 11 commit — made sure the AI-use disclosure, security self-audit of git history, and dependency license table were complete and accurate. Pushed for the git-history scan to be explicit evidence in the document (noted as clean across 22 commits at that time) rather than an implicit claim.

**Decisions:** Slide deck organized around a single narrative thread: constraint → requirement → component → test, so the presentation walks the same traceability the documents do. Ethics Statement AI-use disclosure is per-member and specific, not boilerplate.

**Hours:** 6

**Blockers:** Slide-content churn as Dr. Patel sent back feedback the day the draft was due; absorbed the feedback and rebuilt affected slides.

---

## Week 13 — Nov 16–22, 2026

**Worked on:** Presentation week. Rehearsals with Shivam against the run sheet he committed Nov 18. Added the AI-citation disclosures for the deck (committed Nov 18, `updated with AI citation`). Uploaded the final deck PDF (committed Nov 18, `Add files via upload` → `HepatoFusion_Presentation_Final.pdf`). Recorded, rendered, and published the Fall 2026 project presentation video to YouTube; linked it in the README (committed Nov 18, `Add presentation video link to README`, https://youtu.be/goQDQ8QKe7I).

**Decisions:** Record once, publish as unlisted YouTube link embedded in README rather than hosting the MP4 in-repo (file size + versioning concerns). AI-citation disclosures stay in the deck itself, not only in the Ethics Statement, so the audience sees them without a document hunt.

**Hours:** 7

**Blockers:** YouTube processing/upload time on the final video; worked around by uploading early in the day so the link was ready before README commit.

---

## Week 14 — Nov 23–Dec 2, 2026

**Worked on:** Final Design Report assembly (this assignment, A10). Audit of the ten official sections against the repo: README table-of-contents reconciliation, link-checking from a fresh clone, confirming the abstract fits the 400-ASCII-character cap, and confirming every REQ/NFR ID in the Requirements Document maps to a component in D2 and the Technical Specification and to at least one TEST-ID in the Test Plan with no orphans either way. Wrote this notebook and the team/self assessment.

**Decisions:** Where sections 2–8 are already written as standalone documents, the README summarizes and links rather than duplicates, so the single source of truth stays the document itself (prevents stale-copy drift). Label this notebook's reconstructed weeks honestly rather than back-dating.

**Hours:** 6

**Blockers:** None material — this is assembly and reconciliation work, as the assignment prompt describes it.

---

## Total hours

**Weeks 1–14 total: 58 hours.** Breakdown: 2 + 3 + 3 + 3 + 3 + 4 + 3 + 5 + 4 + 5 + 4 + 6 + 7 + 6.

This cross-checks against eight commits I authored before the tagged final-report commit: biography on 9 Sep; repo pass on 14 Oct; Assignments 11 and 12 on 10 Nov; three presentation commits on 18 Nov; and the 2 Dec prep commit (`Assignment sometime before final week`). The `cs5001-final` commit adds this notebook and the ID reconciliation. The count is sparse because most of my work went in as reviews against Shivam's draft commits rather than independent commits — a pattern I intend to change in Spring, see team/self assessment Part B. It also cross-checks against the constraints essay I own, the Fall presentation deck and video I built, and attendance at the biweekly team standups and the advisor meetings with Dr. Patel.

## Summary

My Fall contribution to HepatoFusion was concentrated on three things: (1) enforcing the documentation-only repo policy and the no-PHI / no-WSI / no-DICOM rule from Week 4 onward so the Spring code work starts without a privacy-posture retrofit, (2) owning the data-engineering and pipeline-reliability perspective across the constraints essay, requirements, technical specification, and test plan so my half of the system was first-class in the traceability matrix rather than an afterthought, and (3) building the Fall presentation deliverables (slides, run-sheet review, AI-citation discipline, final video). The visible-in-git-log footprint under-represents the review-and-reconcile work I did against Shivam's commits; that is the single process change I am taking into Spring — commit my own branches so the record matches the contribution.
