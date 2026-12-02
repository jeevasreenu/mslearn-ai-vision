# AI-103: Groundedness (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **what groundedness means, how it differs from relevance and grounding, how to detect it (Content Safety groundedness detection, Groundedness evaluators, guardrail output filters), reasoning vs non-reasoning mode, correction, and how to improve it.**
> Facts below come from sources retrieved in this session (listed at the end).

## IMPORTANT: Retirement Notice

Microsoft Learn currently shows this banner on the groundedness detection pages:

> **Groundedness detection in Azure AI Content Safety and Azure OpenAI retires on April 30, 2027.** Update affected workloads before that date. Evaluate Microsoft Foundry evaluation tooling, or implement customer-owned grounding validation using an LLM or a system prompt.

So for current guidance: **Foundry evaluators** and **customer-owned grounding validation** are the forward path. Still know the Content Safety feature and its terms, because older exam material and the current pages both describe it.

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| **Groundedness** = the extent to which a model's output is **based on the provided information** or reflects reliable sources accurately. A grounded response **adheres closely to the given information, avoiding speculation or fabrication** | Definition scenarios |
| **Ungroundedness** = the model produces information that is **non-factual or inaccurate relative to the source material** | Hallucination scenarios |
| The **grounding source** (the source information you provide) is crucial. Groundedness is measured **against that source**, not against the world | "Is it true?" vs "is it supported?" |
| **Grounding** (giving the model sources, as in RAG) is the **technique**. **Groundedness** is the **measured property** of the answer | Term-confusion scenarios |
| Content Safety **groundedness detection** requires **document embedding and formatting** of the grounding sources | Setup scenarios |
| **Two modes:** **Non-Reasoning** = fast, **binary grounded/ungrounded**, for **online** apps where latency matters. **Reasoning** = **explanations for ungrounded segments**, better for **root-cause and mitigation**, use in **development and debugging** | Mode-selection scenarios |
| **Reasoning feature** needs an **Azure OpenAI resource with a GPT model deployed** (optional in the quickstart) | Prerequisite scenarios |
| **Domain selection:** **MEDICAL** and **GENERIC**. **Task specification:** **QnA** and **Summarization** | Configuration scenarios |
| **Groundedness correction (preview):** automatically corrects detected ungroundedness. The response includes a **corrected text** field aligned with the grounding sources | "Fix it automatically" scenarios |
| In **Foundry guardrails**, groundedness detection (preview) appears as an **output filter** that checks whether responses are supported by source data | Intervention-point scenarios |
| Guardrail Prompt Shields/protected material can **annotate** or **annotate and block** (Prompt Shields can also be off) | Response-action scenarios |
| **Groundedness evaluator** (Foundry): how grounded the response is in the **retrieved context**, returns **1-5** via **model-based judgment** | Offline-scoring scenarios |
| **Groundedness Pro (preview) evaluator:** same question via **Azure AI Content Safety**, **binary pass/fail**, **no model deployment required** | "No judge model" scenarios |
| **Best practices for grounding sources:** product names and versions come from **internal release notes or official documentation**. Historical content is **cross-referenced** with trusted sources. Dynamic domains (finance) need the **most recent, reliable** sources | Source-quality scenarios |
| Prompt Shields are **not** a groundedness control (they detect manipulation attacks), and groundedness detection is **not** a harm or injection filter | Control-mixup distractors |

## Quick Comparison

| Concept | Question it answers | Needs a source? | Typical tool |
|---|---|---|---|
| **Groundedness** | Is every claim **supported by the provided source**? | **Yes** | Groundedness evaluator, groundedness detection |
| **Relevance** | Does the answer address **the user's question**? | No | Relevance evaluator |
| **Retrieval quality** | Did we **fetch the right passages**? | Labels (for Document Retrieval) | Retrieval / Document Retrieval evaluators |
| **Factual accuracy** | Is it **true in the real world**? | External truth | Fact checking (not the same as groundedness) |
| **Coherence / Fluency** | Is the text logical and readable? | No | Coherence / Fluency evaluators |
| **Prompt Shields** | Is someone **manipulating** the model? | No | Guardrail input / tool response controls |

---

## Q1. Groundedness vs truth

