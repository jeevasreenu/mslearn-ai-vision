# AI-103: Responsible AI (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **the six principles and how to tell them apart, the Responsible AI Standard and Impact Assessment, the three lifecycle frameworks (Discover-Protect-Govern, Identify-Measure-Mitigate-Operate, Govern-Map-Measure-Manage), the Responsible AI dashboard, Transparency Notes, layered mitigation, and governance of agentic systems.**
> Facts below come from sources retrieved in this session (listed at the end). Items marked *(secondary)* come from blogs or third-party guides, and items marked *(my reasoning)* are not quoted from Microsoft.
> Related sets: *Evaluation + Responsible AI* (guardrails, evaluators, Prompt Shields), *Guardrails*, *Content Filtering*, *Prompt Injection*, *Human-in-the-Loop*, *Hallucination/Fabrication*. This set is about **principles, process and governance**, so the controls themselves are covered there.

## Core Facts You Must Know First

### The six principles (Microsoft AI principles page)

| Principle | Official one-line statement | The question it asks |
|---|---|---|
| **Fairness** | AI systems should treat all people fairly | How might the system allocate opportunities, resources and information fairly? |
| **Reliability and safety** | AI systems should perform reliably and safely | How might it work well across different use conditions and contexts, **including ones it wasn't originally intended for**? |
| **Privacy and security** | AI systems should be secure and respect privacy | How might it be designed to support privacy and security? |
| **Inclusiveness** | AI systems should empower everyone and engage all people, regardless of background | How might it be inclusive for people of **all abilities**? |
| **Transparency** | AI systems should be understandable | How do we ensure people **correctly understand its capabilities**? |
| **Accountability** | People should be accountable for AI systems | How do we create **oversight** so humans are accountable and **in control**? |

| Extra fact | Why it matters in questions |
|---|---|
| The Support page expands **Fairness** as: ensure **quality of service, resource availability**, and minimize potential **stereotyping** based on demographics, culture or other factors | Fairness-harm scenarios |
| The Azure ML page groups **fairness and inclusiveness**: systems should **treat everyone fairly and avoid affecting similar groups differently** (for example, similar symptoms, finances or qualifications should get the same recommendation) | "Similar people, different outcomes" scenarios |
| **Reliability and safety** per Azure ML: operate **reliably, safely and consistently**, function as designed, **respond safely to unexpected conditions**, and **resist harmful manipulation** | Robustness scenarios |
| **Transparency** per Azure ML: when AI informs decisions that affect people's lives, people must **understand how those decisions are made** | Explainability scenarios |
| **Privacy and security** per Support page: ensure data is **not leaked or disclosed**. Customers own their data, with privacy by design | Data-leak scenarios |
| The Standard organizes goals under **Accountability, Transparency, Fairness, Reliability & Safety, Privacy & Security, and Inclusiveness (a single goal)** | Standard-structure scenarios |

### The Responsible AI Standard and Impact Assessment

| Fact | Why it matters in questions |
|---|---|
| **Microsoft Responsible AI Standard v2** (public, **June 2022**) turns the six principles into **concrete, actionable product development requirements**. It's backed by the **Office of Responsible AI** | Standard scenarios |
| Goal **A1 (Accountability): Impact Assessment**. Assess the system's impact on **people, organizations and society** by completing an Impact Assessment **early**, typically **when defining the product vision and requirements**. **Review it with the identified reviewers and secure approvals before development starts** | Timing scenarios |
| Impact Assessment template sections (from the guide): **Project overview** (profile, lifecycle stage, purpose, features, **geographic areas and languages**, deployment mode), **Intended uses** (fitness for purpose, **stakeholders, benefits and harms**, **fairness considerations**, role of humans), **Adverse impact** (**restricted uses, supported uses, known limitations, impact of failure, impact of misuse, sensitive uses**), **Data requirements**, **Summary of impact** | Content scenarios |
| Guiding principles for completing it: **exploration and innovation** (use it as a chance to pause and explore challenges), **collaborative work** | Process scenarios |
| Other tools on Microsoft's tools page: **Human-AI Experience Toolkit**, **Inclusive Design**, **Failure Modes in Machine Learning**, **PyRIT**, **Fairlearn**, **InterpretML**, **Error Analysis**, **Responsible AI dashboard**, **Microsoft Purview**, **Foundry Control Plane** | Tool-matching scenarios |

