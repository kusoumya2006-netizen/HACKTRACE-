# 03 — Research Questions & Critical Refinement

## 1. Evaluation of Preliminary Research Questions (RQ1–RQ5)

Before committing to empirical studies, each preliminary research question was audited against three publication standards in Empirical Software Engineering, Computing Education Research (CER), and HCI/CSCW ([Easterbrook et al., 2008](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)):
1. **Focus:** Is the scope narrow enough to investigate within bounded studies without conflating distinct mechanisms?
2. **Measurability:** Are constructs operationalizable via validated instruments, objective ground-truth rubrics, or systematic behavioral measures?
3. **Publishability:** Does the question ask something genuinely unresolved in peer-reviewed literature rather than re-proving an established result or asking a tautological "does our tool work?" question?

### Diagnostic Audit Table

| Preliminary RQ | Audit Verdict | Critical Critique | Action Taken |
| :--- | :--- | :--- | :--- |
| **RQ1:** *How do existing systems and academic approaches support problem statement comprehension and requirement identification in collaborative project environments?* | **Too broad; descriptive** | Useful as a **literature/landscape sub-question** for the formative study, not as an empirical evaluation RQ on its own. "Collaborative project environments" spans industrial Agile to hackathons. | **Refined into RQ1 (Formative/Design):** Focused on *shared AI-assisted problem decomposition with fact/assumption separation* and its measurable effect on team alignment and requirement comprehension in hackathon sprints. |
| **RQ2:** *How can academic research evidence be organised and connected to project objectives to support evidence-based solution development?* | **Design-only; lacks outcome metric** | Asking "how can X be organized" yields an architectural description, not a falsifiable empirical finding unless paired with traceability accuracy and solution-justification impact. | **Refined into RQ2:** Evaluates *claim-to-source provenance and objective linking* on citation faithfulness, hallucination suppression, and pitch justification quality. |
| **RQ3:** *How can heterogeneous project evidence be reconstructed into explainable individual contribution episodes?* | **Strong core engineering/modeling question, needs boundary** | Needs explicit operationalization of "meaningful episode," heterogeneous source fusion (including non-code work), and uncertainty representation—and must avoid implying AI determines ground truth. | **Refined into RQ3:** Investigates *episode reconstruction fidelity, non-code coverage, and explanation calibration* across heterogeneous hackathon artifacts. |
| **RQ4:** *How can participant verification and evidence provenance improve transparency and perceived fairness in contribution attribution?* | **Highly publishable (CSCW/TOCE/ICER)** | Strongest socio-technical RQ. Crucially, following [Bansal et al. (2021)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) and [Vasconcelos et al. (2023)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib), it must also test whether explanations/provenance reduce *automation bias* or merely induce rubber-stamping, and whether verification creates gaming or social friction. | **Refined into RQ4:** Explicitly tests *contestable verification, provenance transparency, perceived fairness, and verification effort/over-reliance trade-offs*. |
| **RQ5:** *Can integrating problem understanding, research evidence and contribution intelligence improve collaborative hackathon workflows?* | **Overly broad ("can it improve")** | Binary yes/no questions ("Can X improve workflows?") are weak in peer review unless tied to specific workflow outcomes, baseline comparisons, and *cognitive overhead* trade-offs. | **Refined into RQ5 (Integrative Trade-off RQ):** Evaluates *end-to-end workflow utility vs. cognitive/time overhead* in time-bounded hackathons compared against standard baseline toolchains. |

---

## 2. Refined, Publishable Research Questions

### RQ1 — Shared Problem Comprehension & Alignment (Module A)
> **RQ1:** *To what extent does a shared, versioned AI problem-decomposition workspace—explicitly separating stated requirements from AI assumptions—improve requirement identification accuracy and team mental-model alignment during early hackathon problem framing compared to individual LLM prompting or unstructured collaboration?*

* **Constructs & Metrics:** Requirement recall/precision against expert rubric; ambiguity detection rate; inter-member shared-mental-model convergence score; assumption-error catch rate.
* **Primary Venues:** ICSE-SEET, ITiCSE, Requirements Engineering / HCI.

### RQ2 — Evidence-Grounded Research Traceability & Pitch Justification (Modules B & D)
> **RQ2:** *How does linking a shared research vault directly to project objectives affect (a) research claim traceability and citation faithfulness, and (b) the evidence-backed rigor of team pitch justifications compared to ungrounded LLM assistance?*

* **Constructs & Metrics:** Claim-level citation precision & recall (adapted from ALCE; [Gao et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)); citation fabrication rate; judge/expert rubric scores for problem grounding and technical rationale.
* **Primary Venues:** ACM CSCW, CHI, Empirical Software Engineering.

