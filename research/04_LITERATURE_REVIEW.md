# 04 — Systematic Literature Review

> **Epistemic Transparency Notice:** Every publication in this review was verified via bibliographic search against publisher/repository records (ACM DL, IEEE Xplore, SpringerLink, Taylor & Francis, Nature/Scientific Reports, ACL Anthology, arXiv, and official academic repositories). In strict compliance with Working Rule 13, **peer-reviewed research** is separated from **books/standards**, **preprints**, and **product/technical documentation**. Where full-text PDFs could not be directly parsed, only verified metadata, datasets, sample sizes, findings, and limitations from publisher/author summaries are recorded, and unverified details are explicitly marked as *not directly verified from full text*.

---

## Classification of Reviewed Sources

| Evidence Tier | Count | Examples in Corpus |
| :--- | :--- | :--- |
| **Tier 1: Peer-Reviewed Journals & Conferences** | 28 | *Empirical Software Engineering*, *ACM TOCE*, *CSCW / PACMHCI*, *CHI*, *ICER*, *SIGCSE*, *ITiCSE*, *DIS*, *MSR*, *EMNLP*, *IEEE Software*, *IEEE TEM*, *MISQ*, *JMIS*, *Nature Human Behaviour*, *Scientific Reports* |
| **Tier 2: Peer-Reviewed Books / Scholarly Standards** | 3 | [Moreau & Groth (2013)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib), [Wieringa (2014)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib), [Easterbrook et al. (2008)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) |
| **Tier 3: Non-Peer-Reviewed Preprints** | 2 | [Zadenoori et al. (2025, arXiv)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib), [Skarlinski et al. (2024, arXiv)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) |
| **Tier 4: Product / Platform Documentation** | — | Covered separately in [06_COMPETITOR_ANALYSIS.md](file:///Users/kumarsubramanian/Downloads/hackerank/research/06_COMPETITOR_ANALYSIS.md) (Devpost, HackHQ, FeedbackFruits, SourceCred, Coordinape, Pluralsight Flow, Elicit, Consensus, NotebookLM, ChatPRD, ReqView). |

---

## Stream 1: Hackathon Collaboration, Outcomes, and Computing Education

### Paper 1.1 — Falk Olesen & Halskov (2020)
1. **Exact Title:** *10 Years of Research With and On Hackathons*
2. **Authors:** Jeanette Falk Olesen and Kim Halskov
3. **Publication Year:** 2020
4. **Publication Venue:** *Proceedings of the 2020 ACM Designing Interactive Systems Conference (DIS '20)*, pp. 1073–1088 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/3357236.3395543](https://doi.org/10.1145/3357236.3395543)
6. **Research Problem:** How have hackathons been conceptualized, studied, and motivated across a decade of HCI, design, and software research?
7. **Methodology:** Systematic literature review and thematic/taxonomic synthesis.
8. **Dataset & Sample Size:** Corpus of **381 peer-reviewed publications** spanning 10 years up to 2020.
9. **Key Findings:** Classifies work into two streams (*research WITH hackathons* vs. *research ON hackathons*) and three core motivations: structuring learning, structuring processes, and enabling participation.
10. **Limitations:** Database/keyword boundary bias; heavy skew toward CS/HCI/SE tech-centric hackathons; pre-2020 snapshot predating widespread AI-assisted and hybrid post-COVID formats.
11. **Relevance to HACKTRACE:** Establishes HACKTRACE as both *research ON hackathons* (contribution equity, problem framing) and *research WITH hackathons* (using events to evaluate human-AI collaboration).
12. **Implications for Research Gap:** Confirms extensive research on hackathon formats and motivations, while showing scarce work on integrated socio-technical workspaces combining problem framing, literature synthesis, and contribution provenance.

### Paper 1.2 — Medina Angarita & Nolte (2020)
1. **Exact Title:** *What Do We Know About Hackathon Outcomes and How to Support Them? – A Systematic Literature Review*
2. **Authors:** Maria Angelica Medina Angarita and Alexander Nolte
3. **Publication Year:** 2020
4. **Publication Venue:** *Collaboration Technologies and Social Computing (CollabTech 2020)*, Springer LNCS vol. 12324, pp. 50–64 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1007/978-3-030-58157-2_4](https://doi.org/10.1007/978-3-030-58157-2_4)
6. **Research Problem:** What outcomes do hackathons produce beyond prototypes, and which event design features support them?
7. **Methodology:** Systematic literature review.
8. **Dataset & Sample Size:** Peer-reviewed hackathon studies (exact final included paper count not verified from full text; cross-referenced in secondary summaries).
9. **Key Findings:** Maps hackathon outcomes beyond code (learning, networking, community expansion, civic/social impact) and identifies structural design aspects; notes over-emphasis on immediate artifacts vs. sustainability and non-tangible outcomes.
10. **Limitations:** Reliance on single-event case studies in primary literature; under-reporting of long-term continuation and rigorous outcome metrics.
11. **Relevance to HACKTRACE:** Supports Module C's recognition of learning, research, and coordination outcomes beyond shipped code, and Module D's focus on substantive justification over superficial demo polish.
12. **Implications for Research Gap:** Highlights lack of tooling to capture non-code, learning, and conceptual outcomes during events.

### Paper 1.3 — Nolte et al. (2018)
1. **Exact Title:** *You Hacked and Now What? – Exploring Outcomes of a Corporate Hackathon*
2. **Authors:** Alexander Nolte, Ei Pa Pa Pe-Than, Anna Filippova, Christian Bird, Steve Scallen, and James D. Herbsleb
3. **Publication Year:** 2018
4. **Publication Venue:** *Proceedings of the ACM on Human-Computer Interaction (PACMHCI)*, Vol. 2, CSCW, Article 129 (Peer-reviewed journal/conference)
5. **DOI / URL:** [https://doi.org/10.1145/3274398](https://doi.org/10.1145/3274398)
6. **Research Problem:** What happens to corporate hackathon projects after the event ends, and what factors govern continuation vs. abandonment?
7. **Methodology:** Qualitative multiple-case study using semi-structured interviews, observations, and project artifact/repository analysis.
8. **Dataset & Sample Size:** **5 hackathon teams** within a single large enterprise.
9. **Key Findings:** Continuation is rare without post-event ownership and organizational alignment; primary realized value often lies in individual learning, skill building, networking, and cross-functional alignment rather than immediate productization.
10. **Limitations:** Single-company corporate context; limited post-event tracking window; qualitative self-report biases.
11. **Relevance to HACKTRACE:** Demonstrates why documenting individual learning, rationale, and ownership during the hackathon matters even when prototypes are not directly shipped.
12. **Implications for Research Gap:** Shows organizational/artifact handoff gaps—problem rationale and contribution records are rarely preserved for post-event continuity.

### Paper 1.4 — Pe-Than et al. (2019)
1. **Exact Title:** *Designing Corporate Hackathons With a Purpose: The Future of Software Development*
2. **Authors:** Ei Pa Pa Pe-Than, Alexander Nolte, Anna Filippova, Christian Bird, Steve Scallen, and James D. Herbsleb
3. **Publication Year:** 2019
4. **Publication Venue:** *IEEE Software*, Vol. 36, No. 1, pp. 15–22 (Peer-reviewed magazine/journal)
5. **DOI / URL:** [https://doi.org/10.1109/MS.2018.2885351](https://doi.org/10.1109/MS.2018.2885351)
6. **Research Problem:** How should organizers intentionally design hackathons to achieve specific ideation, learning, or engineering goals?
7. **Methodology:** Design synthesis grounded in empirical observations of corporate hackathons.
8. **Dataset & Sample Size:** Synthesizes prior empirical corporate hackathon field studies (specific count not separated from parent studies in summary).
9. **Key Findings:** Connects pre-event preparation, goal clarity, team composition, and post-event follow-through to purposeful hackathon outcomes.
10. **Limitations:** Focused on corporate software contexts; prescriptive design guidance rather than controlled A/B evaluation.
11. **Relevance to HACKTRACE:** Validates that purposeful problem framing (Module A) and structured alignment (Modules C–D) are critical levers rather than optional overhead.
12. **Implications for Research Gap:** Identifies need for lightweight pre-event and in-event scaffolding tools.

### Paper 1.5 — Nolte, Hayden, & Herbsleb (2020)
1. **Exact Title:** *How to Support Newcomers in Scientific Hackathons – An Action Research Study on Expert Mentoring*
2. **Authors:** Alexander Nolte, Linda Bailey Hayden, and James D. Herbsleb
3. **Publication Year:** 2020
4. **Publication Venue:** *Proceedings of the ACM on Human-Computer Interaction*, Vol. 4, CSCW1, Article 25, pp. 1–23 (Peer-reviewed)
5. **DOI / URL:** [https://doi.org/10.1145/3392830](https://doi.org/10.1145/3392830)
6. **Research Problem:** How can dedicated expert mentoring support technical novices and newcomers in scientific hackathons?
7. **Methodology:** Action research study designing and evaluating an embedded mentoring intervention.
8. **Dataset & Sample Size:** **3 scientific hackathon teams** paired with **3 dedicated community expert mentors**.
9. **Key Findings:** Dedicated mentors acting as learning-oriented facilitators (prioritizing realistic early milestones, team ownership, and social integration over doing the work) increased participant satisfaction and intent to remain in the scientific community.
10. **Limitations:** Small sample (3 teams, 3 mentors); single scientific domain; outcomes sensitive to individual mentor styles.
11. **Relevance to HACKTRACE:** Directly informs Module C's "authorised mentor visibility" and Module A's early scoping/clarification support so mentors can diagnose comprehension gaps quickly.
12. **Implications for Research Gap:** Mentors lack shared diagnostic views of team problem understanding and member contributions.

### Paper 1.6 — Mahmoud et al. (2022)
1. **Exact Title:** *One-off events? An empirical study of hackathon code creation and reuse*
2. **Authors:** Ahmed Samir Imam Mahmoud, Tapajit Dey, Alexander Nolte, Audris Mockus, and James D. Herbsleb
3. **Publication Year:** 2022
4. **Publication Venue:** *Empirical Software Engineering*, Vol. 27, No. 7, Article 167 (Peer-reviewed journal)
5. **DOI / URL:** [https://doi.org/10.1007/s10664-022-10201-x](https://doi.org/10.1007/s10664-022-10201-x)
6. **Research Problem:** How much code in hackathon projects is actually created during the event, and is that code reused afterward?
7. **Methodology:** Large-scale repository mining via World of Code (WoC) + Generalized Additive Models + 3-group participant/OSS developer surveys.
8. **Dataset & Sample Size:** **22,183 hackathon projects** scraped from Devpost and mapped to World of Code blobs/authors (exact survey sub-sample counts not verified from full text).
9. **Key Findings:** Only **9.14% of code blobs** (~**8% of LOC**) in hackathon repositories are created fresh during the event; ~**33%** of hackathon-created code is later reused; reuse increases with team size, number of technologies, and open-source licensing.
10. **Limitations:** Blob-level SHA-1 tracking misses minor refactorings; Devpost/GitHub bias excludes private/corporate hackathons; noisy boundary between pre-existing boilerplate and event-time commits.
11. **Relevance to HACKTRACE:** **Crucial empirical refutation of commit/LOC-based hackathon grading.** If >90% of repository code predates the event, naive Git metrics massively misattribute contribution.
12. **Implications for Research Gap:** Demonstrates why hackathon contribution attribution requires episode context and provenance separating imported templates from new intellectual effort.

### Paper 1.7 — Beretta, Obwegeser, & Bauer (2022)
1. **Exact Title:** *An Exploration of Hackathons as Time Intense and Collaborative Forms of Crowdsourcing*
2. **Authors:** Michela Beretta, Nikolaus Obwegeser, and Stefan Bauer
3. **Publication Year:** 2022
4. **Publication Venue:** *IEEE Transactions on Engineering Management* (Peer-reviewed journal)
5. **DOI / URL:** [https://doi.org/10.1109/TEM.2022.3174712](https://doi.org/10.1109/TEM.2022.3174712)
6. **Research Problem:** How do structural hackathon design practices shape collaborative crowdsourcing outcomes under severe time pressure?
7. **Methodology:** Empirical exploration of hackathon design practices (exact dataset/sample size not directly verified from full text).
8. **Dataset & Sample Size:** *Not directly verified from full text.*
9. **Key Findings:** Identifies **problem formulation** as a foundational structural design practice governing interdisciplinary collaboration quality, technical feasibility, and prototype co-creation under extreme time constraints.
10. **Limitations:** Focuses primarily on corporate/open-innovation crowdsourcing structures; full-text methodological details require direct retrieval.
11. **Relevance to HACKTRACE:** Provides theoretical backing for Module A (structured problem formulation as a determinant of downstream prototype quality).
12. **Implications for Research Gap:** Reinforces the need to operationalize problem formulation support inside team tooling rather than leaving it ad-hoc.

### Paper 1.8 — Porras et al. (2018)
1. **Exact Title:** *Hackathons in Software Engineering Education – Lessons Learned from a Decade of Events*
2. **Authors:** Jari Porras, Jayden Khakurel, Jouni Ikonen, Ari Happonen, Antti Knutas, Antti Herala, and Olaf Drögehorn
3. **Publication Year:** 2018
4. **Publication Venue:** *Proceedings of the 2nd International Workshop on Software Engineering Education for Millennials (SEEM '18)*, pp. 40–47 (Peer-reviewed workshop)
5. **DOI / URL:** [https://doi.org/10.1145/3194779.3194783](https://doi.org/10.1145/3194779.3194783)
6. **Research Problem:** What pedagogical lessons emerge from integrating hackathons and code camps into software engineering curricula?
7. **Methodology:** Longitudinal retrospective synthesis across a decade of academic intensive events (approx. 2007–2017).
8. **Dataset & Sample Size:** Multi-cohort academic intensive events at LUT University (Finland) and partner institutions (exact total $N$ across all cohorts not directly verified from full text).
9. **Key Findings:** Proposes a taxonomy of intensive events; shows hackathons simulate real-world pressure (ambiguous requirements, tight deadlines) and accelerate soft skills (teamwork, negotiation, presentation) alongside technical learning.
10. **Limitations:** Scandinavian institutional context bias; heavy reliance on post-event self-reports; evolving event formats over 10 years; lack of longitudinal career impact metrics.
11. **Relevance to HACKTRACE:** Establishes ambiguous requirements and soft-skill development as core pedagogical realities of educational hackathons.
12. **Implications for Research Gap:** Highlights lack of objective, multi-dimensional assessment beyond subjective post-event surveys.

### Paper 1.9 — Warner & Guo (2017)
1. **Exact Title:** *Hack.edu: Examining How College Hackathons Are Perceived By Student Attendees and Non-Attendees*
2. **Authors:** Jeremy Warner and Philip J. Guo
3. **Publication Year:** 2017
4. **Publication Venue:** *Proceedings of the 2017 ACM Conference on International Computing Education Research (ICER '17)*, pp. 254–262 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/3105726.3106174](https://doi.org/10.1145/3105726.3106174)
6. **Research Problem:** Why do some university students attend hackathons while others avoid or critique them?
7. **Methodology:** Mixed-methods exploratory qualitative/survey study.
8. **Dataset & Sample Size:** Student attendees and non-attendees across university tech ecosystems (authors explicitly note small subgroup sample sizes, e.g., for demographic analyses; exact $N$ not directly verified from full text).
9. **Key Findings:** Attendees value informal peer learning, rapid prototyping, and portfolio building; non-attendees cite intimidating competitive climates, unwelcoming subcultures, and anxiety over perceived lack of technical skills.
10. **Limitations:** Small subgroup sample sizes limiting statistical generalization; US R1 university ecosystem bias.
11. **Relevance to HACKTRACE:** Directly motivates HACKTRACE's inclusive philosophy (*Build Together. Be Recognised. Grow Together.*)—recognizing non-coding and novice contributions rather than rewarding hyper-competitive code volume.
12. **Implications for Research Gap:** Shows how code-centric norms alienate newcomers and non-coders unless tooling values diverse contribution types.

### Paper 1.10 — Gama et al. (2018a, ITiCSE; 2018b, FIE; 2021, ITiCSE)
1. **Exact Titles:**  
   - *Hackathons in the Formal Learning Process* (ITiCSE '18, pp. 248–253)  
   - *A Hackathon Methodology for Undergraduate Course Projects* (IEEE FIE 2018, pp. 1–9)  
   - *Online Hackathons as an Engaging Tool to Promote Group Work in Emergency Remote Learning* (ITiCSE '21, pp. 345–351)
2. **Authors:** Kiev Gama, Breno Alencar Gonçalves, Pedro Alessio (with Filipe Calegario, Alexandre Neves in FIE '18; Carlos Zimmerle, Priscila Rossi in ITiCSE '21)
3. **Publication Years:** 2018, 2021
4. **Publication Venues:** ACM ITiCSE '18, IEEE FIE '18, ACM ITiCSE '21 (Peer-reviewed conferences)
5. **DOIs:** [10.1145/3197091.3197138](https://doi.org/10.1145/3197091.3197138); [10.1109/FIE.2018.8659264](https://doi.org/10.1109/FIE.2018.8659264); [10.1145/3430665.3456312](https://doi.org/10.1145/3430665.3456312)
6. **Research Problem:** How can hackathons be structured as formal pedagogical methodologies inside undergraduate SE courses (in-person and remote)?
7. **Methodology:** Action research / educational case studies embedded in university courses.
8. **Dataset & Sample Size:** Classroom cohorts of undergraduate computing students (exact per-cohort $N$ not directly verified from full text).
9. **Key Findings:** Course-integrated hackathons drive rapid teamwork, engagement, and practical prototyping across both physical and online classrooms.
10. **Limitations:** Dual role of instructor-researchers introducing potential acquiescence/evaluation bias; small classroom sample sizes; short-term outcome measurement only.
11. **Relevance to HACKTRACE:** Provides an ideal deployment and evaluation context for HACKTRACE—course-integrated undergraduate hackathons where instructors need transparent individual accountability.
12. **Implications for Research Gap:** Formal academic hackathons require defensible grading/feedback mechanisms that avoid instructor-bias and self-report limitations.

---

## Stream 2: Individual Contribution Assessment, Git Mining, Peer Evaluation & Non-Code Work

### Paper 2.1 — Gousios, Kalliamvakou, & Spinellis (2008)
1. **Exact Title:** *Measuring Developer Contribution from Software Repository Data*
2. **Authors:** Georgios Gousios, Eirini Kalliamvakou, and Diomidis Spinellis
3. **Publication Year:** 2008
4. **Publication Venue:** *Proceedings of the 2008 International Working Conference on Mining Software Repositories (MSR '08)*, pp. 129–132 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/1370750.1370781](https://doi.org/10.1145/1370750.1370781)
6. **Research Problem:** How can developer contributions be quantified beyond raw lines of code by combining multiple repository artifacts?
7. **Methodology:** Repository mining framework aggregating version control, mailing lists, wikis, and issue trackers.
8. **Dataset & Sample Size:** Open-source software project repositories (specific repository count not verified from full text).
9. **Key Findings:** Early demonstration that combining heterogeneous repository actions yields a richer model of contribution than LOC/commit counts alone.
10. **Limitations:** Still constrained to digital repository/communication traces; relies on heuristic weighting across action types.
11. **Relevance to HACKTRACE:** Historical precursor to multi-source contribution modeling; shows why single-source commit counting was already recognized as inadequate in 2008.
12. **Implications for Research Gap:** Leaves open human verification, uncertainty, and non-digital/offline teamwork in short sprints.

### Paper 2.2 — Kalliamvakou et al. (2014)
1. **Exact Title:** *The Promises and Perils of Mining GitHub*
2. **Authors:** Eirini Kalliamvakou, Georgios Gousios, Kelly Blincoe, Leif Singer, Daniel M. German, and Daniela Damian
3. **Publication Year:** 2014 (expanded journal version 2016: `10.1007/s10664-015-9393-5`)
4. **Publication Venue:** *Proceedings of the 11th Working Conference on Mining Software Repositories (MSR '14)*, pp. 92–101 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/2597073.2597074](https://doi.org/10.1145/2597073.2597074)
6. **Research Problem:** What validity threats arise when researchers or tools treat raw GitHub logs as ground truth for collaborative software engineering?
7. **Methodology:** Mixed-methods: GHTorrent metadata analysis, exploratory user survey, and manual qualitative coding of repositories.
8. **Dataset & Sample Size:** **434 manually coded GitHub repositories** (95% CI, $\pm 5\%$) and **240 survey responses** (from 1,000 contacted).
9. **Key Findings:** Only **63.4%** of repositories were actual software development projects; **67%** had only 1 committer; **nearly 40% of merged PRs** appeared unmerged in GitHub API logs due to manual `git merge` workflows; half of users lacked trackable public event logs.
10. **Limitations:** Reflects GitHub usage patterns circa 2014; API behavior evolves over time.
11. **Relevance to HACKTRACE:** Empirical proof that automated GitHub telemetry alone has severe structural blind spots—justifying HACKTRACE's uncertainty representation and participant verification.
12. **Implications for Research Gap:** Any system using Git telemetry must represent missingness/uncertainty and allow participants to correct off-platform merges or pair-programming attribution.

### Paper 2.3 — Lima et al. (2015)
1. **Exact Title:** *Assessing Developer Contribution with Repository Mining-Based Metrics*
2. **Authors:** Jalerson Lima, Christoph Treude, Fernando Figueira Filho, and Uirá Kulesza
3. **Publication Year:** 2015
4. **Publication Venue:** *2015 IEEE International Conference on Software Maintenance and Evolution (ICSME)*, pp. 536–540 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1109/ICSM.2015.7332509](https://doi.org/10.1109/ICSM.2015.7332509)
6. **Research Problem:** How do team/project leaders perceive repository-mining metrics when assessing individual developer contributions?
7. **Methodology:** Metric suite design + preliminary qualitative evaluation interviews with project/team leaders.
8. **Dataset & Sample Size:** **4 software development teams** (evaluated with team/project leaders).
9. **Key Findings:** Code and complexity metrics were viewed more favorably than bug-based metrics (which unfairly penalize work on legacy modules); crucially, **no metric can be used in isolation** without contextual interpretation.
10. **Limitations:** Small exploratory sample (4 teams); relies on leader perceptions; vulnerability to metric gaming.
11. **Relevance to HACKTRACE:** Directly grounds Module C's contextual explanation principle and rejection of isolated numeric rankings.
12. **Implications for Research Gap:** Motivates episode-level contextualization over raw leaderboards.

### Paper 2.4 — Parizi, Spoletini, & Singh (2018)
1. **Exact Title:** *Measuring Team Members' Contributions in Software Engineering Projects Using Git-Driven Technology*
2. **Authors:** Reza Meimandi Parizi, Paola Spoletini, and Amritraj Singh
3. **Publication Year:** 2018
4. **Publication Venue:** *2018 IEEE Frontiers in Education Conference (FIE)*, pp. 1–5 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1109/FIE.2018.8658983](https://doi.org/10.1109/FIE.2018.8658983)
6. **Research Problem:** How can Git-driven metrics provide continuous, objective visibility into student contributions in SE team courses?
7. **Methodology:** Git telemetry framework evaluated on academic SE course repositories.
8. **Dataset & Sample Size:** Academic SE project teams (exact $N$ not directly verified from full text).
9. **Key Findings:** Longitudinal Git tracking helps instructors monitor participation continuously during projects rather than only at final grading.
10. **Limitations:** Vulnerability to commit-count gaming, pair-programming attribution loss, and inability to measure code complexity or non-code work.
11. **Relevance to HACKTRACE:** Illustrates the standard Git-driven educational baseline that HACKTRACE must surpass by incorporating non-code evidence and anti-gaming context.
12. **Implications for Research Gap:** Pure Git-driven education tools cannot fairly recognize non-coding teammates.

### Paper 2.5 — Buffardi (2020)
1. **Exact Title:** *Assessing Individual Contributions to Software Engineering Projects with Git Logs and User Stories*
2. **Authors:** Kevin Buffardi
3. **Publication Year:** 2020
4. **Publication Venue:** *Proceedings of the 51st ACM Technical Symposium on Computer Science Education (SIGCSE '20)*, pp. 650–656 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/3328778.3366948](https://doi.org/10.1145/3328778.3366948)
6. **Research Problem:** Do objective Git log and user story metrics align with CATME peer evaluations and course grades in student SE teams?
7. **Methodology:** Correlational empirical study comparing Git/user-story activity against CATME peer ratings and grades.
8. **Dataset & Sample Size:** **$n = 41$ undergraduate students across 10 project teams** at a single university.
9. **Key Findings:** Found only sparse correlations between Git metrics and CATME peer ratings, showing that repository logs and peer perceptions capture distinct dimensions of contribution.
10. **Limitations:** Small single-institution sample ($n=41$); short/medium course context; raw counts miss qualitative complexity and off-platform work.
11. **Relevance to HACKTRACE:** Empirically proves why neither Git telemetry nor peer evaluation alone suffices.
12. **Implications for Research Gap:** Sets up the multi-source fusion trajectory extended by Hundhausen et al.

### Paper 2.6 — Hundhausen et al. (2022) & Hundhausen et al. (2023)
1. **Exact Titles:**  
   - *Assessing Individual Contributions to Software Engineering Projects: A Replication Study* (2022)  
   - *Combining GitHub, Chat, and Peer Evaluation Data to Assess Individual Contributions to Team Software Development Projects* (2023)
2. **Authors:** Christopher D. Hundhausen, Phillip T. Conrad, Adam S. Carter, Olusola O. Adesope (2022); Christopher Hundhausen, Phill Conrad, Olusola Adesope, Ahsun Tariq (2023)
3. **Publication Years:** 2022, 2023
4. **Publication Venues:** *Computer Science Education* (2022, Taylor & Francis); *ACM Transactions on Computing Education (TOCE)* (2023) (Peer-reviewed journals)
5. **DOIs:** [10.1080/08993408.2022.2071543](https://doi.org/10.1080/08993408.2022.2071543); [10.1145/3593592](https://doi.org/10.1145/3593592)
6. **Research Problem:** When scaled across multiple institutions and augmented with team chat logs, how well do GitHub, chat, and peer evaluations combine to assess individual student contributions?
7. **Methodology:** Multi-institutional empirical correlation and regression study combining GitHub logs, chat logs (Slack/Teams), CATME peer evaluations, and instructor assessments.
8. **Dataset & Sample Size:** 2022 study: **$n = 118$ students, 25 teams** across 3 courses/3 institutions. 2023 TOCE study: **$n = 117$ students, 23 teams** across 2 North American research universities.
9. **Key Findings:** Uncovered **8 additional significant correlations** beyond Buffardi (2020); integrating GitHub, chat, and peer data yields more consistent multi-dimensional contribution visibility and early free-rider flagging than any single source.
10. **Limitations:** Modest sample sizes for ML modeling; North American undergraduate course context (10–15 week terms, not 24–72h hackathons); platform metrics remain proxies missing off-platform work and code quality; no contestable participant verification of AI-synthesized episodes.
11. **Relevance to HACKTRACE:** **Closest empirical precedent to Module C.** Crucially, this proves that *"multi-source contribution evidence"* is **already established (Category A)** in semester-long SE education—forcing HACKTRACE to position its contribution carefully around *episode reconstruction, objective linking, hackathon compression, non-code provenance, and contestable participant verification*.
12. **Implications for Research Gap:** Multi-source correlation is established in semester courses, but *provenance-tracked, uncertainty-calibrated, participant-verified episode reconstruction* in time-compressed hackathons remains underexplored.

### Paper 2.7 — Trinkenreich et al. (2020)
1. **Exact Title:** *Hidden Figures: Roles and Pathways of Successful OSS Contributors*
2. **Authors:** Bianca Trinkenreich, Mariam Guizani, Igor Scaliante Wiese, Anita Sarma, and Igor Steinmacher
3. **Publication Year:** 2020
4. **Publication Venue:** *Proceedings of the ACM on Human-Computer Interaction*, Vol. 4, CSCW2, Article 180 (Peer-reviewed)
5. **DOI / URL:** [https://doi.org/10.1145/3415251](https://doi.org/10.1145/3415251)
6. **Research Problem:** What non-code roles and career pathways exist in collaborative software development, and why do traditional metrics miss them?
7. **Methodology:** Qualitative semi-structured interviews with thematic coding and member checking.
8. **Dataset & Sample Size:** **17 interviews** with prominent OSS contributors/leaders, plus **5-participant member checking**.
9. **Key Findings:** Identifies vital community-centric and non-code roles (advocates, license managers, strategists, community founders) that leave minimal version-control footprints yet sustain projects.
10. **Limitations:** Small qualitative sample biased toward successful/visible leaders rather than novices or dropouts.
11. **Relevance to HACKTRACE:** Directly grounds Module C's mandate to capture and value non-code contributions (research, coordination, design, documentation, problem framing).
12. **Implications for Research Gap:** Shows how repository-centric tools systematically erase non-coding contributors.

### Paper 2.8 — Forsgren et al. (2021)
1. **Exact Title:** *The SPACE of Developer Productivity: There's More to It Than You Think*
2. **Authors:** Nicole Forsgren, Margaret-Anne Storey, Chandra Maddila, Thomas Zimmermann, Brian Houck, and Jenna Butler
3. **Publication Year:** 2021
4. **Publication Venue:** *ACM Queue*, Vol. 19, No. 1, pp. 20–48 (also *Communications of the ACM*) (Peer-reviewed/editorial computing venue)
5. **DOI / URL:** [https://doi.org/10.1145/3454122.3454124](https://doi.org/10.1145/3454122.3454124)
6. **Research Problem:** How should software organizations conceptualize and measure developer contribution/productivity without falling into single-metric traps?
7. **Methodology:** Theoretical/empirical synthesis framework grounded in Microsoft/GitHub developer research.
8. **Dataset & Sample Size:** Conceptual framework synthesizing multi-study empirical evidence.
9. **Key Findings:** Proposes five dimensions—**S**atisfaction/well-being, **P**erformance (outcomes), **A**ctivity, **C**ommunication/collaboration, **E**fficiency/flow—and mandates combining $\ge 3$ dimensions, pairing telemetry with human perception, and never reducing productivity to activity counts.
10. **Limitations:** Designed for industrial engineering organizations rather than short-term student competitions.
11. **Relevance to HACKTRACE:** Provides the theoretical charter for Module C's ethical rules (never rank by activity volume; combine telemetry, peer/mentor perception, and project outcomes).
12. **Implications for Research Gap:** Adapting multidimensional SPACE-aligned attribution into lightweight, contestable hackathon episodes.

### Paper 2.9 — Loughry, Ohland, & Moore (2007); Ohland et al. (2012); Williams et al. (2018)
1. **Exact Titles:**  
   - *Development of a Theory-Based Assessment of Team Member Effectiveness* (2007)  
   - *The Comprehensive Assessment of Team Member Effectiveness: Development of a Behaviorally Anchored Rating Scale for Self- and Peer Evaluation* (2012)  
   - *Men Behaving Badly or Gender Bias? An Examination of Gender Effects in Peer Assessment Ratings* (2018)
2. **Authors:** Misty L. Loughry, Matthew W. Ohland, D. DeWayne Moore, Richard A. Layton, David J. Woehr, et al.
3. **Publication Years:** 2007, 2012, 2018
4. **Publication Venues:** *Educational and Psychological Measurement* (2007); *Academy of Management Learning & Education* (2012); *SIOP Annual Conference* (2018) (Peer-reviewed journals & conference)
5. **DOIs:** [10.1177/0013164406296994](https://doi.org/10.1177/0013164406296994); [10.5465/amle.2010.0177](https://doi.org/10.5465/amle.2010.0177); SIOP 2018 conference paper (no DOI verified)
6. **Research Problem:** How can self- and peer evaluations reliably measure team member effectiveness, and what demographic/reliability biases persist?
7. **Methodology:** Psychometric scale development, behaviorally anchored rating scales (BARS), and empirical bias analyses.
8. **Dataset & Sample Size:** Large multi-university engineering student cohorts (exact $N$ across all sub-studies not verified from full text; prior BARS reliability work also in [Ohland et al., 2005](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib)).
9. **Key Findings:** Establishes five CATME dimensions (Contributing to Team's Work, Interacting with Teammates, Keeping Team on Track, Expecting Quality, Having Knowledge/Skills); BARS improves rater reliability; however, peer ratings remain vulnerable to demographic/gender effects and social dynamics.
10. **Limitations:** Post-hoc survey ratings suffer from recall bias, lack artifact-level evidence provenance, and do not connect individual ratings to specific project objectives.
11. **Relevance to HACKTRACE:** Benchmarks the gold standard in educational peer evaluation (CATME) while showing why peer ratings alone need objective artifact provenance.
12. **Implications for Research Gap:** Grounding peer context in concrete, verifiable contribution episodes rather than retrospective Likert ratings alone.

---

## Stream 3: Problem Comprehension, Shared Understanding & AI-Assisted Requirements Engineering

### Paper 3.1 — Mathieu et al. (2000) & Glinz & Fricker (2015)
1. **Exact Titles:**  
   - *The Influence of Shared Mental Models on Team Process and Performance* (2000)  
   - *On Shared Understanding in Software Engineering: An Essay* (2015)
2. **Authors:** John E. Mathieu, Tonia S. Heffner, Gerald F. Goodwin, Eduardo Salas, Janis A. Cannon-Bowers (2000); Martin Glinz and Samuel A. Fricker (2015)
3. **Publication Years:** 2000, 2015
4. **Publication Venues:** *Journal of Applied Psychology*, Vol. 85(2), pp. 273–283; *Computer Science - Research and Development*, Vol. 30(3), pp. 363–376 (Peer-reviewed journals)
5. **DOIs:** [10.1037/0021-9010.85.2.273](https://doi.org/10.1037/0021-9010.85.2.273); [10.1007/s00450-014-0256-x](https://doi.org/10.1007/s00450-014-0256-x)
6. **Research Problem:** How does shared mental-model convergence (and shared implicit/explicit understanding) drive team coordination and performance in complex/software tasks?
7. **Methodology:** Experimental team-simulation study (Mathieu et al., 2000); conceptual/theoretical synthesis in SE (Glinz & Fricker, 2015).
8. **Dataset & Sample Size:** Lab team simulation (exact $N$ in Mathieu et al. not verified from full text); theoretical essay (Glinz & Fricker).
9. **Key Findings:** Task and team mental-model convergence significantly improves team process and performance; in SE, explicit shared specifications reduce costly misunderstandings when implicit shared understanding is absent (as in newly formed teams).
10. **Limitations:** Mathieu et al. used controlled flight-combat simulations; Glinz & Fricker is conceptual and predates LLM-mediated shared artifacts.
11. **Relevance to HACKTRACE:** Provides the cognitive theory behind Module A—newly formed hackathon teams lack implicit shared understanding and therefore need an explicit, shared problem interpretation artifact.
12. **Implications for Research Gap:** Testing whether AI-assisted *shared* decomposition accelerates shared mental-model convergence without replacing team sensemaking.

### Paper 3.2 — Ronanki, Berger, & Horkoff (2023)
1. **Exact Title:** *Investigating ChatGPT's Potential to Assist in Requirements Elicitation Processes*
2. **Authors:** Krishna Ronanki, Christian Berger, and Jennifer Horkoff
3. **Publication Year:** 2023
4. **Publication Venue:** *2023 49th Euromicro Conference on Software Engineering and Advanced Applications (SEAA)* (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1109/SEAA60479.2023.00061](https://doi.org/10.1109/SEAA60479.2023.00061)
6. **Research Problem:** Can LLMs (specifically ChatGPT) assist effectively in requirements elicitation compared to human experts?
7. **Methodology:** Controlled comparative evaluation of LLM-generated requirements against human expert baselines using RE quality attributes (correctness, abstraction, consistency).
8. **Dataset & Sample Size:** Controlled prompt scenarios in the Trustworthy AI domain evaluated by a small expert cohort (exact $N$ not verified from full text).
9. **Key Findings:** LLMs rapidly generate structured requirement candidates and support brainstorming, but outputs depend heavily on prompt context and tend toward generic phrasing when domain constraints are sparse.
10. **Limitations:** Small sample size; single model family; single domain (Trustworthy AI); limited coverage of complex non-functional requirements.
11. **Relevance to HACKTRACE:** Validates Module A's design rule: AI should surface ambiguities, clarification questions, and explicit assumptions rather than silently inventing domain requirements.
12. **Implications for Research Gap:** Single-user prompting produces unverified assumptions; multi-member verification of stated facts vs. AI assumptions is needed.

### Paper 3.3 — Arora, Grundy, & Abdelrazek (2024); Umar & Lano (2024); Hemmat et al. (2025)
1. **Exact Titles:**  
   - *Advancing Requirements Engineering through Generative AI: Assessing the Role of LLMs* (2024)  
   - *Advances in Automated Support for Requirements Engineering: A Systematic Literature Review* (2024)  
   - *Research Directions for Using LLM in Software Requirement Engineering: A Systematic Review* (2025)
2. **Authors:** Chetan Arora, John C. Grundy, Mohamed Abdelrazek (2024); Muhammad Aminu Umar, Kevin Lano (2024); Arash Hemmat et al. (2025)
3. **Publication Years:** 2024, 2025
4. **Publication Venues:** *Generative AI for Effective Software Development* (Springer book chapter); *Requirements Engineering* (Springer journal); *Frontiers in Computer Science* (Peer-reviewed)
5. **DOIs:** [10.1007/978-3-031-55642-5_6](https://doi.org/10.1007/978-3-031-55642-5_6); [10.1007/s00766-023-00411-0](https://doi.org/10.1007/s00766-023-00411-0); [10.3389/fcomp.2025.1519437](https://doi.org/10.3389/fcomp.2025.1519437)
6. **Research Problem:** What is the state of the art, capability boundary, and research agenda for LLMs across RE phases (elicitation, ambiguity detection, specification, validation)?
7. **Methodology:** Position/framework synthesis (Arora et al.) and systematic literature reviews (Umar & Lano; Hemmat et al.).
8. **Dataset & Sample Size:** Peer-reviewed RE/LLM primary studies (exact study counts vary by SLR; see Zadenoori et al. preprint below for 74 studies).
9. **Key Findings:** LLMs excel at initial drafting, classification, and ambiguity spotting, but struggle with hallucinated requirements, traceability maintenance, stakeholder conflict resolution, and lack rigorous empirical validation in collaborative team settings.
10. **Limitations:** Rapid model obsolescence; scarcity of live multi-user collaborative RE evaluations.
11. **Relevance to HACKTRACE:** Confirms that LLM-assisted RE is **established as a concept**, while *collaborative, versioned, fact-vs-assumption-separated problem comprehension* in hackathon teams remains an open empirical testbed.
12. **Implications for Research Gap:** Supports Module A's emphasis on revision history, ambiguity questions, and team disputation.

### Preprint 3.4 — Zadenoori et al. (2025, Preprint)
1. **Exact Title:** *Large Language Models (LLMs) for Requirements Engineering (RE): A Systematic Literature Review*
2. **Authors:** Mohammad Amin Zadenoori, Jacek Dabrowski, Waad Alhoshan, Liping Zhao, and Alessio Ferrari
3. **Publication Year:** 2025 (September 2025)
4. **Publication Venue:** arXiv Preprint (**Non-peer-reviewed preprint**)
5. **URL / ID:** [https://arxiv.org/abs/2509.11446](https://arxiv.org/abs/2509.11446)
6. **Research Problem:** Comprehensive synthesis of LLM4RE empirical studies from 2023–2024.
7. **Methodology:** Systematic literature review.
8. **Dataset & Sample Size:** **74 primary studies** published between 2023 and 2024.
9. **Key Findings:** Maps dominant LLM4RE tasks (elicitation, modeling, traceability, ambiguity) and highlights persistent reliability, benchmark, and human-in-the-loop gaps.
10. **Limitations:** Preprint status (not yet peer-reviewed); rapid post-2024 model shifts.
11. **Relevance to HACKTRACE:** Provides up-to-date mapping confirming that collaborative multi-user RE and hackathon-specific problem framing are sparse in LLM4RE.
12. **Implications for Research Gap:** Underscores need for human-in-the-loop verification in RE workflows.

---

## Stream 4: Evidence-Grounded AI, Citation Faithfulness & Literature Synthesis

### Paper 4.1 — Walters & Wilder (2023)
1. **Exact Title:** *Fabrication and Errors in the Bibliographic Citations Generated by ChatGPT*
2. **Authors:** William H. Walters and Esther Isabelle Wilder
3. **Publication Year:** 2023
4. **Publication Venue:** *Scientific Reports*, Vol. 13, No. 1, Article 14045 (Peer-reviewed journal)
5. **DOI / URL:** [https://doi.org/10.1038/s41598-023-41032-5](https://doi.org/10.1038/s41598-023-41032-5)
6. **Research Problem:** How frequently do ungrounded LLMs (ChatGPT) fabricate or corrupt academic bibliographic citations?
7. **Methodology:** Systematic audit of LLM-generated literature citations against bibliographic databases.
8. **Dataset & Sample Size:** Verified bibliography audit (exact citation count not verified from full text).
9. **Key Findings:** High rates of fabricated DOIs, non-existent papers, and author/venue errors in ungrounded LLM outputs.
10. **Limitations:** Evaluated 2023 GPT-3.5/GPT-4 generation without retrieval augmentation.
11. **Relevance to HACKTRACE:** Empirical justification for Module B & D's strict zero-fabrication architecture (DOI/source verification + closed-vault grounding).
12. **Implications for Research Gap:** Standard chatbots cannot be trusted as research assistants without strict provenance gates.

### Paper 4.2 — Gao et al. (2023)
1. **Exact Title:** *Enabling Large Language Models to Generate Text with Citations*
2. **Authors:** Tianyu Gao, Howard Yen, Jiatong Yu, and Danqi Chen
3. **Publication Year:** 2023
4. **Publication Venue:** *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP 2023)* (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.18653/v1/2023.emnlp-main.398](https://doi.org/10.18653/v1/2023.emnlp-main.398)
6. **Research Problem:** How accurately do LLMs attach faithful, verifiable citations to generated long-form claims?
7. **Methodology:** Benchmark construction (ALCE) measuring fluency, correctness, and citation recall/precision via automated NLI and human evaluation.
8. **Dataset & Sample Size:** Multi-dataset benchmark (ASQA, QAMPARI, ELI5; exact item counts not verified from full text).
9. **Key Findings:** Even strong LLMs lack full citation support roughly **50% of the time** on complex synthesis tasks (ELI5), struggling especially with **multi-document synthesis**, retriever misses, and lost-in-the-middle errors.
10. **Limitations:** General QA/encyclopedic datasets rather than domain-specific scholarly PDFs with tables/methodologies.
11. **Relevance to HACKTRACE:** Provides the exact evaluation metrics (**citation precision & citation recall**) for Modules B and D, and warns against claiming multi-paper gap synthesis is automatically reliable.
12. **Implications for Research Gap:** Shows why AI-generated "research gaps" and "comparisons" in Module B/D must be explicitly verified by team members and treated as hypotheses.

### Preprint 4.3 — Skarlinski et al. (2024, Preprint — PaperQA2)
1. **Exact Title:** *Language Agents Achieve Superhuman Synthesis of Scientific Knowledge*
2. **Authors:** Michael D. Skarlinski, Sam Cox, Jon M. Laurent, James D. Braza, Michaela Hinks, Michael J. Hammerling, Manvitha Ponnapati, Samuel G. Rodriques, and Andrew D. White
3. **Publication Year:** 2024
4. **Publication Venue:** arXiv Preprint (**Non-peer-reviewed preprint**)
5. **DOI / URL:** [https://doi.org/10.48550/arXiv.2409.13740](https://doi.org/10.48550/arXiv.2409.13740)
6. **Research Problem:** Can agentic RAG workflows match or exceed human experts in retrieving and synthesizing scientific literature with citations?
7. **Methodology:** Benchmark evaluation of PaperQA2 agentic retrieval, re-ranking, and citation-verification loops.
8. **Dataset & Sample Size:** LitQA2 / scientific synthesis tasks (exact item counts not verified from full text).
9. **Key Findings:** Multi-step agentic search + passage verification significantly improves scientific synthesis accuracy and citation grounding over naive RAG.
10. **Limitations:** Preprint status; focused on single-user scientific QA (often biomedical/scientific corpora) rather than collaborative team repositories linked to engineering objectives and pitch rationales.
11. **Relevance to HACKTRACE:** Establishes state-of-the-art benchmark for literature synthesis; confirms that *literature synthesis alone* is already well-researched, so HACKTRACE's distinction must lie in *shared team curation + objective linking + pitch traceability*.
12. **Implications for Research Gap:** Need to study how lightweight evidence synthesis fits collaborative engineering workflows.

### Book/Standard 4.4 — Moreau & Groth (2013)
1. **Exact Title:** *Provenance: An Introduction to PROV*
2. **Authors:** Luc Moreau and Paul Groth
3. **Publication Year:** 2013
4. **Publication Venue:** *Synthesis Lectures on the Semantic Web: Theory and Technology*, Morgan & Claypool, Vol. 3(4), pp. 1–131 (Scholarly monograph / W3C PROV standard)
5. **DOI / URL:** [https://doi.org/10.2200/S00528ED1V01Y201308WBE007](https://doi.org/10.2200/S00528ED1V01Y201308WBE007)
6. **Research Problem:** How should heterogeneous systems represent lineage (entities, activities, agents, and derivations) interoperably?
7. **Methodology:** Formal specification and conceptual modeling (W3C PROV-DM / PROV-O).
8. **Dataset & Sample Size:** N/A (data model standard).
9. **Key Findings:** Provides the canonical `Entity`–`Activity`–`Agent` provenance graph (`wasGeneratedBy`, `used`, `wasAttributedTo`, `wasDerivedFrom`).
10. **Limitations:** Domain-agnostic schema; does not natively specify uncertainty semantics or human contestation workflows.
11. **Relevance to HACKTRACE:** Provides the formal backbone for HACKTRACE's Shared Evidence-to-Contribution Graph across Modules A–D.
12. **Implications for Research Gap:** Extending W3C PROV with epistemic status (fact vs. assumption) and uncertainty/dispute states for human-AI teams.

---

## Stream 5: Human–AI Collaboration, Explainability, Over-Reliance & Contestability

### Paper 5.1 — Amershi et al. (2019)
1. **Exact Title:** *Guidelines for Human-AI Interaction*
2. **Authors:** Saleema Amershi, Dan Weld, Mihaela Vorvoreanu, Adam Fourney, Besmira Nushi, Penny Collisson, et al.
3. **Publication Year:** 2019
4. **Publication Venue:** *Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI '19)*, pp. 1–13 (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/3290605.3300233](https://doi.org/10.1145/3290605.3300233)
6. **Research Problem:** What design principles govern effective, user-controllable human-AI interfaces?
7. **Methodology:** Synthesis of 20+ years of HCI/AI literature + iterative heuristic evaluation with design practitioners.
8. **Dataset & Sample Size:** Multi-round practitioner evaluation (exact practitioner counts not verified from full text).
9. **Key Findings:** Defines 18 actionable guidelines including G2 (show how well the system can do what it can do), G9 (support efficient correction), G10 (scope services when in doubt), and G11 (explain why).
10. **Limitations:** Focuses primarily on single-user interfaces rather than multi-party team evaluation or high-stakes attribution.
11. **Relevance to HACKTRACE:** Directly anchors Module C's uncertainty display (G2/G10), verification/editing (G9), and transparent explanations (G11).
12. **Implications for Research Gap:** Adapting single-user HAI guidelines to multi-stakeholder (teammate + peer + mentor) workflows.

### Paper 5.2 — Bansal et al. (2021)
1. **Exact Title:** *Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance*
2. **Authors:** Gagan Bansal, Tongshuang Wu, Joyce Zhou, Raymond Fok, Besmira Nushi, Ece Kamar, Marco Tulio Ribeiro, and Daniel S. Weld
3. **Publication Year:** 2021
4. **Publication Venue:** *Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems (CHI '21)* (Peer-reviewed conference)
5. **DOI / URL:** [https://doi.org/10.1145/3411764.3445717](https://doi.org/10.1145/3411764.3445717)
6. **Research Problem:** Do AI explanations help human-AI teams achieve complementary performance (outperforming both human alone and AI alone)?
7. **Methodology:** Controlled human-AI decision-making experiments varying explanation presence and task conditions.
8. **Dataset & Sample Size:** Experimental human-subject studies (exact $N$ not verified from full text).
9. **Key Findings:** **Explanations did NOT yield complementary performance** when AI and human accuracy were comparable; instead, explanations **increased human acceptance of AI recommendations regardless of correctness** (inducing over-reliance).
10. **Limitations:** Controlled decision tasks rather than longitudinal collaborative teamwork.
11. **Relevance to HACKTRACE:** **Critical cautionary finding:** Naive AI explanations of contribution episodes in Module C could cause teammates and mentors to *rubber-stamp false attributions*.
12. **Implications for Research Gap:** Demands empirical testing of whether provenance + uncertainty + low-friction disputation actually mitigates explanation-induced over-reliance.

### Paper 5.3 — Vasconcelos et al. (2023)
1. **Exact Title:** *Explanations Can Reduce Overreliance on AI Systems During Decision-Making*
2. **Authors:** Helena Vasconcelos, Matthew Jörke, Madeleine Grunde-McLaughlin, Tobias Gerstenberg, Michael S. Bernstein, and Ranjay Krishna
3. **Publication Year:** 2023
4. **Publication Venue:** *Proceedings of the ACM on Human-Computer Interaction*, Vol. 7, CSCW1 (Peer-reviewed)
5. **DOI / URL:** [https://doi.org/10.1145/3579605](https://doi.org/10.1145/3579605)
6. **Research Problem:** Under what conditions do AI explanations actually reduce human over-reliance rather than increase it?
7. **Methodology:** Five controlled behavioral experiments manipulating task difficulty, explanation verification cost, and incentives.
8. **Dataset & Sample Size:** **$N = 731$ participants** across 5 studies (crowd-sourced workers).
9. **Key Findings:** Over-reliance follows a **strategic cognitive cost-benefit trade-off**: explanations reduce over-reliance *only when the cognitive cost of verifying the explanation is lower than the perceived benefit of catching an error*.
10. **Limitations:** Simulated maze-navigation task; non-expert crowd workers; static explanation formats.
11. **Relevance to HACKTRACE:** **Crucial architectural constraint:** In a sleep-deprived hackathon, if verifying a Module B citation or Module C contribution episode requires reading dense logs, users will blindly accept AI outputs. Provenance links must enable one-click, ultra-low-cost verification.
12. **Implications for Research Gap:** Quantifying verification cost-benefit in time-compressed collaborative teams.

### Paper 5.4 — Vaccaro, Almaatouq, & Malone (2024)
1. **Exact Title:** *When Combinations of Humans and AI Are Useful: A Systematic Review and Meta-Analysis*
2. **Authors:** Michelle Vaccaro, Abdullah Almaatouq, and Thomas W. Malone
3. **Publication Year:** 2024
4. **Publication Venue:** *Nature Human Behaviour*, Vol. 8, pp. 2293–2303 (Peer-reviewed journal)
5. **DOI / URL:** [https://doi.org/10.1038/s41562-024-02024-1](https://doi.org/10.1038/s41562-024-02024-1)
6. **Research Problem:** Across empirical studies, do human-AI teams outperform humans alone or AI alone, and what factors moderate synergy?
7. **Methodology:** Systematic review and quantitative meta-analysis.
8. **Dataset & Sample Size:** **106 experimental studies (370 effect sizes)**.
9. **Key Findings:** On average, human-AI combinations performed *worse* than the best individual performer (human or AI); synergy occurred predominantly in **content creation/generative tasks** and when humans outperformed AI alone, whereas **decision-making tasks** suffered human-AI performance losses.
10. **Limitations:** Aggregates heterogeneous experimental paradigms; mostly dyadic (one human + one AI) rather than multi-human team collaboration.
11. **Relevance to HACKTRACE:** Reinforces why HACKTRACE must position AI as a **creative/analytical scaffold** (Modules A, B, D) and **transparent evidence organizer** (Module C), while *explicitly avoiding* algorithmic decision-making/ranking of human worth.
12. **Implications for Research Gap:** Multi-human + AI team synergy (especially in collaborative creation + verification) remains under-studied relative to dyadic tasks.

### Paper 5.5 — Vaccaro et al. (2019); Alfrink et al. (2022); Lyons et al. (2022)
1. **Exact Titles:**  
   - *Contestability in Algorithmic Systems* (2019)  
   - *Contestable AI by Design: Towards a Framework* (2022)  
   - *What's the Appeal? Perceptions of Review Processes for Algorithmic Decisions* (2022)
2. **Authors:** Kristen Vaccaro, Karrie Karahalios, Deirdre K. Mulligan, Daniel Kluttz, Tad Hirsch (2019); Kars Alfrink, Ianus Keller, Gerd Kortuem, Neelke Doorn (2022); Henrietta Lyons, Senuri Wijenayake, Tim Miller, Eduardo Velloso (2022)
3. **Publication Years:** 2019, 2022
4. **Publication Venues:** *CSCW '19 Companion*; *Minds and Machines* (Springer); *ACM CHI '22* (Peer-reviewed)
5. **DOIs:** [10.1145/3311957.3359435](https://doi.org/10.1145/3311957.3359435); [10.1007/s11023-022-09611-z](https://doi.org/10.1007/s11023-022-09611-z); [10.1145/3491102.3517606](https://doi.org/10.1145/3491102.3517606)
6. **Research Problem:** How should sociotechnical AI systems be architected so affected subjects can inspect, challenge, appeal, and reshape algorithmic outputs?
7. **Methodology:** Workshop synthesis (Vaccaro et al.), conceptual framework synthesis (Alfrink et al.), and empirical user perception studies (Lyons et al.).
8. **Dataset & Sample Size:** Framework/conceptual + empirical CHI perception studies (exact $N$ in Lyons et al. not verified from full text).
9. **Key Findings:** Contestability requires built-in ex-ante safeguards, interactive human-readable explanations, explicit dispute/appeal channels, and human-in-the-loop accountability; perceived fairness depends heavily on meaningful human review rather than tokenistic appeals.
10. **Limitations:** Originated in public-sector/legal/credit algorithmic decision-making rather than educational/hackathon team attribution.
11. **Relevance to HACKTRACE:** Provides the theoretical foundation for Module C's **verify / correct / dispute** loop and procedural justice architecture.
12. **Implications for Research Gap:** Translating "Contestable AI by Design" into peer-and-mentor-visible collaborative team contribution records.

---

## Stream 6: Methodological Foundations

- **Design Science Research:** [Hevner et al. (2004)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) (*MIS Quarterly*, `10.2307/25148625`), [Peffers et al. (2007)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) (*JMIS*, `10.2753/MIS0742-1222240302`), and [Wieringa (2014)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) (*Springer*, `10.1007/978-3-662-43839-8`).
- **Empirical Software Engineering Methods:** [Easterbrook et al. (2008)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) (*Guide to Advanced Empirical Software Engineering*, `10.1007/978-1-84800-044-5_11`).
- **Software Analytics Infrastructure:** [Dueñas et al. (2021)](file:///Users/kumarsubramanian/Downloads/hackerank/research/REFERENCES.bib) (*GrimoireLab*, *PeerJ Computer Science*, `10.7717/peerj-cs.601`).