### Three lifecycle frameworks (do not mix them up)

| Framework | Stages | Where it appears |
|---|---|---|
| **Foundry:** Discover, Protect, Govern | **Discover** quality, safety and security risks before and after deployment (for example adversarial prompts for jailbreaks). **Protect** at model and agent runtime (content filters, guardrails). **Govern** through tracing, monitoring and compliance integrations | *Responsible AI for Microsoft Foundry* page |
| **Azure OpenAI:** Identify, Measure, Mitigate, Operate | **Identify** and prioritize harms (impact assessment, red teaming, stress testing). **Measure** frequency and severity with metrics and test sets, manual and automated. **Mitigate** (prompt engineering, guardrails) and **repeat measurement**. **Operate** with a deployment and operational readiness plan | *Responsible AI practices for Azure OpenAI* page |
| **NIST AI RMF:** Govern, Map, Measure, Manage | Microsoft's Transparency Report: **Govern** (policies, roles), **Map** (identify and prioritize risks), **Measure** (assess risks and mitigations), **Manage** (**defense in depth** across the stack, plus ongoing monitoring after deployment) | RAI Transparency Reports |

The Azure OpenAI page says its four stages "**correspond closely to the functions in the NIST AI Risk Management Framework**". It doesn't give a one-to-one mapping, so avoid asserting one.

### Tools and artifacts

| Fact | Why it matters in questions |
|---|---|
| **Responsible AI dashboard** (Azure Machine Learning) = one interface bringing together: **data analysis**, **model overview and fairness assessment**, **error analysis**, **interpretability**, **counterfactual analysis and perturbations (what-if)**, **causal inference** | Component scenarios |
| **Fairness assessment** evaluates **group fairness**: how predictions affect diverse groups (for example gender, ethnicity, age) | Fairness-tool scenarios |
| **Error analysis** shows how errors are **distributed**, and finds **cohorts with a higher error rate** than the benchmark | Reliability-tool scenarios |
| **Counterfactual analysis** answers *"what is the minimum change to a feature that gives a different outcome?"* **Causal inference** answers *"what is the causal effect of changing X on a real-world outcome?"* | Counterfactual-vs-causal scenarios |
| The dashboard comes with a **PDF scorecard** to export responsible AI metadata and insights for **product and compliance stakeholders** | Stakeholder-report scenarios |
| Some features (such as **what-if analysis**) need **compute** connected to the dashboard | Missing-feature scenarios |
| **Transparency Note** = helps you understand how a technology works, **the choices system owners can make that influence behavior**, and the importance of thinking about the **whole system: technology, people who use it, people affected, and the environment** | Transparency-document scenarios |
| **Defender for Cloud** alerts and recommendations appear under **Risks + alerts** in the Foundry portal | Governance scenarios |

### Agentic and operational governance

| Fact | Why it matters in questions |
|---|---|
| 2026 Transparency Report: as generative AI apps link multiple models, tools and data sources and **agentic systems add interconnection, action and autonomy**, risk is increasingly shaped by **access, permissions, memory and use over time**, which requires **more dynamic governance** | Agent-risk scenarios |
| Azure Well-Architected guidance: set **policies** at each lifecycle stage, **enforce governance**, make the **user experience safe**, implement **agentic AI safeguards**, operationalize **content safety**, **inspect incoming and outgoing data**, **handle user data appropriately** | Workload-design scenarios |
| Well-Architected: **responsible AI frequently aligns with accuracy, but accuracy alone doesn't include all safety considerations** | "Accurate = safe?" scenarios |
| Microsoft's LLMOps blog separates **deterministic** controls (RBAC, network isolation, encryption, logging) from controls for the **probabilistic** nature of AI (content safety, grounding checks) | Control-type scenarios |
| *(secondary)* Four-layer mitigation: **model**, **safety system**, **application** (system message and UX), **positioning** (user education about capabilities). Skipping a layer leaves a gap | Layer scenarios |

