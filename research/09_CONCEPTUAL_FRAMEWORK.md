# 09 — Conceptual Framework

## 1. Theoretical Anchoring

HACKTRACE integrates four established theoretical traditions into a single socio-technical conceptual model:

1. **Shared Mental Models & Shared Understanding** ([Mathieu et al., 2000](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Glinz & Fricker, 2015](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)): Externalizing problem decomposition into a shared, versioned artifact turns divergent implicit beliefs into inspectable team specifications.
2. **Provenance Modeling (W3C PROV)** ([Moreau & Groth, 2013](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)): Every claim, requirement, research finding, and contribution episode is modeled as an `Entity` derived from explicit `Activities` and attributed to verifiable `Agents` (human or AI).
3. **Multidimensional Contribution & Non-Code Recognition** ([Forsgren et al., 2021](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Trinkenreich et al., 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)): Contribution intelligence spans Activity, Collaboration, Performance/Outcomes, and Perception across code, research, design, testing, coordination, and communication.
4. **Contestable AI & Cost-Calibrated Explainability** ([Alfrink et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Amershi et al., 2019](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Vasconcelos et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)): AI explanations and uncertainty badges must lower human verification cost and empower participants to confirm, edit, or dispute claims without acting as an automated judge.

---

## 2. Core Data Abstraction: The Shared Evidence-to-Contribution Graph (SECG)

Rather than four siloed tools, HACKTRACE is conceptualized around a single **Shared Evidence-to-Contribution Graph (SECG)** extending W3C PROV with **epistemic status**, **uncertainty**, and **contestation state**:

```mermaid
flowchart TB
    PS["Verbatim Problem Statement<br/>(Immutable Anchor)"] -->|"decomposed into"| PA["Problem Artifacts<br/>Objectives, FR/NFRs, Constraints, Ambiguities<br/>[Tag: Fact | AI_Assumption | Team_Consensus]"]
    RV["Verified Literature Items<br/>DOI, Metadata, Quotes, Limitations<br/>[Tag: Verified_Source | AI_Synthesis]"] -->|"linked via"| GAP["Candidate Research Gaps &<br/>Solution Rationales"]
    PA -->|"aligned to"| OBJ["Shared Project Objectives"]
    GAP -->|"justifies"| OBJ
    EV["Heterogeneous Evidence<br/>1. Activity Logs<br/>2. Self-Reports<br/>3. Peer Context<br/>4. Mentor Notes<br/>5. Project Outcomes"] -->|"synthesized into"| EP["Contribution Episode<br/>[Role Tags: Code / Research / Design / Test / Coord]<br/>[Confidence + Missingness Uncertainty]<br/>[Status: Proposed | Verified | Edited | Disputed]"]
    EP -->|"advances"| OBJ
    PA -->|"feeds"| PE["Module D: Pitch Evidence Assistant<br/>(Traceable Claims + Judge Q&A)"]
    RV -->|"cites"| PE
    GAP -->|"backs"| PE
```

---

## 3. Module-by-Module Conceptual Specification

### Module A — AI Problem Statement Intelligence
* **Immutable Source Anchor:** Original hackathon prompt stored verbatim with timestamp and checksum.
* **Epistemic Partitioning Schema:** Every extracted node (summary, actual problem, stakeholders, objectives, FR, NFR, constraints, deliverables, ambiguities, clarification questions) carries an explicit provenance tag:
  * `EXPLICIT_FACT`: Directly spans verbatim text indices in the original prompt.
  * `AI_INTERPRETATION`: Inferred implication or unstated NFR proposed by AI (visually distinct, never labeled official).
  * `TEAM_CONSENSUS` / `TEAM_DISPUTED`: Collaborative status after member annotations, discussions, and edits.
* **Revision Ledger:** Append-only change log recording who edited or challenged an interpretation, preventing silent requirement drift.

### Module B — Shared Research Vault
* **Structured Literature Entity:** Stores exact bibliographic metadata (title, authors, year, venue, DOI/verified URL, member who added), extracted methodology, key findings, author-identified limitations, problem relevance, solution connection, verbatim quotations with page/section references, and citation keys.
* **Verification Gate (Anti-Fabrication):** All identifiers (DOIs/URLs) must resolve against authoritative registries (e.g., Crossref/OpenAlex/Semantic Scholar) or user-uploaded PDFs before entering the verified vault. Ungrounded LLM bibliographic suggestions are blocked.
* **Claim-to-Source Traceability:** AI-assisted summaries, cross-study comparisons, concept explanations, and candidate gaps must attach inline span references to verified vault entries. Candidate gaps carry an explicit disclaimer (*"Candidate gap within team vault — not exhaustively validated across all literature"*).