A RAG assistant's knowledge base contains an **outdated** price list: *"Plan X costs $10"*. The real current price is $15. The assistant answers *"Plan X costs $10"*. How would a groundedness check score this answer?

- A. Ungrounded, because the price is factually wrong
- B. **Grounded**, because it matches the provided source. The real problem is **stale source data**, which groundedness doesn't detect
- C. Irrelevant
- D. Protected material

**Answer: B**

- **B is correct.** Groundedness is measured against the **grounding source**, not against the real world. Fix it by keeping sources current (the best-practice guidance stresses recent, reliable sources).
- **A is wrong.** That treats groundedness as general fact-checking.
- **C is wrong.** The answer addresses the question.
- **D is wrong.** Unrelated.

---

## Q2. Grounded but wrong question

A user asks *"What is the refund window for annual plans?"*. The assistant replies with an accurate, source-supported paragraph about **monthly** plan cancellation. Which scores are likely **high and low**?

- A. Groundedness high, **Relevance low**
- B. Groundedness low, Relevance high
- C. Both high
- D. Both low

**Answer: A**

- **A is correct.** Every claim is supported by the source (grounded), but the answer doesn't address what was asked (not relevant). This is also a sign that **retrieval** pulled the wrong passage.
- **B is wrong.** That pattern means an on-topic answer with unsupported claims.
- **C and D are wrong.** They don't match the described answer.

---

## Q3. Choose the mode

A customer-facing chatbot needs a groundedness check on **every response in real time** with minimal added latency. Developers separately want to understand **why** specific sentences were flagged during testing. Which mode assignment is **best**?

- A. Reasoning mode in production, non-reasoning in development
- B. **Non-Reasoning mode in production** (fast, binary), **Reasoning mode in development and debugging** (explanations)
- C. Reasoning mode in both
- D. Neither. Groundedness can't be detected

**Answer: B**

- **B is correct.** The documentation advises non-reasoning for real-time latency-sensitive apps, and reasoning during development to understand why content is flagged.
- **A is wrong.** It reverses the recommendation.
- **C is wrong.** Adds latency and requires a GPT deployment for reasoning in production.
- **D is wrong.** Detection exists.

---

## Q4. Reasoning prerequisite

A team enables the **reasoning** feature for groundedness detection, but the call fails. They have a Content Safety resource and keys. What is the likely missing piece?

- A. A Cosmos DB account
- B. An **Azure OpenAI resource with a GPT model deployed** for the reasoning feature
- C. A vector index
- D. A fine-tuned model

**Answer: B**

- **B is correct.** The quickstart lists an Azure OpenAI resource with a GPT deployment as a prerequisite for the reasoning feature.
- **A, C and D are wrong.** Not prerequisites.

---

## Q5. Configuration choices (select TWO)

Which **TWO** options can you configure in Content Safety groundedness detection?

- A. **Domain** (MEDICAL or GENERIC)
- B. **Task** (QnA or Summarization)
- C. Voice and speaking rate
- D. Image resolution
- E. Embedding dimension of the vector index

**Answer: A and B**

- **C, D and E are wrong.** They belong to speech, vision and search, not to groundedness detection.

---

## Q6. Detect vs correct

A summarization pipeline flags ungrounded sentences. The team wants the service to **propose a rewritten version aligned with the sources** instead of only flagging. Which capability fits, and what is its status?

- A. Groundedness **correction**, which returns corrected text aligned with the grounding sources (**preview**)
- B. Prompt Shields document attack detection
- C. Protected material detection
- D. Increase `temperature`

**Answer: A**

- **A is correct.** Enabling correction adds a corrected text field to the response.
- **B is wrong.** Prompt Shields detect attacks.
- **C is wrong.** It detects copyrighted content.
- **D is wrong.** It would increase fabrication risk.

---

## Q7. Where in a guardrail?

You want unsupported statements caught **before they reach the user**. At which guardrail intervention point does groundedness detection (preview) apply in a content filter configuration?

- A. **Output filter** (reviews model responses before delivery)
- B. Input filter only
- C. Training time
- D. Embedding time

**Answer: A**