---

## Q1. Which principle? Similar people, different outcomes

A loan-approval model approves **90%** of applicants from one region but **60%** from another, although their income, credit history and debt are comparable. Which principle is **most directly** at stake?

- A. Reliability and safety
- B. **Fairness**
- C. Transparency
- D. Privacy and security

**Answer: B**

- **B is correct.** AI systems should treat similar people similarly and avoid affecting similar groups differently.
- **A is wrong.** The model may be perfectly consistent in its bias. The issue is equity.
- **C is wrong.** Transparency is about understanding how and why, not unequal treatment.
- **D is wrong.** No data exposure is described.

---

## Q2. Which principle? Rare conditions

A voice assistant works well in quiet offices but gives dangerous instructions in noisy environments it was never tested in. Which principle applies, and which tool helps find where it fails?

- A. Fairness. Fairness assessment
- B. **Reliability and safety.** Error analysis (find cohorts or conditions with a higher error rate), plus testing beyond the intended conditions
- C. Accountability. Impact assessment only
- D. Inclusiveness. Counterfactual analysis

**Answer: B**

- **B is correct.** The principle's question is explicitly about performing well in contexts the system wasn't originally intended for. Error analysis finds where failure concentrates.
- **A is wrong.** The problem is conditions, not group treatment. *(Though if noise correlates with a demographic, fairness could also be examined.)*
- **C is wrong.** Accountability is about oversight and responsibility.
- **D is wrong.** Counterfactuals explore feature changes to a prediction, not failure distribution.

---

## Q3. Fairness vs inclusiveness

An app can only be operated by touch. People who can't use a touch screen are unable to use it at all, and no one is treated *differently* by the algorithm. Which principle is **best** described?

- A. Fairness
- B. **Inclusiveness**, because the system should empower and engage people of all abilities
- C. Transparency
- D. Reliability and safety

**Answer: B**

