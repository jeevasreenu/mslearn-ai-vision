# AI-103: Relevance (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **two meanings of "relevance"**: (1) the **Relevance evaluator** (does the final answer address the query?) and (2) **search relevance** in Azure AI Search (are the retrieved results the right ones, and how is ranking tuned?).
> Facts below come from sources retrieved in this session (listed at the end).
> Naming note: current Learn pages call the search service **Foundry IQ (Azure AI Search)**. Older material says **Azure AI Search**. Same service.

## Core Facts You Must Know First

### Part A: Relevance as an evaluation metric

| Fact | Why it matters in questions |
|---|---|
| **RAG triad:** **Retrieval** (is the search output relevant and useful for the query?), **Groundedness** (is the response supported by the retrieved docs?), **Relevance** (does the final response address the query?) | "Which metric failed?" scenarios |
| **Relevance evaluator** = **system evaluation**. Measures the **accuracy, completeness and direct relevance** of the **response to the query**. **No ground truth needed.** Output: **Pass/Fail** based on a threshold on a **1-5 scale** | Definition and prerequisite scenarios |
| **Retrieval evaluator** = **process evaluation**. Uses an **LLM judge** to assess how relevant the **retrieved context chunks** are to the query. **No ground truth needed** | "Textual quality of retrieved context" scenarios |
| **Document Retrieval evaluator** = **process evaluation**. Needs **query relevance labels (ground truth)**. Outputs search-quality metrics: **Fidelity, NDCG, XDCG, Max Relevance, Holes** (with Pass/Fail) | "Tune search parameters precisely" scenarios |
| **Groundedness** = **precision** aspect (no content outside the grounding context). **Response Completeness (preview)** = **recall** aspect (doesn't miss critical information versus ground truth) | Precision-vs-recall scenarios |
| Best practice: evaluate the **end-to-end** response with the **reference-free** triad evaluators (**Groundedness** and **Relevance**). When retrieval is the bottleneck and you have labels, use **Document Retrieval** with golden metrics such as **XDCG** and **Max Relevance** | Strategy scenarios |
| Evaluator outputs carry a **score plus a reason**. Use the reason to debug low scores | Debugging scenarios |

### Part B: Relevance in Azure AI Search

| Fact | Why it matters in questions |
|---|---|
| "The true measure of relevance is how well a retrieved set of results meets your customer and user information needs" | Definition scenarios |
| **Two main strategies** for highly relevant results: **(1) Hybrid search with semantic ranker**, **(2) Agentic retrieval** (LLM-based query planning and answer synthesis) | Strategy-selection scenarios |
| **Hybrid search** = **keyword** (precise, verbatim) + **vector** (semantic similarity) queries in **parallel**, **merged** (ranked), then **rescored by the semantic ranker**. Each offsets the other's weaknesses | Hybrid scenarios |
| **L1 ranking**: BM25 or RRF (for hybrid). **L2 semantic ranker**: rescores the **top 50** results using language-understanding models | Pipeline-order scenarios |
| Semantic ranker also provides **captions** (relevant passages) and **answers** (extracted direct answers) | Feature scenarios |
| Semantic ranker requires **Basic tier or higher** (not Free) and is **billed separately** | Prerequisite scenarios |
| **Scoring profiles** = custom boosting logic (for example freshness, tags). They run in L1, and with semantic ranking they can run **again after reranking** | Boosting scenarios |
| To make the scoring profile determine the final order after semantic reranking: semantic configuration uses **`"rankingOrder": "boostedRerankerScore"`** and the profile must define **functions**. The response adds **`@search.rerankerBoostedScore`** | Final-order scenarios |
| **Boosted score has no guaranteed 0-4 range** (normal `@search.rerankerScore` is 0-4). Results sort by `@search.rerankerBoostedScore` when a scoring profile is used | Score-range scenarios |
| **No boosting** if the scoring profile contains **only weighted text fields**. Boosting applies to **scoring profile functions** | "Boost has no effect" scenarios |
| **Agentic retrieval doesn't accept `scoringProfile` / `scoringParameters`**. The index's default scoring profile only influences first-stage candidate selection | Agentic-limitation scenarios |
| **Agentic retrieval** can **decompose complex questions into subqueries, refine vague requests, or generalize narrow ones**, using chat history and retrieval instructions | Complex-query scenarios |
| A Foundry blog reports **up to 40% better relevance for complex queries** with the agentic retrieval engine versus traditional RAG | Claim attribution: it's Microsoft's own reported figure |

## Which RAG Evaluator Do I Use?

| Situation | Evaluator | Ground truth? |
|---|---|---|
| Does the answer address the user's question? | **Relevance** | No |
| Is the answer supported by retrieved context? | **Groundedness** | No |
| Are the retrieved chunks useful for the query? | **Retrieval** | No |
| Need precise search metrics (NDCG, XDCG, Max Relevance, Holes) | **Document Retrieval** | **Yes** |
| Does the answer cover everything it should? | **Response Completeness** (preview) | **Yes** |

---

## Q1. Reference-free end-to-end check

A team has **no labeled data** yet and wants a quick end-to-end quality check of their RAG responses. Which pair of evaluators matches the recommended **reference-free** approach?

- A. Document Retrieval and Response Completeness
- B. **Groundedness and Relevance**
- C. BLEU and ROUGE
- D. Task Navigation Efficiency and Tool Call Accuracy

**Answer: B**

- **B is correct.** Groundedness and Relevance are the reference-free RAG triad evaluators for end-to-end response quality.
- **A is wrong.** Both need ground truth.
- **C is wrong.** Overlap metrics need reference text.
- **D is wrong.** Those are agent process evaluators.

---

## Q2. Grounded but not relevant

A user asks about the **refund window for annual plans**. The bot replies with an accurate, source-supported paragraph about **monthly plan cancellation**. Which scores fit?

- A. Groundedness high, **Relevance low**
- B. Groundedness low, Relevance high
- C. Both high
- D. Both low

**Answer: A**

- **A is correct.** The claims are supported by the source, but the answer doesn't address the query. Check **Retrieval** as well: the wrong passage may have been fetched.
- **B is wrong.** That pattern means an on-topic answer with unsupported claims.
- **C and D are wrong.** Don't match the description.

---

## Q3. Needs ground truth? (select TWO)

Which **TWO** RAG evaluators **require ground truth** (labels or expected answers)?

- A. **Document Retrieval**
- B. **Response Completeness (preview)**
- C. Relevance
- D. Groundedness
- E. Retrieval

**Answer: A and B**

- **A is correct.** It compares retrieved documents against query relevance labels.
- **B is correct.** It compares coverage against the expected information (recall).
- **C, D and E are wrong.** They are reference-free. Relevance and Retrieval use an LLM judge.

---

## Q4. Precision or recall?

An agent's answers never contain made-up content, but they **often omit key facts** that the reference answers include. Which evaluator targets the problem, and which aspect is it?

- A. Groundedness (precision)
- B. **Response Completeness (recall)**
- C. Fluency
- D. Retrieval (precision)

**Answer: B**

- **B is correct.** Groundedness is the precision aspect (nothing outside the context). Completeness is the recall aspect (no missing critical information versus ground truth).
- **A is wrong.** Groundedness is already fine here.
- **C is wrong.** Fluency measures readability.
- **D is wrong.** Retrieval assesses retrieved chunks, not omissions in the answer.

---

## Q5. Diagnose by score pattern

Relevance is **low**, Groundedness is **high**, and Retrieval is **low**. What is the **most likely** root cause?

- A. The model hallucinates
- B. The retriever returns **the wrong passages**, and the model faithfully answers from them. Fix retrieval (chunking, hybrid search, semantic ranker, query rewriting)
- C. The prompt is too long
- D. `temperature` is too high

**Answer: B**

- **B is correct.** A response grounded in irrelevant context stays irrelevant. The low Retrieval score points to the retriever.
- **A is wrong.** High groundedness rules out fabrication.
- **C and D are wrong.** Not indicated by this pattern.

> This diagnostic pattern is my own reasoning from the evaluator definitions, not a quoted Microsoft table.

---

## Q6. Which retrieval evaluator?

You have **query relevance labels** and want to tune search parameters using metrics such as **XDCG and Max Relevance**. Which evaluator?

- A. Retrieval (LLM judge)
- B. **Document Retrieval**
- C. Relevance
- D. Coherence

**Answer: B**

- **B is correct.** It measures search quality against ground-truth labels (Fidelity, NDCG, XDCG, Max Relevance, Holes).
- **A is wrong.** Retrieval is for when you don't have ground truth.
- **C is wrong.** It scores the final answer.
- **D is wrong.** It measures logical flow.

---

## Q7. Document Retrieval metrics (select TWO)

Which **TWO** are metrics produced by the Document Retrieval evaluator?

- A. **NDCG**
- B. **Holes**
- C. BLEU
- D. ROUGE
- E. METEOR

**Answer: A and B**

- **A and B are correct.** The composite includes Fidelity, NDCG, XDCG, Max Relevance and Holes.
- **C, D and E are wrong.** Overlap metrics for textual similarity against reference text.

---

## Q8. Best strategies for search relevance

Which pair is described as the **two main strategies** for producing highly relevant results in Azure AI Search (Foundry IQ)?

- A. Fine-tuning and prompt caching
- B. **Hybrid search with semantic ranker**, and **agentic retrieval** with LLM-based query planning
- C. Free-tier keyword search and larger indexes
- D. Embedding dimension increase and chunk deletion

**Answer: B**

- **B is correct.** That is the stated best-practice pair.
- **A, C and D are wrong.** Not the documented strategies.

---

## Q9. Why hybrid works

Users ask natural-language questions, and sometimes include exact product codes. Which statement best explains why **hybrid search** helps?

- A. Keyword search handles exact terms and codes (precision). Vector search handles meaning and paraphrases. Running them in parallel and **merging** offsets each method's weakness, and the **semantic ranker** then rescoring promotes the best matches
- B. Hybrid replaces all ranking with random ordering
- C. Hybrid only works for images
- D. Hybrid disables semantic ranking

**Answer: A**

- **A is correct.** Hybrid combines keyword precision and vector semantic similarity, merges the results, and the semantic ranker rescoring improves the order.
- **B, C and D are wrong.** Not how hybrid works.

---

## Q10. Ranking pipeline

In a hybrid semantic query, which ordering of stages is correct?

- A. Semantic ranker -> BM25/RRF -> scoring profile
- B. **L1 ranking (BM25 or RRF), then L2 semantic ranker rescoring the top 50, then (optionally) scoring profile again with boosted reranker score**
- C. Scoring profile only
- D. Vector search only, with no ranking

**Answer: B**

- **B is correct.** L1 retrieves and ranks, the semantic ranker rescoring improves the top results, and a scoring profile with function-based boosts can be applied again afterward.
- **A is wrong.** The semantic ranker works on L1 results, not before.
- **C and D are wrong.** Omit stages.

---

## Q11. Freshness boost disappears

A team added a **freshness scoring profile**. After enabling the semantic ranker, newer documents no longer rank higher. What explains this, and what is the fix?

- A. Semantic ranker permanently disables scoring profiles
- B. **Semantic reordering replaces the L1 boost with its own relevance logic.** Use a semantic configuration with **`rankingOrder: boostedRerankerScore`** and a scoring profile with **functions**, so boosts are reapplied after reranking
- C. Delete the semantic configuration
- D. Increase the vector dimensions

**Answer: B**

- **B is correct.** Without the post-rerank boost, the semantic step can erase the benefit. With boostedRerankerScore, results are sorted by `@search.rerankerBoostedScore`.
- **A is wrong.** Scoring profiles can be applied after semantic ranking.
- **C is wrong.** It discards semantic relevance gains.
- **D is wrong.** Unrelated.

---

## Q12. Boost has no effect

A scoring profile contains **only weighted text fields**. The team enables boostedRerankerScore but sees no boosting effect on semantically ranked results. Why?

- A. Semantic ranker doesn't support any boosting
- B. **Boosting of semantically ranked results applies to scoring profile *functions* only.** A profile with only weighted text fields gives no boost
- C. The index needs more replicas
- D. `@search.rerankerBoostedScore` can't exist

**Answer: B**

- **B is correct.** This is a stated limitation. Add functions (for example freshness, magnitude, tag).
- **A is wrong.** Function-based boosting is supported.
- **C is wrong.** Capacity isn't the cause.
- **D is wrong.** The field exists when functions are used.

---

## Q13. Score ranges (select TWO)

Which **TWO** statements about search scores are correct?

- A. `@search.rerankerScore` from the semantic ranker has a **0-4** range
- B. `@search.rerankerBoostedScore` is **not guaranteed to stay within 0-4** and can be much higher
- C. The boosted score is always between 0 and 1
- D. Semantic ranker output never includes a score
- E. `@search.score` is produced by the semantic ranker

**Answer: A and B**

- **C is wrong.** Boosted score has no guaranteed range and can exceed 4.
- **D is wrong.** The semantic ranker produces `@search.rerankerScore`.
- **E is wrong.** `@search.score` is from level 1 ranking.

---

## Q14. Agentic retrieval and scoring profiles

A developer passes `scoringProfile` in an **agentic retrieval** request to boost recent documents. The profile has no effect on the final results. Which statement is **correct**?

- A. Agentic retrieval always applies the profile
- B. **Agentic retrieval doesn't accept `scoringProfile` or `scoringParameters`.** The index's default scoring profile only influences first-stage candidate selection and doesn't directly control semantic reranking
- C. The profile must be written in Python
- D. Agentic retrieval requires the Free tier

**Answer: B**

- **B is correct.** It's a documented limitation.
- **A is wrong.** That contradicts the limitation.
- **C and D are wrong.** Not relevant.

---

## Q15. Complex multi-part questions

Users ask long, compound questions such as *"Compare Plan A and Plan B refunds for EU customers and tell me which supports invoices"*. Single-shot retrieval returns partial results. Which approach fits **best**?

- A. Reduce `top_k` to 1
- B. **Agentic retrieval**: an LLM decomposes the question into targeted **subqueries**, uses chat history and retrieval instructions, and synthesizes the answer
- C. Use a keyword-only index
- D. Remove the knowledge base

**Answer: B**

- **B is correct.** Agentic retrieval is designed for complex questions, vague requests and narrow ones that need generalizing. A Microsoft blog reports up to 40% better relevance for complex queries than traditional RAG (a vendor-reported figure).
- **A is wrong.** Retrieves even less.
- **C is wrong.** Weaker for natural language.
- **D is wrong.** Removes grounding.

---

## Q16. Semantic ranker prerequisites

A team on the **Free** search tier can't enable the semantic ranker. What's required?

- A. **Basic tier or higher**. Semantic ranking is also **billed separately**
- B. A GPU cluster
- C. A dedicated Cosmos DB
- D. Nothing. Free tier supports everything

**Answer: A**

- **A is correct.** Tier and billing are separate considerations.
- **B, C and D are wrong.** Not requirements.

---

## Q17. Match the need to the control

| # | Need |
|---|---|
| 1 | Measure whether the final answer addresses the question (no labels) |
| 2 | Re-score top keyword/vector results by meaning |
| 3 | Boost newer documents after semantic reranking |
| 4 | Break a compound question into subqueries |
| 5 | Measure NDCG and XDCG against labeled relevant documents |

Options: **(a)** Document Retrieval evaluator, **(b)** Semantic ranker, **(c)** Relevance evaluator, **(d)** Agentic retrieval, **(e)** Scoring profile with `boostedRerankerScore`

**Answer:** 1-c, 2-b, 3-e, 4-d, 5-a

---

## Q18. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | The Relevance evaluator requires ground truth | **No** |
| 2 | Groundedness and Relevance measure the same thing | **No** |
| 3 | Hybrid search runs keyword and vector queries in parallel and merges the results | **Yes** |
| 4 | The semantic ranker rescoring happens before L1 ranking | **No** |
| 5 | Agentic retrieval accepts a scoring profile parameter | **No** |
| 6 | The Retrieval evaluator can be used without ground truth | **Yes** |

**Why:** 1. It's reference-free and uses an LLM judge. 2. Support by source versus addressing the question. 3. Documented hybrid behavior. 4. L2 rescoring follows L1. 5. Documented limitation. 6. Retrieval uses an LLM judge. Document Retrieval is the one needing labels.

---

## Q19. Ordering: improving relevance end to end

Order the steps.

1. Run **Groundedness, Relevance and Retrieval** evaluations to locate the weak stage
2. If retrieval is weak, enable **hybrid search with semantic ranker** (and consider agentic retrieval for complex queries)
3. Add **scoring profile functions** with `boostedRerankerScore` if business signals (freshness, tags) matter
4. If labels exist, use **Document Retrieval** (XDCG, Max Relevance) to tune parameters
5. Re-evaluate end to end and monitor

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Does the answer address the question? | Relevance evaluator (no labels) |
| Are retrieved chunks useful? | Retrieval evaluator (no labels) |
| NDCG, XDCG, Max Relevance, Holes, Fidelity | Document Retrieval (needs labels) |
| Missing key facts vs reference | Response Completeness (recall, preview) |
| Invented content | Groundedness (precision) |
| Grounded but off-topic | Check Retrieval, then Relevance |
| Two main relevance strategies | Hybrid + semantic ranker, and agentic retrieval |
| Keyword + vector in parallel, merged | Hybrid search |
| Rescoring top 50 | Semantic ranker (L2) |
| Reranker score range | 0-4 (boosted score can be higher) |
| Boost after semantic ranking | `rankingOrder: boostedRerankerScore` + scoring profile functions |
| Boost ignored | Profile has only weighted text fields |
| Scoring profile in agentic retrieval | Not accepted |
| Compound or vague queries | Agentic retrieval (subqueries) |
| Semantic ranker on Free tier | Not available (Basic or higher, billed separately) |

## Memory Aid

```text
RAG TRIAD (evaluation)
  RETRIEVAL   = did we FIND the right chunks?   (LLM judge, no labels)
  GROUNDEDNESS= did we STAY faithful to them?   (precision)
  RELEVANCE   = did we ANSWER the question?     (no labels)
  + Document Retrieval = search metrics WITH labels (NDCG, XDCG, Max Relevance, Holes, Fidelity)
  + Response Completeness = recall vs ground truth (preview)

SEARCH RELEVANCE (Azure AI Search / Foundry IQ)
  L1: BM25 / RRF (keyword + vector, hybrid)  ->  L2: semantic ranker (top 50)  ->  scoring profile (functions, boostedRerankerScore)
  Complex questions -> agentic retrieval (LLM query planning)
```

## Sources Used (retrieved this session)

- Microsoft Learn: Retrieval-Augmented Generation (RAG) evaluators (Relevance, Retrieval, Document Retrieval, Groundedness, Response Completeness; ground-truth needs; output formats)
- Microsoft Learn: Built-in evaluators reference (RAG evaluator family)
- Microsoft Foundry Blog (devblogs.microsoft.com): How to debug and optimize RAG agents in Microsoft Foundry (RAG triad, reference-free evaluators, XDCG and Max Relevance, agentic retrieval relevance claim)
- Microsoft Community Hub: The Future of AI: Evaluating and optimizing custom RAG agents (triad definitions)
- Microsoft Learn: Relevance and Ranking Overview, Foundry IQ (Azure AI Search) (two strategies, hybrid description, agentic retrieval)
- Microsoft Learn: Use scoring profiles with semantic ranker (`boostedRerankerScore`, `@search.rerankerBoostedScore`, limitations, agentic retrieval restriction)
- Azure Docs mirror (docs.azure.cn): Use Scoring Profiles with Semantic Ranking (L1 ranking, semantic ranker rescoring top 50, boost re-application)
- Microsoft Learn mirror: Classic RAG tutorial: Tune relevance (L2 semantic ranking plus scoring profile; agentic retrieval now recommended)
- Secondary: OneUptime blog on semantic ranking (Basic tier or higher, separate billing, captions and answers); GitHub mirror repos of the Learn RAG evaluators page; an unofficial course page showing SDK usage.
- My own reasoning: the score-pattern diagnoses in Q2 and Q5, and the grouping of the ordering question (Q19), apply documented definitions to scenarios. They are not quoted from Microsoft.