### Module C — Contribution Intelligence
* **Five Heterogeneous Evidence Channels:**
  1. *Project Activity:* Git commits/PRs (filtered against pre-existing boilerplate/imported templates per [Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), workspace edits in Modules A/B/D, design/test artifacts.
  2. *Participant-Provided Information:* Lightweight episode check-ins, offline work declarations (e.g., whiteboarding, user interviews, pitch rehearsals), and role annotations.
  3. *Peer Context:* Lightweight peer acknowledgments/confirmations tied to specific episodes or objectives rather than abstract end-of-event popularity scores.
  4. *Mentor & Faculty Observations:* Timestamped coaching notes and diagnostic observations from authorized hackathon mentors.
  5. *Project Outcomes:* Deliverable milestones achieved (working module, validated research rationale, test suite, pitch deck).
* **Episode Reconstruction Pipeline:**
  * *Step 1 (Temporal & Semantic Clustering):* Groups heterogeneous signals occurring within bounded work windows around shared files, vault papers, or Module A objectives into candidate **Contribution Episodes** (e.g., *"Investigated 4 papers on federated learning privacy & defined Objective O3 constraints"* or *"Refactored auth middleware & resolved integration blocker"*).
  * *Step 2 (Multi-Role Tagging):* Assigns non-exclusive contribution facets (`Problem Framing`, `Research`, `Architecture/Code`, `Design/UX`, `Testing/QA`, `Coordination`, `Documentation/Pitch`).
  * *Step 3 (Uncertainty & Blind-Spot Representation):* Each episode computes an explicit **Confidence & Coverage Profile** (e.g., `High: Corroborated by repo diff + peer confirmation`, `Low/Uncertain: Single self-report only; off-platform work`, or `Warning: Bulk commit consistent with template import`).
  * *Step 4 (Human-Readable Explanation + One-Click Provenance):* Following [Vasconcelos et al. (2023)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib), clicking any episode claim opens the exact underlying evidence cards (diff summary, vault entry, peer note) so verification takes seconds rather than minutes.
  * *Step 5 (Contestable Verification Loop):* Participants can **Verify**, **Annotate/Correct** (e.g., *"Paired with Priya on API design; she led schema architecture"*), or **Dispute** an episode. Unresolved disputes are preserved transparently as dual perspectives rather than overwritten by AI.
* **Authorized Mentor View:** Mentors assigned to the hackathon inspect team-level objective coverage and verified/disputed episode narratives to tailor coaching—never numeric individual leaderboards.

### Module D — AI Pitch Evidence Assistant
* **Closed-Loop Synthesis:** Queries *only* Module A (verified problem objectives/constraints) and Module B (verified vault items/quotations) to draft structured pitch sections: problem background, importance evidence, existing solution comparisons, candidate research-backed gaps, approach justification, technical rationale, formatted citations, and simulated judge Q&A.
* **Strict Claim Guard:** Every factual sentence in generated pitch outlines or judge Q&A answers requires a graph edge to Module A or B. Any sentence lacking a verifiable edge is automatically flagged `[UNVERIFIED — REQUIRES SOURCE OR REMOVAL]` and prevented from presenting as an established fact.

---

## 4. Expected Architectural Properties vs. Untested Hypotheses

| Property | Design Mechanism | Empirical Status |
| :--- | :--- | :--- |
| Zero citation fabrication in Module D | Registry-verified vault gate + closed-corpus RAG | Engineering invariant (needs adversarial red-teaming) |
| Fact vs. AI assumption separation | Explicit epistemic tags + prompt-span anchoring | Design invariant; *comprehension impact is a hypothesis (RQ1)* |
| Non-code visibility | Multi-channel episodes across Modules A, B, D + self/peer logs | Design capability; *equity/fairness impact is a hypothesis (RQ3, RQ4)* |
| Over-reliance reduction | Low-cost provenance drawers + explicit uncertainty + contestation | *Testable hypothesis (RQ4)* — could fail if users ignore warnings |
| Acceptable hackathon overhead | Lightweight clustering + passive workspace capture | *Testable hypothesis (RQ5)* — risk of crunch-time abandonment |