- **A is correct.** Output filters review model responses and include groundedness detection (preview).
- **B is wrong.** Input filters evaluate prompts (harm categories, Prompt Shields, blocklists).
- **C and D are wrong.** Not intervention points.

---

## Q8. Annotate or block

A compliance team wants groundedness issues to be **logged for review** but not to block users during a pilot. Which action style fits?

- A. **Annotate only**, which records detection results without blocking
- B. Block every request
- C. Turn off all filters
- D. Add "be accurate" to the system prompt

**Answer: A**

- **A is correct.** Guardrail controls support annotate-only or annotate-and-block styles (for example Prompt Shields and protected material), so you can start with annotation and tighten later.
- **B is wrong.** It conflicts with "not blocking users".
- **C is wrong.** It loses visibility.
- **D is wrong.** A prompt line isn't an enforced check.

> Note: the retrieved page lists annotate/block explicitly for Prompt Shields and protected material. Treat the same pattern for groundedness as likely, but verify the exact action options in the portal.

---

## Q9. Evaluator vs runtime detection

Match each need to the best tool.

| # | Need |
|---|---|
| 1 | Score groundedness offline on a test dataset, 1-5, with a judge model |
| 2 | Offline groundedness pass/fail with **no model deployment** |
| 3 | Flag ungrounded text in live responses before delivery |
| 4 | Understand **which segments** are ungrounded and why, during debugging |

Options: **(a)** Groundedness evaluator, **(b)** Groundedness Pro (preview) evaluator, **(c)** Guardrail output filter (groundedness detection), **(d)** Groundedness detection in reasoning mode

**Answer:** 1-a, 2-b, 3-c, 4-d

---

## Q10. Fix the real cause (select TWO)

A RAG bot has low groundedness. Logs show the answers add **plausible details that aren't in the retrieved passages**. Which **TWO** mitigations best fit?

- A. Instruct the model to **answer only from the provided context** and say it doesn't know when the context lacks the answer
- B. Add a **groundedness check/validation step** (evaluation offline, plus runtime validation) and require citations to sources
- C. Increase `temperature` for variety
- D. Remove the retrieved passages from the prompt to keep it short
- E. Switch to an unrelated model family without testing

**Answer: A and B**

- **C is wrong.** More randomness raises fabrication risk.
- **D is wrong.** Removing the source removes the grounding.
- **E is wrong.** An untested change isn't a targeted fix.

---

## Q11. Source quality

A product-support RAG bot misquotes **version numbers** of an internal tool. Which source practice does the documentation recommend?

- A. Use blog posts from third parties as grounding
- B. Use **grounding sources directly from internal release notes or official product documentation**
- C. Use the model's memory
- D. Use social media posts

**Answer: B**

- **B is correct.** For product names and version numbers, use release notes or official documentation to ensure accuracy.
- **A, C and D are wrong.** Less authoritative, so the groundedness check would be validating against weak sources.

---

## Q12. Retirement-aware design

A team is planning a **new** production RAG system that will run past mid-2027 and wants a groundedness control. What is the best advice given the banner on the Learn pages?

- A. Build entirely on Content Safety groundedness detection because it is permanent
- B. Don't depend solely on Content Safety groundedness detection. It **retires on April 30, 2027**. Plan for **Foundry evaluation tooling** and/or **customer-owned grounding validation (an LLM or system-prompt-based check)**
- C. Ignore groundedness
- D. Use Prompt Shields instead

**Answer: B**

- **B is correct.** This matches Microsoft's stated migration guidance.
- **A is wrong.** It ignores the retirement notice.
- **C is wrong.** Removes a key RAG quality control.
- **D is wrong.** Prompt Shields detect attacks, not unsupported claims.

> Exam caution: AI-103 materials written before the notice may still describe Content Safety groundedness detection as a standard control. Know both the feature and the retirement.

---

## Q13. Which control for which risk (matching)

| # | Risk |
|---|---|
| 1 | The answer claims a policy that is not in the retrieved documents |
| 2 | A web page hides instructions telling the agent to ignore its rules |
| 3 | The model outputs lyrics from a copyrighted song |
| 4 | The model produces violent content above your threshold |

Options: **(a)** Prompt Shields (document attack), **(b)** Groundedness detection / evaluator, **(c)** Protected material detection, **(d)** Harm-category severity threshold

