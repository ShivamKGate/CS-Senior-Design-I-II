# Design Notebook — Shivam Sinay Kharangate

**Student:** Shivam Sinay Kharangate (sinayksp@mail.uc.edu)  
**Project:** HepatoFusion  
**Teammate:** Nipun Chandra  
**Advisor:** Dr. Kalyani Patel, Department of Pathology and Laboratory Medicine, Cincinnati Children’s Hospital  
**Additional advisors:** Dr. Sangaranjan Ranganathan, Dr. Surya Prasath, Christopher Woods  
**Course:** CS 5001, Fall 2026  
**Role on team:** Pathology CV / multimodal ML; clinical liaison to CCHMC

---

## Week 1 — Aug 24–30, 2026

**Worked on:** Course kickoff and ABET / deliverable schedule review. Talked with Nipun about forming a two-person team (complementary strengths: my pathology CV / CCHMC clinical access; his data-engineering and systems discipline from co-op). Sketched what a “good” senior-design project would need: real clinical partner, clear Fall vs Spring split, and something I could defend scientifically rather than a greenfield web app.

**Decisions:** Form the team with Nipun; prioritize a CCHMC-linked project over a purely campus-internal idea.

**Hours:** 3

**Blockers:** No locked project yet; waiting on advisor availability and a written scope.

---

## Week 2 — Aug 31–Sep 6, 2026

**Worked on:** Brought HepatoFusion forward through my existing UPRISE / CCHMC contact with Dr. Kalyani Patel. Drafted the first Project Description language (Silver/Gold throughput, U-Net baseline metrics, multimodal goal). Confirmed advisor fit: pediatric digital pathology + AI-assisted workflows through April 2027.

**Decisions:** Commit to HepatoFusion as the senior-design project because the pathology backbone already exists (0.96 mean-slide Dice), so Fall can be design/requirements rigor instead of chasing first model numbers.

**Hours:** 4

**Blockers:** Full multimodal vision was larger than two semesters; needed Dr. Patel’s help to say what “done” means for students.

---

## Week 3 — Sep 7–13, 2026

**Worked on:** Professional biography (`Professional_Biography_sinayksp.md`). Co-wrote Project Description with Nipun; added advisor block for Dr. Patel. First alignment meetings on what the documentation repo vs private CCHMC code repo would hold.

**Decisions:** This GitHub repo is **documentation-only**; PHI, WSIs, and DICOM never enter it. Fall deliverable framed as design + traceable requirements, not shipping production code.

**Hours:** 4

**Blockers:** None material beyond calendar coordination with clinic schedules.

---

## Week 4 — Sep 14–20, 2026

**Worked on:** Team Contract roles table (I own WSI / U-Net / clinical liaison; Nipun owns ingestion, reliability, repo hygiene). Got Dr. Patel’s signature path moving (signed 17 Sep). Constraints essay drafting started (`Constraints_Essay_sinayksp.md` / PDF): ethical decision-support framing, PHI isolation, CCHMC DUA, open-source economics, compliance-first trade-off.

**Decisions:** Lock CON-01–CON-05 wording early so later REQ/NFR IDs inherit the same constraint language. Biweekly standups + frequent advisor touchpoints.

**Hours:** 5

**Blockers:** Advisor signature timing around clinical load (resolved 17 Sep).

---

## Week 5 — Sep 21–27, 2026

**Worked on:** User stories, use cases, and acceptance criteria (`User_Stories.md`, committed ~Sep 28). Drafted US-01–US-05 with testable acceptance so Week-10 tests could map without a translation layer. Focused on pathologist helper, outcomes engineer, and PHI gate stories from the clinical side.

**Decisions:** Every story gets explicit acceptance criteria; radiology link story exists in design even if Fall access is uncertain.

**Hours:** 5

**Blockers:** None material.

---

## Week 6 — Sep 28–Oct 4, 2026

**Worked on:** Finished and submitted constraints essay materials. Began Assignment 5/6 task decomposition with Nipun: sixteen-task list, ownership split, pathology-first ordering. Reviewed Nipun’s constraints essay for economic/staged-fusion alignment with mine.

**Decisions:** Staged fusion (reuse pathology features; do not joint-train everything end-to-end this year). Task IDs T1–T16 stay stable for the rest of the semester.

**Hours:** 4

**Blockers:** Early scope still listed too many multimodal “Must” items relative to data we could actually touch.

---

## Week 7 — Oct 5–11, 2026

**Worked on:** Assignment 5/6 drafting — `Tasklist.md`, milestones, effort matrix, WBS, risk register (`Planning/A5_A6_Implementation_Plan.md`). Confirmed 114 h / 114 h split. Marked radiology intake, genomics, integrator, and scorer as iced until modalities exist.

**Decisions:** Ice T15/T16-class multimodal work until M36 rather than pretend December delivers a fused score. Document reassignment plan if T3 overruns.

**Hours:** 6

**Blockers:** Keeping task list, risks, and later D2 from drifting — mitigated by freezing IDs.

---

## Week 8 — Oct 12–18, 2026

**Worked on:** D0/D1/D2 design diagrams. Authored D2 detailed design (component contracts, error catalog, partial-score rule replacing D0 D-06). Peer-review notes. Team meeting prep for model-swappiness and viewer research (QuPath / PathPresenter / ImageScope).

**Decisions:** Component names in D2 must match the forthcoming Technical Specification exactly. Partial-score rule: no number unless pathology + model-ready outcomes + (annotated radiology OR molecular).

**Hours:** 7

