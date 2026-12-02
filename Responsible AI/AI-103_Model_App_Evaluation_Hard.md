# AI-103: Model / App Evaluation (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **choosing the right evaluator for a model or app, preparing datasets, picking an evaluation approach, comparing models with leaderboards, and using the evaluation SDK.**
> Facts below come from sources retrieved in this session (listed at the end). Several items are labeled **preview**, so verify them against your exam's skills outline.
> Related sets: *Agent Evaluation / Monitoring* (agent evaluators, tracing) and *Evaluation + Responsible AI* (risk and safety evaluators, guardrails).

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| Evaluations run your **model or agent against test data** and score outputs with **built-in or custom evaluators**. Use them **before deployment** (validate) or **after deployment** (monitor) | Purpose scenarios |
| Evaluator families in the built-in reference: **General purpose** (Coherence, Fluency), **Textual similarity** (Similarity, F1, BLEU, GLEU, ROUGE, METEOR), **RAG** (Retrieval, Document Retrieval, Groundedness, Groundedness Pro, Relevance), **Risk and safety**, **Agent**, **Rubric (preview)**, **Azure OpenAI graders**, **Custom (preview)** | Family-matching scenarios |
| **Textual similarity metrics** (F1, BLEU, GLEU, ROUGE, METEOR) compare the response against **ground truth** by token or n-gram overlap, so they **need a reference answer**. **Similarity** is **AI-assisted** | "Needs ground truth?" scenarios |
| **F1 Score** = harmonic mean of precision and recall of **token overlap**. **BLEU** is associated with **translation quality** (n-gram overlap) | Metric-definition scenarios |
| **Groundedness** = how grounded the response is in the **retrieved context**. Returns **1-5** using **model-based judgment** | RAG hallucination scenarios |
| **Groundedness Pro (preview)** = same question via **Azure AI Content Safety**. Returns **binary pass/fail** and **needs no model deployment** | "No judge model available" scenarios |
| **Relevance** = how relevant the response is to the **query**. **Retrieval** = how well the system **retrieves relevant information**. **Document Retrieval** = retrieval accuracy **given ground truth** | RAG failure-location scenarios |
| **AI-assisted quality evaluations need an Azure OpenAI connection with a deployed GPT model** (judge). The user needs the **Foundry User** role on the project | Prerequisite scenarios |
| Portal evaluation targets: **Agent**, **Model**, or **Dataset** (a test dataset in **CSV or JSONL** containing **existing outputs**) | Target-selection scenarios |
| A dataset is a **reusable collection of test cases** (typically **JSONL**, one JSON object per line). Use it for **regression testing, CI/CD quality gates, and comparing runs** | Dataset scenarios |
| If a dataset already contains **completed responses**, Foundry **evaluates those directly**. If you run the evaluation **against a model or agent**, Foundry **generates a new response** per input and **ignores** stored responses | "Why did scores change?" scenarios |
| **Evaluation level:** **turn-level** scores one response using prior messages as context. **Conversation-level** scores the whole interaction (`evaluation_level` on the run) | Granularity scenarios |
| You don't always need a dataset: evaluate **by response ID** or **traces** in Application Insights | Production-data scenarios |
| Data sources: **curated** (upload versioned dataset), **synthetic** (generate from an agent definition, prompt or reference file), **traces to dataset**, **simulated multi-turn scenarios** | Data-prep scenarios |
| **Azure AI Evaluation SDK** (`azure-ai-evaluation`, Python): **Evaluators** score individually or with the **`evaluate` API** (dataset or application, built-in or custom). Categories: **AI-assisted quality**, **NLP** (F1, ROUGE, GLEU, BLEU, METEOR), **risk and safety**, **composite** (`QAEvaluator`, `ContentSafetyEvaluator`) | SDK scenarios |
| **Custom evaluators:** **code-based** (deterministic metrics such as token usage) or **prompt-based** (LLM judge with your own criteria) | "Built-in doesn't fit" scenarios |
| **Model leaderboards (preview)** compare **quality, safety, estimated cost, throughput**. Also **trade-off charts** (for example quality vs cost), **scenario leaderboards**, and **side-by-side compare**. Embedding models have **quality** benchmarks. Needs a **paid** Azure subscription (free/trial won't work) and at least **Reader** on the project | Model-selection scenarios |
| Benchmarks are **industry-standard and general**. Best practice: also evaluate with **your own data (private benchmarks)** before choosing | "Leaderboard isn't enough" scenarios |
| Best practice: combine **offline** (curated datasets) and **online** (production) evaluation, mix **human review** with **automated** scoring, and use **LLM-as-a-judge** with a rubric | Strategy scenarios |

## Evaluator Quick Reference

| Evaluator | Needs ground truth? | Needs judge model? | Measures | Trap |
|---|---|---|---|---|
| **Coherence** | No | Yes (AI-assisted) | Logical consistency and flow | Not factual accuracy |
| **Fluency** | No | Yes | Natural language quality and readability | Fluent but wrong is possible |
| **Relevance** | No | Yes | Response relevance to the query | Not grounding in sources |
| **Groundedness** | No (needs context) | Yes | Grounded in **retrieved context**, 1-5 | Not the same as relevance |
| **Groundedness Pro** (preview) | No (needs context) | **No** (Content Safety) | Same, **pass/fail** | Binary, not 1-5 |
| **Retrieval** | No | Yes | Quality of retrieved information | Search quality, not answer quality |
| **Document Retrieval** | **Yes** | No | Retrieval accuracy vs ground truth | Needs labeled relevant docs |
| **Similarity** | **Yes** | Yes | AI-assisted similarity to ground truth | Not the same as F1 |
| **F1 / BLEU / GLEU / ROUGE / METEOR** | **Yes** | No | Token / n-gram overlap with ground truth | Overlap isn't meaning |

---

## Q1. Group by purpose

Match each question to the evaluator **family** most likely to answer it.

| # | Question |
|---|---|
| 1 | Is the text readable and natural? |
| 2 | Does the answer overlap the reference answer word-for-word? |
| 3 | Does the answer stay faithful to the retrieved passages? |
| 4 | Does the answer contain hateful or violent language? |

Options: **(a)** General purpose, **(b)** Textual similarity, **(c)** RAG, **(d)** Risk and safety

**Answer:** 1-a, 2-b, 3-c, 4-d

---

## Q2. RAG: where is the failure?

A RAG chatbot gives wrong answers. The **Relevance** score is high, but **Groundedness** is low and **Retrieval** is high. What is the **most likely** problem?

- A. The retriever is returning irrelevant documents
- B. The model **writes on-topic answers that aren't supported by the retrieved context** (it adds or invents details). Tighten grounding instructions, reduce free generation and verify citations
- C. The documents are too short to index
- D. The embedding dimension is wrong

**Answer: B**

- **B is correct.** Retrieval is good and the answer is relevant, but the claims aren't grounded in the retrieved text.
- **A is wrong.** High Retrieval says the retriever works.
- **C and D are wrong.** Retrieval is fine, so indexing and embeddings aren't the failing part.

---

## Q3. RAG: the opposite pattern

For the same chatbot after a change, **Groundedness is high** (the answer follows the retrieved text) but **Retrieval is low** and **Relevance is low**. What happened?

- A. The model hallucinates
- B. The retriever now fetches **the wrong passages**, and the model faithfully summarizes them. Fix retrieval (chunking, hybrid search, query rewriting, ranking)
- C. The prompt is too short
- D. The model's temperature is too high

**Answer: B**

- **B is correct.** A grounded answer built on irrelevant context is still a wrong answer. The root cause is retrieval.
- **A is wrong.** Faithful to the context isn't hallucination.
- **C and D are wrong.** They don't explain low Retrieval.

---

## Q4. No judge model available

A team must score groundedness in an environment where they **cannot deploy a GPT judge model**, and they want a **pass/fail** result. Which option fits best?

- A. Groundedness (the 1-5 model-based evaluator)
- B. **Groundedness Pro (preview)**, which uses Azure AI Content Safety, returns **binary pass/fail** and **needs no model deployment**
- C. BLEU
- D. Coherence

**Answer: B**

- **B is correct.** Content Safety performs the judgment, so no deployment is needed.
- **A is wrong.** It uses a model-based judgment, so it needs a judge deployment.
- **C is wrong.** BLEU measures n-gram overlap with ground truth, not grounding.
- **D is wrong.** Coherence measures logical flow.

---

## Q5. Needs a reference answer (select TWO)

Which **TWO** evaluators **require ground truth** (a reference answer or labels) to produce a score?

- A. **F1 Score**
- B. **Coherence**
- C. **Document Retrieval**
- D. **Fluency**
- E. **Relevance**

**Answer: A and C**

- **A is correct.** F1 is computed from token overlap between response and ground truth.
- **C is correct.** Document Retrieval measures retrieval accuracy given ground truth.
- **B, D and E are wrong.** Coherence, Fluency and Relevance can score from the query and response alone.

---

## Q6. Overlap metric trap

A summarization app is **paraphrasing correctly**, with different wording from the reference summaries. **ROUGE and BLEU scores are low** although human reviewers rate the summaries highly. What is the **best interpretation**?

- A. The model is failing, so retrain it
- B. Overlap-based metrics reward **matching words or n-grams**, so valid paraphrases can score low. Add **AI-assisted** quality evaluators (for example Similarity, Coherence) and **human review**
- C. The dataset is too large
- D. ROUGE only works for code

**Answer: B**

- **B is correct.** Token and n-gram overlap isn't the same as meaning. Combine metric types and humans.
- **A is wrong.** The humans rate the output highly.
- **C and D are wrong.** Neither explains the gap.

---

## Q7. Same dataset, different scores

A team uploads a JSONL dataset that **already contains model responses**. They then run the evaluation **against a different model deployment** and are surprised that the old responses were ignored. Why?

- A. A bug in the portal
- B. When you **run an evaluation against a model or agent**, Foundry **generates a new response for each input** and **ignores any stored responses**. To score stored responses, evaluate the **dataset directly**
- C. JSONL files can't hold responses
- D. Evaluators can't read the messages field

**Answer: B**

- **B is correct.** This is the documented behavior.
- **A, C and D are wrong.** The behavior is by design, and the `messages` field holds interactions.

---

## Q8. Choose the evaluation target

You have a CSV of 5,000 **past chatbot answers** and want quality scores **without invoking any model or agent again**. Which portal evaluation target fits?

- A. Agent
- B. Model
- C. **Dataset** (CSV or JSONL with pre-existing outputs)
- D. Leaderboard

**Answer: C**

- **C is correct.** A dataset evaluation scores existing outputs.
- **A and B are wrong.** Those targets run new generations.
- **D is wrong.** Leaderboards compare catalog models on public benchmarks and don't score your data.

---

## Q9. Turn-level or conversation-level?

A support agent handles 8-turn troubleshooting dialogues. You want **one score for how the whole interaction went**, not per response. What should you configure?

- A. **Conversation-level** evaluation (`evaluation_level`), with evaluators that support it
- B. Turn-level evaluation only
- C. Reduce the dataset to one turn
- D. Use BLEU

**Answer: A**

- **A is correct.** Conversation-level scores the complete interaction. Turn-level scores an individual response with prior messages as context. The dataset and evaluators must support the chosen level.
- **B is wrong.** It gives separate per-response scores.
- **C is wrong.** It throws away the context you want to judge.
- **D is wrong.** BLEU is a reference-based overlap metric.

---

## Q10. Prerequisite for AI-assisted scoring

A portal evaluation using **Coherence, Relevance and Groundedness** fails to start. The project has an agent, test data and the Foundry User role, but **no connection to a deployed GPT model**. What is missing?

- A. A Cosmos DB account
- B. An **Azure OpenAI connection with a deployed GPT model** to act as the judge for AI-assisted quality evaluators
- C. A fine-tuned model
- D. A vector index

**Answer: B**

- **B is correct.** AI-assisted quality evaluations require a judge model.
- **A, C and D are wrong.** None is a prerequisite.

---

## Q11. SDK evaluators (select TWO)

In the **Azure AI Evaluation SDK** (`azure-ai-evaluation`), which **TWO** statements are correct?

- A. **Evaluators** can score individually or be used with the **`evaluate` API**, which can evaluate a **dataset or an application** with built-in or custom evaluators
- B. Built-in evaluators include **AI-assisted quality**, **NLP** (F1, ROUGE, GLEU, BLEU, METEOR), **risk and safety**, and **composite** (`QAEvaluator`, `ContentSafetyEvaluator`) categories
- C. The SDK can only evaluate data uploaded to the portal
- D. The SDK can't create custom evaluators
- E. The SDK is only for C#

**Answer: A and B**

- **C is wrong.** It evaluates existing data and applications from code.
- **D is wrong.** Custom evaluators are supported.
- **E is wrong.** The SDK is a Python library (Python 3.9+).

---

## Q12. Custom evaluator type

A team wants a metric that **checks whether total tokens per interaction stay under a fixed limit**. Built-in evaluators don't cover this. Which approach is **best**?

- A. A **prompt-based** evaluator using an LLM judge
- B. A **code-based** custom evaluator (deterministic metric computed from token counts)
- C. Groundedness
- D. Ask users to count tokens

**Answer: B**

- **B is correct.** Deterministic, numeric checks fit code-based evaluators.
- **A is wrong.** An LLM judge is for subjective criteria. It's costly and non-deterministic for a simple numeric check.
- **C is wrong.** It measures grounding.
- **D is wrong.** Not automated.

---

## Q13. Leaderboard dimensions (select TWO)

In Foundry's **model leaderboards (preview)**, which **TWO** are among the benchmark dimensions you can sort and compare?

- A. **Quality**
- B. **Estimated cost**
- C. Number of GitHub stars
- D. Developer count
- E. Brand popularity

**Answer: A and B**

- **A and B are correct.** The leaderboards cover quality, safety, estimated cost and throughput. Trade-off charts plot two metrics together, such as quality vs cost.
- **C, D and E are wrong.** Not benchmark dimensions.

---

## Q14. Leaderboard isn't the last step

A team picks the **top quality-index model** on the leaderboard for a Tamil-language HR assistant with internal policies, and deploys it directly. What is the **best recommendation**?

- A. Fine. The leaderboard guarantees fit for any scenario
- B. Treat leaderboard results as a **shortlist**. Then **evaluate shortlisted models on your own data (a private benchmark)**, covering language, policies, safety and cost, before choosing
- C. Choose the cheapest model without testing
- D. Skip evaluation because the model is large

**Answer: B**

- **B is correct.** Leaderboards use industry-standard public benchmarks. They don't reflect your domain, language or data, so use them to narrow down and then test with your own data.
- **A and D are wrong.** Public benchmarks don't guarantee scenario fit.
- **C is wrong.** Skipping evaluation risks quality and safety.

---

## Q15. Leaderboard prerequisites

A user with a **free trial** Azure subscription can't use the model leaderboards. What does the documentation say?

- A. Leaderboards need a **paid Azure subscription with a valid payment method** (free or trial won't work), and at least **Reader** on the Foundry project
- B. Leaderboards need an on-premises GPU
- C. Leaderboards need no subscription
- D. Leaderboards need Global Administrator

**Answer: A**

- **A is correct.** This matches the stated prerequisites for the feature (preview).
- **B, C and D are wrong.** None is a stated requirement.

---

## Q16. Offline plus online

A team only evaluates once, on a curated test set before launch. Six weeks later, production quality drops as user questions shift. Which strategy fixes the gap?

- A. Evaluate only once per year
- B. Combine **offline** evaluation (curated datasets, CI/CD gates) with **online** evaluation of **production traffic** (for example, evaluating traces or response IDs), and use human review for nuance
- C. Stop evaluating
- D. Only increase the context window

**Answer: B**

- **B is correct.** A mature approach uses offline and online evaluation, automated and human review, plus continuous monitoring.
- **A and C are wrong.** Leaves drift undetected.
- **D is wrong.** Unrelated.

---

## Q17. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | Groundedness (1-5) and Groundedness Pro (pass/fail) are the same evaluator | **No** |
| 2 | F1, BLEU, ROUGE and METEOR compare responses against ground truth | **Yes** |
| 3 | A reusable evaluation dataset is useful for regression testing and CI/CD quality gates | **Yes** |
| 4 | Evaluating by response ID requires you to build a dataset first | **No** |
| 5 | Leaderboard benchmark scores replace evaluation on your own data | **No** |
| 6 | The evaluation SDK can evaluate both datasets and applications | **Yes** |

**Why:** 1. Different implementations: model-based 1-5 vs Content Safety binary with no deployment. 2. They are overlap metrics against references. 3. Stable test sets are rerun across versions. 4. You can evaluate Foundry responses directly. 5. Use benchmarks to shortlist, then test your own data. 6. The `evaluate` API supports both.

---

## Q18. Ordering: from model choice to release

Order the steps for selecting and validating a model for a new RAG app.

1. Shortlist models using **leaderboards** (quality, safety, cost, throughput)
2. Build a **dataset** of representative test cases with expected answers
3. Run **evaluations** (quality, RAG and risk/safety evaluators) on each shortlisted model
4. Compare results, pick a model, and set **acceptance thresholds**
5. Deploy and keep running **online evaluation** and monitoring

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Logical flow / readability | Coherence / Fluency |
| Answer relevant to the question | Relevance |
| Answer faithful to retrieved passages | Groundedness |
| Grounding check with no judge model, pass/fail | Groundedness Pro (preview) |
| Did the retriever fetch good chunks | Retrieval (and Document Retrieval with ground truth) |
| Token or n-gram overlap with a reference | F1, BLEU, GLEU, ROUGE, METEOR |
| Needs a reference answer | Overlap metrics, Similarity, Document Retrieval |
| Fails to start, AI-assisted evaluators | Missing Azure OpenAI GPT judge connection |
| Score existing outputs | Dataset evaluation (CSV or JSONL) |
| Stored responses ignored | Run was against a model or agent, so it generated new ones |
| One score for the whole dialogue | Conversation-level evaluation |
| Regression tests in CI/CD | Reusable versioned JSONL dataset |
| Evaluate production without a dataset | Response ID or traces |
| Deterministic custom metric | Code-based custom evaluator |
| Subjective custom criteria | Prompt-based custom evaluator (LLM judge) |
| Compare models on quality/safety/cost/throughput | Model leaderboards (preview), trade-off charts |
| Leaderboard says best model | Shortlist, then test with your own data |
| Quality drifts after launch | Offline + online evaluation, continuous monitoring |

## Memory Aid

```text
GENERAL    : Coherence, Fluency            (no reference needed)
SIMILARITY : F1, BLEU, GLEU, ROUGE, METEOR (reference REQUIRED, overlap)
RAG        : Retrieval -> Relevance -> Groundedness
             (did we FIND it?) (did we ANSWER it?) (did we STAY faithful?)
JUDGE      : AI-assisted = needs GPT judge | Groundedness Pro = Content Safety, no deployment
DATA       : curated | synthetic | traces | response IDs   -> JSONL / CSV
TARGET     : Agent | Model | Dataset
CHOOSE A MODEL : leaderboard (shortlist) -> private benchmark (decide) -> thresholds -> monitor
```

## Sources Used (retrieved this session)

- Microsoft Learn: Built-in evaluators reference (families, Groundedness vs Groundedness Pro, RAG evaluators, textual similarity)
- Microsoft Learn: Run evaluations from the Microsoft Foundry portal (targets, approaches, prerequisites, Foundry User role)
- Microsoft Learn: Evaluation datasets in Microsoft Foundry (JSONL, messages field, stored responses ignored, evaluation level, response ID and traces)
- PyPI: azure-ai-evaluation (evaluators, `evaluate` API, categories, Python 3.9+)
- Microsoft Learn: Compare models using the model leaderboard (preview), and Model benchmarks and leaderboards in Microsoft Foundry (quality, safety, cost, throughput, scenario leaderboards, embedding benchmarks)
- Microsoft Foundry Community Hub blog: How Microsoft Evaluates LLMs in Azure AI Foundry (offline/online, private benchmarks, LLM-as-a-judge)
- Microsoft Foundry Community Hub blog: Evaluating AI Agents, a practical guide (dataset building blocks)
- Microsoft ISE Developer Blog: Customizable and Extensible Evaluation of a GenAI Application (code-based vs prompt-based custom evaluators)
- Secondary: Praveen Kumar Sreeram's blog (side-by-side model comparison in the playground), Jamie Maguire's blog (Microsoft.Extensions.AI.Evaluation for .NET). The interpretation of the Q2, Q3 and Q6 failure patterns is my own reasoning from evaluator definitions, not quoted from Microsoft.