- **B is correct.** Inclusiveness asks whether the system is designed for people of all abilities and backgrounds.
- **A is wrong.** Fairness concerns equitable treatment, quality of service or allocation. The scenario is about being unable to use the system. *(The two overlap in practice and Azure ML groups them, so read the scenario's emphasis.)*
- **C and D are wrong.** Not the issue.

---

## Q4. Transparency vs accountability (select TWO)

Which **TWO** scenarios are **primarily** transparency or accountability issues?

- A. Users don't realize an answer came from AI and don't know the system's limitations (**Transparency**)
- B. No named owner reviews or can override the system's high-impact decisions, and no audit trail exists (**Accountability**)
- C. The model is slower on mobile devices (reliability, not these)
- D. The training data contains rare input patterns (reliability and safety)
- E. The interface has low color contrast (inclusiveness)

**Answer: A and B**

- **A** is transparency: people must correctly understand capabilities and limits.
- **B** is accountability: humans must be responsible and in control, with oversight.
- **C, D and E** map to other principles.

---

## Q5. Privacy and security

A support chatbot, when asked cleverly, displays another customer's order details. Which principle is violated, and what does the Support page say about the goal?

- A. Fairness. Minimize stereotyping
- B. **Privacy and security.** Data must not be leaked or disclosed, and systems should be secure and respect privacy
- C. Transparency. Publish a Transparency Note
- D. Inclusiveness. Add more languages

**Answer: B**

- **B is correct.** Cross-customer data exposure is a privacy and security failure.
- **A, C and D are wrong.** Different principles. *(A Transparency Note doesn't fix a leak.)*

---

## Q6. Fairness harm types

A customer-service bot answers noticeably **less accurately for users who write in a regional dialect**, so those users get poorer service. Which fairness harm described on Microsoft's Support page is this?

- A. Resource availability
- B. **Quality of service**
- C. Stereotyping
- D. Data retention

**Answer: B**

- **B is correct.** The fairness principle covers quality of service, resource availability, and minimizing potential stereotyping.
- **A is wrong.** That concerns allocation of resources or opportunities.
- **C is wrong.** No stereotype is expressed. The service performs worse.
- **D is wrong.** Unrelated.

---

## Q7. Tool matching

Match each tool or component to the principle it **most directly supports**.

| # | Tool / component |
|---|---|
| 1 | Fairness assessment (group fairness across gender, ethnicity, age) |
| 2 | Error analysis (cohorts with higher error rates) |
| 3 | Interpretability / explanations of predictions |
| 4 | PDF scorecard shared with compliance stakeholders |
| 5 | Human-in-the-loop approval and audit trail |

Options: **(a)** Fairness, **(b)** Reliability and safety, **(c)** Transparency, **(d)** Accountability

**Answer:** 1-a, 2-b, 3-c, 4-d, 5-d

- *Mapping 3 and 4 follow the Azure ML structure and the scorecard's stated purpose. The mapping of item 5 is my reasoning from the accountability principle's "oversight and control".*

---

## Q8. Responsible AI dashboard components (select TWO)

Which **TWO** are components of the **Responsible AI dashboard** in Azure Machine Learning?

- A. **Error analysis**
- B. **Counterfactual analysis and perturbations (what-if)**
- C. Prompt Shields
- D. Groundedness detection
- E. Egress controls

**Answer: A and B**

- **A and B are correct.** The dashboard also includes data analysis, model overview and fairness assessment, interpretability and causal inference.
- **C, D and E are wrong.** They're Content Safety or Foundry guardrail features, not dashboard components.

---

## Q9. Counterfactual or causal?

Match each question to the dashboard capability.

| # | Question |
|---|---|
| 1 | "What is the **minimum change** an applicant could make to their features to get a different decision?" |
| 2 | "What is the **causal effect** of reducing red-meat consumption on diabetes progression?" |
| 3 | "In which **data cohorts** does the model make the most mistakes?" |

Options: **(a)** Counterfactual analysis, **(b)** Causal inference, **(c)** Error analysis

**Answer:** 1-a, 2-b, 3-c

---

## Q10. Dashboard prerequisites

A data scientist opens a Responsible AI dashboard but **what-if analysis is missing**. What is the most likely cause?

- A. What-if was removed from the product
- B. **No compute resource is connected**, and features that need dynamic, real-time computation such as what-if analysis need an integrated compute resource
- C. The dashboard supports only text models
- D. The model must be deleted first

**Answer: B**

- **B is correct.** The studio page states this.
- **A, C and D are wrong.** Not stated.

---

## Q11. Sharing results

A compliance team wants the **model's performance, fairness metrics and key data characteristics** in a document they can review **offline** without opening Azure ML studio. What does the dashboard provide?

- A. A live Teams channel
- B. A **PDF scorecard** exporting responsible AI metadata and insights for product and compliance stakeholders
- C. A Fairlearn package install
- D. A Content Safety API key

**Answer: B**

- **B is correct.** The scorecard exists for this purpose. *(A secondary blog also describes the scorecard as a reporting feature for technical and non-technical audiences. It was in public preview in 2022, so verify current status.)*
- **A, C and D are wrong.** Not the reporting artifact.

---

## Q12. Which tool for which model type? *(my reasoning)*

A team wants to evaluate a **generative AI agent** for hateful content, protected material and indirect attacks. A colleague suggests the Responsible AI dashboard. What is the **best** advice?

- A. Use the dashboard. It covers every model type
- B. The dashboard is an **Azure ML tool for assessing models** (fairness, error analysis, interpretability, causal). For **generative AI apps and agents**, use **Foundry evaluators** (quality and risk and safety), **red teaming** and **guardrails**. Image and text dashboards are covered by the open-source Responsible AI Toolbox
- C. Use only InterpretML
- D. Use only Purview

**Answer: B**

- **B is correct.** The dashboard page points to the open-source toolbox for image and text dashboards, and Microsoft's tools page lists "Evaluate GenAI apps" in Foundry as a separate item. The "traditional ML versus generative" split is my reasoning from those pages.
- **A is wrong.** Overstates coverage.
- **C and D are wrong.** Don't evaluate those generative risks.

---

## Q13. Three frameworks, one lifecycle (matching)

Match each stage name to the framework it comes from.

| # | Stage names |
|---|---|
| 1 | Discover, Protect, Govern |
| 2 | Identify, Measure, Mitigate, Operate |
| 3 | Govern, Map, Measure, Manage |

Options: **(a)** NIST AI RMF functions as used in Microsoft's Transparency Report, **(b)** Foundry Responsible AI overview, **(c)** Azure OpenAI Responsible AI practices

**Answer:** 1-b, 2-c, 3-a

---

## Q14. Place the activity

Place each activity in the **Discover / Protect / Govern** stages (Foundry framework).

| # | Activity |
|---|---|
| 1 | Test the agent with adversarial prompts to find jailbreak vulnerabilities |
| 2 | Enable guardrails that block harmful outputs |
| 3 | Set up continuous monitoring to detect anomalies in production |
| 4 | Review Defender for Cloud alerts in **Risks + alerts** |

Options: **(a)** Discover, **(b)** Protect, **(c)** Govern

**Answer:** 1-a, 2-b, 3-c, 4-c

- Defender alerts are a governance and security-posture signal. *(Item 4 is my reasoning. The page lists the alerts under "View and respond to security alerts" next to the three stages.)*

---

## Q15. Identify stage

At the **Identify** stage (Azure OpenAI practices), which activities are recommended?

- A. Deploy to production and wait for complaints
- B. **Identify and prioritize potential harms** through an **impact assessment, iterative red teaming, stress testing and analysis**, starting as early as possible
- C. Fine-tune the model
- D. Increase the token limit

**Answer: B**

- **B is correct.** The earlier you begin identifying harms, the more effective you can be at mitigating them.
- **A is wrong.** Reactive.
- **C and D are wrong.** Not identification.

---

## Q16. Measure stage

A team lists harms and then jumps straight to mitigations without any numbers. Which stage did they skip, and what does it involve?

- A. Operate. Writing a runbook
- B. **Measure.** Establish clear metrics, create measurement test sets, and run iterative, systematic testing (manual and automated) to learn the **frequency and severity** of harms
- C. Identify. Brainstorming harms
- D. Govern. Writing policies

**Answer: B**

- **B is correct.** Measurement informs prioritization and shows whether a mitigation works.
- **A, C and D are wrong.** They don't match the described gap.

---

## Q17. Mitigate and re-measure

After adding prompt changes and guardrails, a team declares the risk resolved. What does the Azure OpenAI guidance say they should do next?

- A. Nothing. Mitigation is complete
- B. **Repeat measurement** to test whether the mitigations are effective
- C. Delete the test set
- D. Disable monitoring

**Answer: B**

- **B is correct.** The Mitigate stage explicitly calls for repeating measurement after mitigations.
- **A is wrong.** No evidence of effectiveness.
- **C and D are wrong.** Remove verification.

---

## Q18. Impact Assessment timing

When does the Responsible AI Standard v2 expect the **Impact Assessment**?

- A. After launch, once incidents occur
- B. **Early in development**, typically when defining the product vision and requirements, and **reviewed and approved before development starts**
- C. Only for systems already in production
- D. Only when a regulator asks

**Answer: B**

- **B is correct.** Requirements A1.1 and A1.2.
- **A and C are wrong.** Too late.
- **D is wrong.** The Standard requires it for AI systems as part of development.

---

## Q19. Impact Assessment content (select TWO)

Which **TWO** items belong in the **Impact Assessment** template?

- A. **Intended uses**, including stakeholders, potential benefits and harms
- B. **Adverse impact**, including restricted uses, known limitations, impact of failure and misuse, and sensitive uses
- C. The model's source code listing
- D. Customer credit card numbers
- E. A marketing slogan

**Answer: A and B**

- **C, D and E are wrong.** Not part of the template structure.

---

## Q20. Transparency Note scope

A developer thinks a **Transparency Note** is just a model spec sheet. What is the better description?

- A. A list of GPU specifications
- B. A document that helps you understand how the technology works and **the choices system owners can make that affect performance and behavior**, and stresses thinking about the **whole system: the technology, the people who use it, the people affected, and the environment**
- C. A legal contract
- D. A billing statement

**Answer: B**

- **B is correct.** From the Content Safety Transparency Note. Notes are part of putting the AI principles into practice.
- **A, C and D are wrong.** Not what it is.

---

## Q21. Accuracy isn't enough

A team says: *"Our model's accuracy is 97%, so it satisfies Responsible AI."* What does Microsoft's Azure Well-Architected guidance say?

- A. Accuracy is the only RAI metric
- B. **Responsible AI frequently aligns with accuracy, but accuracy alone doesn't include all safety considerations.** Validate fairness, safety, privacy and the other principles explicitly
- C. Accuracy is irrelevant
- D. High accuracy removes the need for governance

**Answer: B**

- **B is correct.** Direct statement from the guidance.
- **A and D are wrong.** Overclaim.
- **C is wrong.** Accuracy and RAI metrics are typically interconnected.

---

## Q22. Deterministic vs probabilistic controls

Match each control to the type of risk it addresses, following Microsoft's LLMOps blog.

| # | Control |
|---|---|
| 1 | RBAC, network isolation, encryption, application logging |
| 2 | Content safety classifiers, groundedness checks, Prompt Shields |

Options: **(a)** Traditional, **deterministic** security and platform controls, **(b)** Controls for the **probabilistic** nature of generative AI

**Answer:** 1-a, 2-b

- Deterministic controls give hard limits. Probabilistic classifiers can miss or over-flag, so combine both layers.

---

## Q23. Layered mitigation *(secondary)*

An exam item describes four mitigation layers: model, safety system, application, positioning. A team has chosen a good model and enabled content filters but gives users **no guidance on what the assistant can and cannot do**. Which layer is missing?

- A. Model
- B. Safety system
- C. Application (prompt and UX)
- D. **Positioning** (user education about capabilities and limitations)

**Answer: D**

- **D is correct.** Positioning covers how you present the system and educate users, and it supports transparency.
- **A, B and C are wrong.** Already covered in the scenario.

> The four-layer list comes from a third-party guide that summarizes Microsoft's layered approach. The Microsoft Developer Community blog on mitigation layers covers the same idea in more detail. Verify the exact labels before relying on them.

---

## Q24. Agent risk shifts with permissions and memory

A team deployed a read-only FAQ bot and then gave the same agent **write access to a CRM, long-term memory and the ability to call external tools**. Which statement best reflects Microsoft's 2026 governance direction?

- A. No new review is needed because the model is unchanged
- B. As systems become more agentic, risk is increasingly shaped by **access, permissions, memory and use over time**, so governance must be **more dynamic**: re-assess risks, apply least privilege, add approvals and monitoring, and re-evaluate after each capability change
- C. Governance applies only at model training
- D. Only content filters are required

**Answer: B**

- **B is correct.** The 2026 Transparency Report ties risk to access, permissions, memory and use over time.
- **A is wrong.** Capability changes alter the risk even if the model is the same.
- **C is wrong.** Governance continues after release.
- **D is wrong.** Content filters don't cover permission and action risks.

> The specific controls in option B (least privilege, approvals, monitoring, re-evaluation) are my reasoning, applied from other Microsoft guidance covered in the Guardrails and Autonomous Agents sets.

---

## Q25. Accountability in practice

Which design choice **best supports accountability** for an AI system that influences hiring decisions?

- A. Let the model make final decisions and hide that AI is involved
- B. Keep **humans in control** of consequential decisions, document an **owner**, record an **audit trail** (for example tracing and decision logs), and provide a way to **review and override** outcomes
- C. Remove all logging for privacy
- D. Give the model admin access

**Answer: B**

- **B is correct.** Accountability is oversight so humans can be accountable and in control.
- **A is wrong.** Hiding AI use violates transparency, and removing humans reduces accountability.
- **C is wrong.** Removes the audit trail. Use minimization and retention controls instead.
- **D is wrong.** Increases risk.

---

## Q26. Whole-system view (select TWO)

Which **TWO** statements reflect the idea behind Microsoft's Transparency Notes?

- A. An AI system includes **the technology, the people who use it, the people affected by it, and the deployment environment**
- B. Fitness for purpose depends on understanding **capabilities, limitations and how to achieve the best performance**
- C. The model alone determines system behavior
- D. Limitations should be hidden to avoid worrying users
- E. Transparency Notes replace the need for testing

**Answer: A and B**

- **C is wrong.** The whole system matters.
- **D is wrong.** Transparency is about open communication of limits.
- **E is wrong.** Notes inform testing and design. They don't replace them.

---

## Q27. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | Microsoft's six principles are fairness, reliability and safety, privacy and security, inclusiveness, transparency and accountability | **Yes** |
| 2 | The Impact Assessment is completed after the system launches | **No** |
| 3 | Discover, Protect, Govern and Identify, Measure, Mitigate, Operate are two descriptions of the same RAI lifecycle thinking | **Yes** |
| 4 | The Responsible AI dashboard includes error analysis and fairness assessment | **Yes** |
| 5 | High accuracy alone shows that a system is responsible | **No** |
| 6 | A guardrail or classifier gives a deterministic guarantee that no harmful output will occur | **No** |
| 7 | Accountability means humans should be responsible and in control | **Yes** |

**Why:** 1. The six principles. 2. It happens early, before development starts. 3. Both are organized around finding risks, measuring, mitigating and governing or operating, and each lines up closely with the NIST functions. *(The "same thinking" wording is my reasoning. The pages call them different framings.)* 4. Both are named dashboard components. 5. Accuracy doesn't cover all safety considerations. 6. Classifiers are probabilistic and can produce false positives and false negatives. 7. The principle's stated meaning.

---

## Q28. Ordering: responsible release of a generative AI feature

Order the steps.

1. Complete an **Impact Assessment** early and get reviewer approval
2. **Identify and prioritize** harms (red teaming, stress testing)
3. **Measure** harms with metrics and test sets
4. **Mitigate** (system message, guardrails, UX) and **repeat measurement**
5. **Operate**: deployment readiness, monitoring and governance after release

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Similar people, different outcomes | Fairness (group fairness, quality of service, stereotyping) |
| Fails in unusual conditions, unsafe output | Reliability and safety |
| Leaks personal data, insecure | Privacy and security |
| Not usable by people with disabilities | Inclusiveness |
| People don't understand capabilities, limits or how decisions are made | Transparency |
| No owner, no oversight, no human control | Accountability |
| Fairness assessment | Group fairness across sensitive groups |
| Error analysis | Cohorts with higher error rates |
| Minimum change for a different outcome | Counterfactual analysis |
| Effect of changing X on a real outcome | Causal inference |
| Report for compliance reviewers | PDF scorecard |
| What-if missing | No compute connected |
| Discover / Protect / Govern | Foundry RAI overview |
| Identify / Measure / Mitigate / Operate | Azure OpenAI RAI practices |
| Govern / Map / Measure / Manage | NIST AI RMF, as in the Transparency Report |
| After mitigating | Repeat measurement |
| Impact Assessment timing | Early, before development starts, with approvals |
| Transparency Note | Whole system: technology, people, environment |
| Accuracy 97% so safe? | No. Accuracy alone isn't all safety |
| RBAC and network isolation vs classifiers | Deterministic vs probabilistic |
| Agent gains permissions and memory | Risk changes, so govern dynamically |
| Defender alerts in Foundry | Risks + alerts |

## Memory Aid

```text
SIX PRINCIPLES  : F-R-P-I-T-A
  Fairness            = equitable treatment, quality of service, no stereotyping
  Reliability+safety  = works and fails safely, even beyond intended conditions
  Privacy+security    = data protected, system secure
  Inclusiveness       = all abilities and backgrounds
  Transparency        = people understand capabilities, limits, decisions
  Accountability      = humans responsible and in control (oversight)

LIFECYCLES (same spirit, different labels)
  Foundry   : DISCOVER -> PROTECT -> GOVERN
  Azure OAI : IDENTIFY -> MEASURE -> MITIGATE (re-measure) -> OPERATE
  NIST      : GOVERN, MAP, MEASURE, MANAGE

START EARLY : Impact Assessment (Standard v2, goal A1) before development
TOOLS       : RAI dashboard (fairness, error analysis, interpretability, counterfactual, causal) + scorecard
              Transparency Notes | Fairlearn | InterpretML | PyRIT | Foundry evaluators + guardrails
AGENTS      : risk grows with access, permissions, memory, time -> dynamic governance
```

## Sources Used (retrieved this session)

- Microsoft AI: Responsible AI Principles and Approach (six principle statements and questions)
- Microsoft Support: What is responsible AI? (fairness as quality of service, resource availability and stereotyping, privacy and security, accountability wording)
- Microsoft Learn (Azure Machine Learning): What is Responsible AI? (principle descriptions, fairness assessment, error analysis, transparency)
- Microsoft Learn (Azure Machine Learning): Assess AI systems by using the Responsible AI dashboard (components, scorecard, counterfactual and causal questions, open-source toolbox for image and text dashboards)
- Microsoft Learn (Azure Machine Learning): Use the Responsible AI dashboard in Azure Machine Learning studio (compute needed for what-if)
- Microsoft Responsible AI Standard v2, General Requirements (June 2022) (goals structure, A1.1 and A1.2 impact assessment timing and approvals)
- Microsoft Responsible AI Impact Assessment Guide (June 2022) (template sections)
- Microsoft AI: Responsible AI Tools and Practices (tools list, map, measure and manage framing)
- Microsoft Learn: Responsible AI for Microsoft Foundry (Discover, Protect, Govern, Risks + alerts)
- Microsoft Learn: Overview of responsible AI practices for Azure OpenAI models (Identify, Measure, Mitigate, Operate, correspondence to NIST AI RMF, repeat measurement)
- Microsoft: Responsible AI Transparency Reports 2025 and 2026 (NIST functions govern, map, measure, manage with defense in depth. 2026 trends on agentic risk, access, permissions, memory and dynamic governance)
- Microsoft Learn: Transparency note for Azure AI Content Safety (what a Transparency Note is, whole-system view)
- Microsoft Learn: Responsible AI in Azure workloads, Well-Architected Framework (recommendation list, accuracy versus safety statement)
- Microsoft Azure Blog (Sarah Bird, Dec 2023): Infuse responsible AI tools and practices in your LLMOps (deterministic vs probabilistic framing)
- Microsoft Azure Responsible AI product page and Microsoft Learn training module "Embrace responsible AI principles and practices" (context, governance system)
- *(secondary)* Cloud Evolvers guide: four-layer mitigation (model, safety system, application, positioning). The Microsoft Developer Community "Responsible AI Mitigation Layers" blog covers the same topic, but only part of its text was retrieved.
- *(secondary)* Microsoft Community Hub blogs (2021 and 2022) on the Responsible AI dashboard and scorecard (preview and GA dates for the scorecard)
- *My reasoning*: the principle-versus-scenario judgments in Q2, Q3 and Q6 where principles overlap, the generative-versus-traditional tooling split in Q12, the controls listed in Q24, and the item-level mappings noted inside Q7 and Q14.