**Blockers:** Diagram ↔ prose consistency under time pressure; used peer review to catch mismatches.

---

## Week 9 — Oct 19–25, 2026

**Worked on:** Requirements Document v1.0 drafting (REQ-01–REQ-10, NFR-01–NFR-05, MoSCoW). Incorporated 21 Oct team decisions (REQ-10 swappable `model_version`) and prepared for 29 Oct advisor review. Epic field search entered the Must cleanup story.

**Decisions:** After Dr. Patel’s direction, Must for the academic year = data cleanup/finalization (REQ-05, REQ-06, REQ-09, NFR-02); fused score is Could. Version-pin Requirements at v1.0 before Tech Spec/Test Plan.

**Hours:** 6

**Blockers:** Desire to keep multimodal ambition vs honest access constraints — advisor call resolved it.

---

## Week 10 — Oct 26–Nov 1, 2026

**Worked on:** Technical Specification v1.0 (architecture, I1–I18 boundaries, stack table, constraint consequences, **traceability matrix**). Mapped every REQ/NFR/CON to a D0/D1/D2 component. Nipun reviewed ingestion/gate sections and flagged orphan risks I fixed before commit.

**Decisions:** Traceability matrix lives in the Tech Spec; no blank design cells; Test Case column reserved for Week-10 IDs.

**Hours:** 7

**Blockers:** None material after the Must-set narrowing.

---

## Week 11 — Nov 2–8, 2026

**Worked on:** Test Plan v1.0 (TC-001–TC-016 plus Must expansions TC-005-*, TC-006-*, TC-010-*, TC-015-*). Bumped Tech Spec to v1.1 for expanded Must test columns. Owned review-package / REQ-10 / Epic fixture responsibilities in the owner table.

**Decisions:** Must acceptance criteria for the year require the expanded Must suites to Pass; Could cases may stay Blocked without failing Fall.

**Hours:** 5

**Blockers:** Some fixtures need approved-compute data that cannot live in Git — documented as run-on-share.

---

## Week 12 — Nov 9–15, 2026

**Worked on:** Ethics Statement (privacy table, git-history security self-audit, licenses, AI-use). Draft presentation content with Nipun; prepared materials for Dr. Patel’s deck review. Cross-checked ethics claims against CON/REQ IDs.

**Decisions:** Per-member AI disclosure (not boilerplate). Research-prototype and Silver≠truth remain spoken ethical throughlines.

**Hours:** 6

**Blockers:** Slide content still shifting pending advisor feedback.

---

## Week 13 — Nov 16–22, 2026

**Worked on:** Advisor meeting with Dr. Patel on the draft deck (IHC before radiology; remove PathPresenter from spoken slides; drop radiology US from deck; CCHMC IP wording). Logged feedback in `Presentation/Advisor_Feedback.md` / PDF. Built `Presentation/Run_Sheet.md` (speakers, hand-offs, Q&A owners, rehearsal log). Full-group rehearsals: first pass ~15 minutes (~1:30–2:00/slide); cut-down pass ~10 minutes (~1:00–1:30/slide).

**Decisions:** Accept all advisor slide edits; keep design docs’ iced radiology as Planned, but do not promise it in the Fall talk. Record against the cut-down pacing.

**Hours:** 7

**Blockers:** Stale speaker notes still mentioning PathPresenter / five stories — speak Final PDF wording; notes cleanup still open.

---

## Week 14 — Nov 23–Dec 2, 2026

**Worked on:** Assignment #10 Final Design Report assembly. Rewrote root `README.md` as the ten-section report with TOC, ≤400-character abstract, Section 3 traceability matrix reconciled to Tech Spec v1.1 / Test Plan v1.0, budget (in-kind only), and appendix. Wrote this notebook. Drafted Team/Self Assessment for Canvas (not committed). Confirmed advisor assessment PDF `CS5001_HepatoFusion.pdf` is in-repo for appendix linking. Prepared conference-facing narrative from the Fall design package.

**Decisions:** README summarizes and links rather than duplicating Weeks 2–8 sources of truth. Least-certain design element called out explicitly: multimodal pipeline under one roof — Spring plan is thaw intake/integrator only when real modality files exist on approved storage.

**Hours:** 6

**Blockers:** None material for documentation assembly; Spring execution still blocked on modality file availability and viewer overlay format details.

---

## Total hours

**Weeks 1–14 total: 75 hours.** Breakdown: 3 + 4 + 4 + 5 + 5 + 4 + 6 + 7 + 6 + 7 + 5 + 6 + 7 + 6.

This cross-checks against: primary authorship on Requirements, Technical Specification, Test Plan, D2, Ethics Statement, Advisor Feedback, Run Sheet, and this Final Design Report README; clinical liaison meetings with Dr. Patel; and the Fall presentation rehearsal/recording cycle with Nipun.

## Summary

My Fall contribution centered on (1) clinical liaison and scope honesty with Dr. Patel — cutting an over-ambitious multimodal Must list down to cleanup, gate, cohort index, and helper-path work we can actually access; (2) owning the requirements → design → test traceability spine so Spring can build without re-litigating IDs; and (3) turning that design into a faculty talk and a conference-ready story while keeping PHI out of Git. The decision I am proudest of is narrowing scope to realistic, accessible pieces without pretending a fused score was done. The decision I would revisit earlier is waiting too long to ice radiology in the spoken narrative. The least certain design element remains the full multimodal architecture under one roof; Spring resolves it by implementing iced components only when modality inputs are real, gated, and joinable on approved compute.