### RQ3 — Heterogeneous Contribution Episode Reconstruction (Module C — Technical/Modeling)
> **RQ3:** *To what extent can heterogeneous evidence streams (version control, workspace edits, self-reports, peer context, and mentor notes) be reconstructed into objective-linked individual contribution episodes with calibrated uncertainty, and how well do these episodes capture non-code contributions compared to repository-only metrics?*

* **Constructs & Metrics:** Episode reconstruction precision/recall against retrospective ground-truth logs & stimulated-recall interviews; non-code contribution coverage rate; uncertainty calibration (Brier/ECE or qualitative confidence alignment).
* **Primary Venues:** Empirical Software Engineering, ACM TOCE, IEEE ToE.

### RQ4 — Contestable Verification, Fairness & Automation Bias (Module C — Socio-Technical)
> **RQ4:** *How do participant verification mechanisms (confirm, edit, dispute) paired with evidence provenance and uncertainty indicators affect perceived recognition fairness, attribution transparency, and critical error detection (vs. blind AI acceptance) among hackathon teammates and mentors?*

* **Constructs & Metrics:** Organizational/distributive/procedural fairness scales; contestation/edit rate on seeded or natural attribution errors (testing over-reliance per [Bansal et al., 2021](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)); mentor diagnostic utility; time/cognitive cost of verification.
* **Primary Venues:** ACM CSCW, ACM CHI, ACM ICER, ACM TOCE.

### RQ5 — Integrative Framework Value vs. Temporal Overhead (End-to-End Lifecycle)
> **RQ5:** *What are the workflow benefits and cognitive/time-cost trade-offs of integrating problem framing (Module A), literature evidence (Module B), contribution attribution (Module C), and pitch synthesis (Module D) in 24–72 hour hackathons relative to decoupled commodity tools?*

* **Constructs & Metrics:** NASA-TLX cognitive load; time allocation across hackathon phases; end-to-end artifact traceability completeness; team abandonment/adoption rates across hackathon hours.
* **Primary Venues:** ACM CSCW, ICSE-SEET, IEEE FIE.

---

## 3. Traceability Mapping: Preliminary vs. Refined RQs

```mermaid
flowchart LR
    O1["Prelim RQ1: Problem comprehension"] --> R1["Refined RQ1: Shared fact/assumption separation & alignment"]
    O2["Prelim RQ2: Research evidence & objectives"] --> R2["Refined RQ2: Provenance, citation faithfulness & pitch rigor"]
    O3["Prelim RQ3: Heterogeneous episode reconstruction"] --> R3["Refined RQ3: Multi-source fusion, non-code coverage & uncertainty"]
    O4["Prelim RQ4: Verification, transparency & fairness"] --> R4["Refined RQ4: Contestability, fairness & anti-overreliance"]
    O5["Prelim RQ5: Integrated workflow impact"] --> R5["Refined RQ5: Integration gains vs. time/cognitive overhead"]
```

---

## 4. Record of Unresolved Research Questions (Open Agenda)

Per Working Rule 12, the following open questions remain unresolved and require formative pre-implementation investigation before locking architectural choices:

1. **URQ-1 (Granularity of "Contribution Episode"):** What temporal and semantic boundary defines a "meaningful contribution episode" in a 36-hour hackathon (e.g., 15-minute burst vs. objective milestone), and do different roles (coder vs. researcher vs. designer) require different episode granularities?
2. **URQ-2 (Verification Friction vs. Temporal Collapse):** During the final 6 hours of a hackathon ("crunch time"), will participants abandon contribution verification and research vault tagging due to deadline pressure?
3. **URQ-3 (Asymmetric Peer Dispute Resolution):** When two teammates dispute an attribution episode (e.g., co-authored architecture vs. implementation), how should the system represent unresolved disagreement without functioning as an adversarial tribunal?
4. **URQ-4 (Pre-Hackathon Code & Template Contamination):** Given that ~91% of hackathon repository blobs may originate outside the event ([Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), how reliably can episode reconstruction distinguish new hackathon problem-solving from imported boilerplates or starter kits?
5. **URQ-5 (AI Prompting as Contribution):** When a team member uses an AI assistant heavily to generate code or prose, how should human intellectual steering vs. AI generation be framed within contribution episodes?
6. **URQ-6 (Cultural & Institutional Transferability):** Do disclosure norms around contribution visibility and peer contestation differ significantly between Western university hackathons, East Asian/South Asian engineering hackathons, and corporate internal hackathons?
