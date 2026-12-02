# 10 — Research Methodology

## 1. Epistemological Paradigm & Overall Research Strategy

Because HACKTRACE creates a novel socio-technical artifact (the SECG-backed shared workspace) *and* seeks generalizable empirical knowledge about human-AI collaboration, requirements comprehension, and contestable attribution, we adopt **Design Science Research (DSR)** ([Hevner et al., 2004](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Peffers et al., 2007](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Wieringa, 2014](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)) combined with **Mixed-Methods Empirical Software Engineering** ([Easterbrook et al., 2008](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

Following Peffers et al.'s six-activity DSRM process and Wieringa's engineering/knowledge-question distinction, research proceeds across **four disciplined phases**—with strict gating before implementation:

```mermaid
flowchart LR
    P1["Phase 1: Problem & Literature Foundation<br/>(Current Phase — Complete)"] --> P2["Phase 2: Formative Pre-Implementation Studies<br/>& Benchmark Curation"]
    P2 --> P3["Phase 3: Iterative Artifact Design &<br/>Controlled Lab Studies (Modules A–D)"]
    P3 --> P4["Phase 4: Field Quasi-Experiments in<br/>Course & Open Hackathons"]
    P4 --> P5["Phase 5: Longitudinal Replication &<br/>Archival Dissemination"]
```

---

## 2. Multi-Stage Research Design

### Stage 1 (Pre-Implementation): Formative Ethnography & Gold-Standard Dataset Construction
* **Goal:** Validate design assumptions and resolve URQ-1 through URQ-6 *before* writing production software.
* **Methods:**
  1. *Retrospective Hackathon Corpus Analysis:* Collect anonymized problem statements, Devpost/Git repositories, and team role narratives from past university/public hackathons to quantify template-reuse rates ([Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)) and define realistic episode granularities (URQ-1).
  2. *Formative Interviews & Diary Studies:* Interview former hackathon participants (coders, designers, researchers, novices) and mentors ($N \approx 15$–$25$) on pain points in problem interpretation, pitch justification, and contribution fairness.
  3. *Expert-Annotated Gold-Standard Benchmarks:*
     - **RE Benchmark (Module A):** 20–30 real hackathon problem statements independently annotated by 2–3 SE/RE experts for stated facts, implicit assumptions, stakeholders, FR/NFRs, and ambiguities (computing inter-rater agreement via Cohen's $\kappa$ / Krippendorff's $\alpha$).
     - **Research Traceability Benchmark (Modules B/D):** Curated paper sets paired with claim-verification test suites modeled on ALCE ([Gao et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

### Stage 2 (Controlled Lab Experiments): Mechanism-Level Evaluation
Before deploying the full integrated suite into live high-pressure hackathons, isolate individual module mechanisms in **controlled randomized lab studies** (eliminating field confounds):

1. **Lab Study 1 — Shared Fact/Assumption Separation (RQ1):**
   * *Design:* Between-subjects randomized controlled experiment (3-person teams, $N \approx 24$–$36$ teams / 72–108 participants) completing a 60-minute hackathon problem-framing & architecture-planning task.
   * *Conditions:*
     - **Baseline 1:** Unstructured collaboration + standard single-user AI chat (e.g., ChatGPT/Claude web UI).
     - **Baseline 2:** Shared AI problem decomposition *without* explicit fact-vs-assumption tagging.
     - **Treatment:** HACKTRACE Module A (shared decomposition + explicit `FACT`/`AI_ASSUMPTION` tags + revision ledger).
   * *Why both baselines?* Separates the effect of *AI assistance* from *shared epistemic tagging*.

2. **Lab Study 2 — Research Traceability & Pitch Rigor (RQ2):**
   * *Design:* Randomized controlled evaluation comparing ungrounded LLM pitch drafting vs. Module B+D provenance-enforced synthesis on standardized hackathon problem + paper sets, scored blindly by domain judges/researchers.

3. **Lab Study 3 — Contestable Contribution Attribution & Over-Reliance (RQ3 & RQ4):**
   * *Design:* Controlled vignette/simulated-sprint study adapting [Bansal et al. (2021)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) and [Vasconcelos et al. (2023)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib). Teams reconstruct a simulated mini-sprint containing **deliberately seeded attribution errors** (e.g., template import credited as new feature; non-code research omitted; pair-programming credited to one driver).
   * *Conditions:*
     - **Control:** Raw Git telemetry + standard post-hoc peer survey (CATME-style).
     - **Treatment 1:** AI-reconstructed episodes *without* uncertainty badges or one-click provenance.
     - **Treatment 2:** Full Module C (episodes + uncertainty indicators + one-click provenance + verify/dispute controls).
   * *Key Test:* Does Treatment 2 increase **error catch rate** on seeded errors without causing blind rubber-stamping?

### Stage 3 (Field Quasi-Experiments): Live Hackathon Deployment (RQ3, RQ4, RQ5)
* **Setting:** Course-integrated university hackathons ([Gama et al., 2018a](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Porras et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)) and open campus hackathons (24–48 hours), spanning $\ge 2$ institutions to avoid single-site bias ([Hundhausen et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
* **Design:** Cluster-randomized or stepped-wedge quasi-experiment comparing teams using **HACKTRACE (integrated A–D)** against **Control teams** using standard workflows (GitHub + Discord/Slack + Devpost + Google Docs/ChatGPT + post-event CATME/TEAMMATES).
* **Data Collection:**
  - System interaction telemetry (timestamped edits, verification clicks, dispute actions, vault queries, crunch-time drop-off).
  - Pre/mid/post-event surveys (shared mental model alignment, NASA-TLX workload, procedural/distributive fairness, trust).
  - Stimulated-recall post-hackathon interviews with a stratified subset of coders, non-coders, and mentors.
  - Blinded judge evaluations of final pitches and evidence traceability.

---

## 3. Baseline Comparisons Summary

| Evaluation Domain | Comparison Baselines |
| :--- | :--- |
| **Module A (Problem Framing)** | (1) Unassisted team collaboration; (2) Individual ad-hoc LLM chat; (3) Shared AI summary *without* fact/assumption separation. |
| **Module B & D (Research & Pitch)** | (1) Manual Google Scholar + Docs; (2) Ungrounded LLM prompt; (3) Standard RAG without objective-linking or claim-guards. |
| **Module C (Contribution Intelligence)** | (1) Git/GitHub commit & LOC analytics (Parizi-style); (2) Post-hoc peer survey alone (CATME/TEAMMATES); (3) Multi-source telemetry without contestable episodes (Hundhausen-style baseline). |
| **Integrated Framework (A–D)** | Decoupled commodity hackathon stack (GitHub + Discord/Slack + Google Docs + ChatGPT + Devpost + CATME). |

---

## 4. Reproducibility & Open Science Requirements

To meet ACM Artifact Evaluation and *Empirical Software Engineering* standards:
1. Pre-register hypotheses and primary outcome measures (e.g., OSF) prior to confirmatory field trials.
2. Publish anonymized interaction schemas, prompt templates, evaluation rubrics, expert-annotated RE/citation benchmarks, and analysis scripts (excluding personally identifiable student records and private peer disputes).
3. Log exact LLM model versions, retrieval parameters, and temperature settings for every experimental run.
