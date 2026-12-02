# 02 — Problem Definition

## 1. Overview of the Academic Problem

Collaborative hackathon teams—spanning university course-integrated hackathons, student competitions, and scientific/civic codefests—operate under extreme temporal compression (typically 24–72 hours), high requirement ambiguity, and multidisciplinary role heterogeneity ([Falk Olesen & Halskov, 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Beretta et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). Despite widespread adoption of hackathons in computing education and innovation ecosystems ([Porras et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Gama et al., 2018a](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), **existing tooling and research treat problem comprehension, literature grounding, solution execution, and individual contribution attribution as disconnected workflows**.

This fragmentation creates four compounding socio-technical failures that undermine both learning outcomes and collaborative equity.

---

## 2. Four Interconnected Socio-Technical Failures

### Failure 1: Unstructured, Divergent Problem Comprehension Under Time Pressure
* **Observed Phenomenon:** Software engineering teams rely heavily on *shared understanding*—both implicit shared mental models and explicit specifications—to coordinate design decisions ([Mathieu et al., 2000](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Glinz & Fricker, 2015](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). In hackathons, teams receive terse or ambiguous challenge prompts and have minimal time for formal requirements elicitation.
* **Consequence:** Members form conflicting interpretations of target users, constraints, and success criteria. When individuals query general-purpose LLMs privately to decode a prompt, the resulting interpretations are unshared, unversioned, and routinely conflate **stated requirements** with **hallucinated assumptions** ([Ronanki et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Arora et al., 2024](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

### Failure 2: Disconnected, Unverified Evidence Grounding
* **Observed Phenomenon:** Teams increasingly rely on generative AI to summarize prior work and justify their proposed architectures during pitches. However, general-purpose LLMs fabricate bibliographic citations at high rates ([Walters & Wilder, 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)) and fail to provide complete citation support roughly 50% of the time in complex long-form synthesis tasks ([Gao et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
* **Consequence:** Teams struggle to connect credible scholarly literature to concrete project objectives, leading to unsubstantiated "novelty" claims, weak technical rationale, and vulnerability to "flashy demo" bias over rigorous problem-solution fit.

### Failure 3: Code-Centric, Unexplained, and Inequitable Contribution Attribution
* **Observed Phenomenon:** Automated assessment tools in computing education and software analytics predominantly mine Git commits, lines of code (LOC), or pull requests ([Gousios et al., 2008](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Parizi et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). Yet empirical research proves that:
  1. GitHub mining misses off-platform work, local merges (~40% of PRs in [Kalliamvakou et al., 2014](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), and qualitative effort complexity ([Lima et al., 2015](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
  2. In hackathons specifically, **only 9.14% of code blobs (~8% LOC)** are newly written during the event, while the rest derives from pre-existing code or libraries ([Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), rendering raw code volume a deeply distorted proxy for effort.
  3. Non-code roles—literature investigation, problem definition, UX design, user testing, documentation, coordination, and presentation—are systematically rendered "invisible" ([Trinkenreich et al., 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Forsgren et al., 2021](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
  4. Conversely, relying purely on end-of-event peer evaluations (e.g., CATME, TEAMMATES) introduces social desirability bias, halo/friendship effects, recall decay, and potential gender or demographic rating disparities ([Ohland et al., 2012](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Williams et al., 2018](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
* **Consequence:** Non-coding and novice team members experience inequitable recognition, while educators and mentors lack transparent, contestable evidence explaining *who* contributed *what* toward *which* project objective ([Warner & Guo, 2017](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Hundhausen et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).

### Failure 4: Loss of End-to-End Traceability in Solution Justification
* **Observed Phenomenon:** Even when teams conduct decent early problem analysis and read relevant papers, those artifacts remain trapped in scattered chat threads, browser tabs, and personal notes. During final pitch preparation, teams reconstruct rationales manually under sleep deprivation.
* **Consequence:** Judges and mentors cannot inspect how a team moved from **problem statement → empirical literature gap → technical objective → team member contribution → final prototype**.

---

## 3. Problem Statement (Formal Academic Framing)

> **Formal Problem Statement:**  
> In time-bounded collaborative software development environments such as hackathons, teams lack an **evidence-grounded, provenance-preserving socio-technical framework** that connects (1) shared, ambiguity-aware problem formulation, (2) traceable academic literature synthesis, and (3) contestable, multi-source individual contribution attribution across both code and non-code work. Existing solutions address these concerns in isolation—providing either event logistics, post-hoc subjective peer ratings, opaque commit analytics, or ungrounded generative AI—resulting in fragmented team mental models, unverifiable pitch claims, and systematically biased recognition of individual contributions.

---

## 4. Boundary Conditions and Analytical Caution

To avoid overclaiming, this problem definition explicitly acknowledges three empirical cautions:

1. **Multi-source correlation is already partially studied in semester-long courses:** Combining GitHub, chat, and peer evaluations has shown promising correlations in 10–15 week undergraduate SE courses ([Buffardi, 2020](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Hundhausen et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Hundhausen et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)). However, **24–72 hour hackathons** exhibit radically compressed timelines, heavy code reuse ([Mahmoud et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), and ad-hoc team formation where semester-long heuristics break down.
2. **AI explanations can backfire:** Simply adding AI explanations to contribution claims or requirement analyses may *increase* human over-reliance rather than improve discernment ([Bansal et al., 2021](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)), unless verification costs are kept low and uncertainty/contestation mechanisms are explicitly engineered ([Vasconcelos et al., 2023](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib); [Alfrink et al., 2022](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
3. **Structured tooling creates time-cost trade-offs:** In a 24–48 hour sprint, any workspace requiring heavy manual data entry risks abandonment. Thus, evidence capture and verification must be lightweight enough to deliver net cognitive and collaborative value.
