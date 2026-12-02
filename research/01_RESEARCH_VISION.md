# 01 — Research Vision

## 1. Identity and Core Philosophy

**Project Name:** HACKTRACE  
**Core Philosophy:** **Build Together. Be Recognised. Grow Together.**

HACKTRACE is conceived as a research-oriented, shared intelligence workspace spanning the full hackathon lifecycle—from initial problem framing and literature investigation through solution construction, individual contribution documentation, and evidence-backed pitch preparation.

Rather than functioning as a generic conversational AI wrapper, a Kanban task board, or a commit-counting activity monitor, HACKTRACE investigates a unified socio-technical proposition:

> **Proposed Research Positioning (Hypothesis):**  
> *HACKTRACE: An Evidence-Grounded, Context-Aware Intelligence Framework for Collaborative Hackathon Teams.*

> **Central Research Proposition (Untested Hypothesis):**  
> Integrating shared AI-assisted problem comprehension, traceable academic research synthesis, and participant-verified, multi-source contribution episode attribution improves team alignment, solution justification rigor, and perceived recognition fairness in time-bounded collaborative hackathon environments.

In accordance with rigorous scientific inquiry, this proposition is treated strictly as a **falsifiable hypothesis** rather than a foregone conclusion. Empirical evaluation may reveal that an integrated workspace improves traceability and fairness—or, conversely, that it introduces excessive cognitive overhead during 24–48 hour time-bounded sprints (cf. cognitive cost-benefit findings in [Vasconcelos et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) and human-AI performance losses in [Vaccaro et al., 2024](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

---

## 2. Why Hackathons as a Socio-Technical Research Domain?

Empirical research over the past decade has established hackathons as consequential sites for software engineering education, rapid prototyping, open innovation, and newcomer onboarding ([Falk Olesen & Halskov, 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Porras et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Nolte et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). However, hackathons compress multi-month software engineering processes into 24 to 72 hours, amplifying four structural tensions:

1. **Compressed Problem Formulation:** Teams frequently jump straight to coding before reaching shared mental models of ambiguous problem statements, producing brittle scopes and misaligned prototypes ([Beretta et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Glinz & Fricker, 2015](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
2. **Evidence-Free Solution Claims:** Pitch decks and prototypes routinely assert novelty or real-world impact without verifiable grounding in prior academic literature or empirical benchmarks, exposing teams to "flashy demo" bias during judging ([Medina Angarita & Nolte, 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
3. **Invisible & Skewed Contribution Recognition:** Existing repository mining focuses heavily on commits and lines of code ([Gousios et al., 2008](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Kalliamvakou et al., 2014](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), systematically erasing non-code contributions (research, problem framing, UI/UX design, testing, coordination, pitch preparation) and ignoring that only ~9.14% of code blobs in hackathon repos are written fresh during the event ([Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Trinkenreich et al., 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
4. **Post-Event Fragility & Exclusion:** Lack of transparent contribution records and structured problem/research artifacts contributes to low post-hackathon continuation and discourages novices or non-coding contributors ([Warner & Guo, 2017](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Nolte et al., 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

---

## 3. Architectural Pillars: The Four Core Modules

HACKTRACE's conceptual architecture integrates four interdependent modules across a single shared team workspace:

| Module | Name | Primary Purpose | Core Integrity / Epistemic Guardrail |
| :--- | :--- | :--- | :--- |
| **Module A** | **AI Problem Statement Intelligence** | Shared, versioned decomposition of official hackathon prompts into plain-language summaries, stakeholders, objectives, FR/NFRs, constraints, deliverables, and ambiguities. | Preserves verbatim prompt; strictly separates **explicitly stated facts** from **AI interpretations/assumptions**; maintains team revision history. |
| **Module B** | **Shared Research Vault** | Team-wide scholarly repository supporting DOIs, papers, technical reports, datasets, standards, structured extraction, cross-study comparison, and objective linking. | Zero-fabrication policy; every generated research claim linked to verified source passages/page refs; distinguishes verified metadata from AI synthesis. |
| **Module C** | **Contribution Intelligence** | Context-aware reconstruction of individual **contribution episodes** from heterogeneous evidence (activity logs, self-reports, peer context, mentor notes, outcomes) linked to project objectives. | **Non-punitive, contestable design:** never equates commits with value; never ranks by volume/time; no covert monitoring; AI is assistant only; recognizes non-code labor; represents uncertainty. |
| **Module D** | **AI Pitch Evidence Assistant** | Synthesizes Module A (problem/objectives) and Module B (verified literature) to prepare evidence-backed problem backgrounds, solution comparisons, gap rationales, and judge Q&A. | Every factual or comparative pitch claim must maintain a clickable provenance chain to Module A or Module B sources; unsupported claims are blocked or flagged. |

---

## 4. Explicit Non-Goals (Scope Boundaries)

To preserve a defensible academic identity and avoid collapsing into commodity tooling, HACKTRACE explicitly rejects four anti-patterns:

1. **Not a Generic AI Chatbot:** Unstructured single-user chat encourages isolated prompting, hidden assumptions, and hallucinated citations ([Walters & Wilder, 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). Every AI output in HACKTRACE is a **shared, inspectable, versioned team artifact**.
2. **Not a Generic Project Management Dashboard:** HACKTRACE does not seek to replace Jira, Linear, or Trello for sprint burndowns. Its unit of coordination is *problem objectives and evidence links*, not ticket velocity.
3. **Not a GitHub Activity Leaderboard or Surveillance Tool:** Equating commit counts or active hours with individual worth violates both empirical software engineering evidence ([Forsgren et al., 2021](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Lima et al., 2015](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)) and educational ethics.
4. **Not an Automated Grading Authority:** Following contestable AI principles ([Alfrink et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Vaccaro et al., 2019](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), HACKTRACE assists reflection, mentor visibility, and fair recognition; humans retain interpretive and evaluative authority.

---

## 5. Lifecycle Flow Across a Hackathon

```mermaid
flowchart LR
    P["Official Problem Statement"] --> A["Module A: Shared Problem Intelligence<br/>(Facts vs. Assumptions + Objectives)"]
    A --> B["Module B: Shared Research Vault<br/>(Verified Papers, Gaps & Citations)"]
    A --> C["Module C: Contribution Intelligence<br/>(Heterogeneous Episodes -> Objectives)"]
    B --> C
    A --> D["Module D: Pitch Evidence Assistant<br/>(Traceable Rationale & Judge Q&A)"]
    B --> D
    C --> M["Authorized Mentor & Peer Verification<br/>(Transparent, Contestable Attribution)"]
```

---

## 6. Target Beneficiaries & Stakeholders

- **Student & Novice Hackathon Teams:** Gain scaffolded problem comprehension, literature literacy, and fair recognition across technical and non-technical roles ([Warner & Guo, 2017](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Porras et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
- **Faculty & Course Instructors (Course-Integrated Hackathons / Capstones):** Obtain provenance-backed visibility into individual process and objective alignment without relying solely on raw Git counts or biased end-of-term peer surveys ([Hundhausen et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Gama et al., 2018a](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
- **Hackathon Mentors:** Quickly diagnose whether a team has understood the problem, grounded its approach, or left critical gaps unaddressed ([Nolte et al., 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
- **Hackathon Judges & Organizers:** Receive traceable, evidence-backed pitch rationales rather than unsubstantiated claims.