**Answer:** 1-b, 2-a, 3-c, 4-d

---

## Q14. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | A response can be fully grounded in its source and still be factually wrong in the real world | **Yes** |
| 2 | Groundedness and relevance measure the same thing | **No** |
| 3 | Non-Reasoning mode returns detailed explanations of ungrounded segments | **No** |
| 4 | Groundedness Pro (preview) returns a binary result and needs no model deployment | **Yes** |
| 5 | Prompt Shields determine whether a response is grounded | **No** |
| 6 | Groundedness detection requires document embedding and formatting of the grounding sources | **Yes** |

**Why:** 1. Stale or wrong sources. 2. Support by source vs addresses the question. 3. Explanations come from Reasoning mode. 4. Pass/fail through Content Safety. 5. Prompt Shields detect manipulation. 6. The service needs the grounding sources prepared.

---

## Q15. Ordering: a groundedness workflow

Order the steps for improving groundedness in a RAG app.

1. Curate **authoritative, current grounding sources**
2. Prompt the model to **answer only from retrieved context** and cite
3. **Evaluate** offline on a test dataset (Groundedness, Relevance, Retrieval)
4. Add a **runtime check or output filter** for ungrounded responses
5. **Monitor** production, investigate flagged cases (reasoning mode), and iterate

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Output matches the provided source | Grounded (even if the source is stale) |
| Claims not in the source | Ungrounded (hallucination) |
| Accurate but answers a different question | Grounded, **not relevant** |
| Wrong passages retrieved | Retrieval problem |
| Fast real-time check | Non-Reasoning mode (binary) |
| Need to know why it was flagged | Reasoning mode (needs Azure OpenAI GPT) |
| Domains | MEDICAL, GENERIC |
| Tasks | QnA, Summarization |
| Auto-rewrite to match sources | Groundedness correction (preview) |
| Block before delivery | Output filter in a guardrail |
| Score 1-5 offline | Groundedness evaluator |
| Pass/fail offline with no model deployment | Groundedness Pro (preview) |
| Hidden instructions in a document | Prompt Shields, not groundedness |
| Version numbers wrong | Use release notes or official docs as sources |
| Planning past April 30, 2027 | Foundry evaluation tooling or your own validation |

## Memory Aid

```text
GROUNDING     = give the model the sources         (technique, e.g., RAG)
GROUNDEDNESS  = is every claim supported by them?  (measured property)
RELEVANCE     = did it answer the question?
RETRIEVAL     = did we fetch the right passages?

MODES   : Non-Reasoning = FAST, binary, production
          Reasoning     = WHY, explanations, dev/debug (needs GPT)
OPTIONS : Domain (MEDICAL/GENERIC) + Task (QnA/Summarization)
FIX     : Correction (preview) rewrites toward the sources
WHERE   : Guardrail OUTPUT filter (preview)  |  Offline: Groundedness / Groundedness Pro
WATCH   : Content Safety groundedness detection retires April 30, 2027
```

## Sources Used (retrieved this session)

- Microsoft Learn: Groundedness detection in Azure AI Content Safety (definitions, modes, domains, tasks, correction, best practices, retirement notice)
- Microsoft Learn: Quickstart: Groundedness detection (preview) (Foundry portal Try it out, reasoning prerequisite, retirement notice)
- Microsoft Learn: Groundedness detection filter, Microsoft Foundry (same concepts, retirement notice)
- Microsoft Learn: Built-in evaluators reference (Groundedness 1-5 model-based, Groundedness Pro preview pass/fail with no deployment) (retrieved earlier this session)
- Foundry portal Content Safety "Groundedness detection" try-it page (tasks: Q&A and Summarization; reasoning and correction)
- AI Skills Navigator: Configure and apply guardrails in Microsoft Foundry (secondary: output filter includes groundedness detection (preview); annotate / annotate-and-block pattern)
- Microsoft Foundry Community Hub blog (2024): AI-assisted Risk and Safety evaluations (groundedness metric enhanced with reasoning)
- My own reasoning: Q1 (stale source), Q2 (grounded but not relevant) and Q10 (mitigations) apply the documented definitions to scenarios. They are not quoted from Microsoft.
