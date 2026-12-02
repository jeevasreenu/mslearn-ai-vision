# AI-103: Hallucination / Fabrication (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **what hallucination (ungroundedness) is, why it happens even with RAG, how to detect and measure it, and which mitigation layer fixes which cause.**
> Facts below come from sources retrieved in this session (listed at the end). Items marked *(my reasoning)* or *(general knowledge)* are not quoted from Microsoft.
> Related sets: *Groundedness* and *Relevance* (evaluators and ranking), *Evaluation + Responsible AI* (guardrails).

## IMPORTANT: Retirement Notice (still applies)

Microsoft Learn shows this banner on the Content Safety groundedness detection pages:

> **Groundedness detection in Azure AI Content Safety and Azure OpenAI retires on April 30, 2027.** Update affected workloads before that date. Evaluate Microsoft Foundry evaluation tooling, or implement customer-owned grounding validation using an LLM or a system prompt.

So the forward path for detection is **Foundry evaluators** and **customer-owned grounding validation**. Still know the Content Safety feature, because it is widely described in exam material.

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| **Ungroundedness = hallucination**: model outputs that are **plausible yet unsupported**. Microsoft describes it as an **inherent feature of generative AI models** that can be **significantly reduced** through **continuous monitoring and mitigation** | "Can we eliminate it?" scenarios |
| Ungroundedness is cited as a **top risk** for broad deployment of Copilots and generative apps, especially in **high-stakes domains such as law, medicine and finance** | Risk-prioritization scenarios |
| **Grounded response** = adheres closely to the given information, **avoiding speculation or fabrication**. Groundedness is measured **against the grounding source** | Definition scenarios |
| **RAG** brings private or newer data into the prompt. It **reduces** hallucination but does **not eliminate** it | "RAG fixes everything" distractors |
| RAG still fails when **retrieval fetches insufficient or irrelevant context**, and the model **weaves it into the answer** (third-party explanation, TruLens). Also when the context lacks the needed information, the LLM **may still attempt an answer** (third-party, Cleanlab) | Root-cause scenarios |
| Content Safety groundedness detection uses a model **fine-tuned for Natural Language Inference (NLI)**: each claim is judged **entailed, refuted, or neutral** relative to the source. It was built because an **ad hoc "ask another LLM if this is grounded" chain had insufficient recall** | NLI and detector-design scenarios |
| Detection modes: **Non-Reasoning** = fast, **binary** grounded/ungrounded, for **online** apps. **Reasoning** = **explains ungrounded segments**, for **development and debugging**. Reasoning needs an **Azure OpenAI GPT deployment** | Mode scenarios |
| **Correction (preview)** revises ungrounded content so it aligns with the grounding sources | "Auto-fix" scenarios |
| Mitigation options after a detection (Microsoft blog): **test pre-deployment** against groundedness metrics, **highlight ungrounded statements** for internal users (fact checks, **metaprompt improvements**, **knowledge base editing**), **trigger a rewrite** before returning to the user, **evaluate synthetic training data** before fine-tuning | Mitigation-matching scenarios |
| **System message**: influences the model but **does not guarantee compliance**. Layer it with filtering and evaluation. Make **fallback behavior explicit** (what to do when information is missing or the request is out of scope) | "Just prompt it" distractors |
| Safety system message templates use placeholders such as "**your retrieved sources**" / "**your approved knowledge base**", and tell the model **what to do when it can't comply** | Prompt-design scenarios |
| RAG best practices (Microsoft partner solutions repo): **clean and curate data**, **audit and update grounding data**, try **keyword / vector / hybrid / semantic** search, use **metadata filtering** (recency, source reliability), **chunk** data, use **sub-query transformation**, **reranking**; prompt: be **clear and specific**, allow **"I don't know"**, **break complex tasks into subtasks** | Retrieval-side vs generation-side fixes |
| Evaluators: **Groundedness** (1-5 model-based, shown as pass/fail by threshold) = **precision** (nothing outside context). **Groundedness Pro (preview)** = Content Safety, **binary**, **no model deployment**. **Response Completeness (preview)** = **recall** vs ground truth. **Relevance** = answer addresses the query | Evaluator-selection scenarios |
| **Ungrounded attributes** (risk and safety evaluator) = **ungrounded inferences about personal attributes** such as demographics or emotional state | Personal-attribute fabrication scenarios |
| Responsible AI lifecycle for Azure OpenAI: **Identify -> Measure -> Mitigate -> Operate**. After mitigating, **repeat measurement** to confirm it worked | Lifecycle-ordering scenarios |
| **RAG triad** (TruLens, third party): **context relevance, groundedness, answer relevance**. Satisfactory scores on all three give confidence the app is hallucination-free **up to the limit of its knowledge base** | Triad scenarios |

## Types of Hallucination (general framing, not Microsoft-specific)

*(general knowledge)* Exams may describe these by example rather than by name.

| Type | What happens | Example |
|---|---|---|
| **Contradicts the source** (intrinsic) | The answer conflicts with the provided source | Source says 30 days. Answer says 14 days |
| **Adds unsupported content** (extrinsic) | The answer introduces claims not in the source | Source never mentions an "express refund". The answer offers one |
| **Fabricated reference** | Invented citations, URLs, function names, policy numbers | Cites "Policy 7.4" that doesn't exist |
| **Stale-but-grounded** | Matches the source, but the source is outdated | Old price list. The check passes, but the answer is wrong |

---

## Q1. Definition

Which description best matches how Microsoft defines hallucination in generative AI applications?

- A. Any answer the user dislikes
- B. Model output that is **plausible yet unsupported** (ungrounded) relative to the source or reliable facts
- C. A network timeout while calling the model
- D. A prompt that exceeds the context window

**Answer: B**

- **B is correct.** Ungroundedness, otherwise known as hallucination, refers to model outputs that are plausible yet unsupported.
- **A is wrong.** It's subjective, not a definition.
- **C and D are wrong.** Those are operational errors.

---

## Q2. RAG doesn't eliminate it

A team adds RAG and tells leadership that hallucinations are "solved". Two weeks later the bot confidently states a policy that **appears in no document**. Which is the **most accurate** correction?

- A. RAG removes hallucination, so it must be a data-entry error
- B. RAG **reduces** hallucination but doesn't eliminate it. If retrieval returns insufficient or irrelevant context, the model may still produce unsupported content, so add **grounding instructions with a fallback, a groundedness check, and retrieval quality evaluation**
- C. Switch off the knowledge base
- D. Increase `max_output_tokens`

**Answer: B**

- **B is correct.** Ungroundedness is an inherent feature of generative models. Layered mitigation and monitoring reduce it.
- **A is wrong.** Overstates RAG.
- **C is wrong.** Removing grounding worsens fabrication.
- **D is wrong.** Output length is unrelated to unsupported claims.

---

## Q3. Missing information

A user asks about a product that **isn't in the knowledge base at all**. The retrieved chunks are loosely related, and the model writes a confident, detailed answer. What is the **best** mitigation?

- A. Tell the model to **answer only from the provided sources** and to say it doesn't know (or hand off to a human) when the sources don't contain the answer
- B. Raise the temperature so it explores more
- C. Remove the system message
- D. Increase the number of retrieved chunks to 100 without testing

**Answer: A**

- **A is correct.** Explicit fallback behavior ("I don't know" when unsure) is part of both the system message guidance and the hallucination best practices. Pair it with a groundedness check.
- **B is wrong.** More randomness increases fabrication risk *(my reasoning)*.
- **C is wrong.** Removes the guardrail.
- **D is wrong.** More chunks may add more irrelevant context for the model to weave in.

---

## Q4. Prompt alone isn't enough

A developer says: *"I added 'never make things up' to the system message, so we don't need any other control."* What is the **best response**?

- A. Agreed. System messages guarantee compliance
- B. A system message **influences but doesn't guarantee** behavior. Layer it with grounding, content/groundedness checks, and **evaluation** with a test set that includes adversarial and missing-information cases
- C. Replace the system message with a longer one
- D. Move the instruction to the user message

**Answer: B**

- **B is correct.** Microsoft's guidance says system messages should be tested and layered with other mitigations (filtering, evaluation).
- **A is wrong.** No guarantee.
- **C and D are wrong.** More text or a different role doesn't create enforcement.

---

## Q5. Two layers (select TWO)

Which **TWO** actions best reduce unsupported claims in a document Q&A bot?

- A. Ground answers in curated, current sources and instruct the model to say it doesn't know when sources are silent
- B. Add a **groundedness check** (offline evaluation, plus runtime validation) and require citations tied to retrieved passages
- C. Increase `temperature` for variety
- D. Delete the retrieved passages from the prompt
- E. Ask the model to "be more confident"

**Answer: A and B**

- **C is wrong.** Raises randomness *(my reasoning)*.
- **D is wrong.** Removes the grounding.
- **E is wrong.** Confidence isn't correctness. It can make fabrications more persuasive.

---

## Q6. NLI labels

Groundedness detection uses a model trained on **Natural Language Inference**. Match each label to its meaning.

| # | Label | Meaning |
|---|---|---|
| 1 | Entailed | ? |
| 2 | Refuted | ? |
| 3 | Neutral | ? |

Options: **(a)** The source **contradicts** the claim, **(b)** The source **supports** the claim, **(c)** The source **neither supports nor contradicts** the claim

**Answer:** 1-b, 2-a, 3-c

- Microsoft's blog says claims are evaluated as **entailed, refuted by, or neutral** relative to a source document. A claim the source doesn't support is the "unsupported" case that grounding checks exist to catch.

---

## Q7. Why a purpose-built detector?

Before groundedness detection, some apps chained a second LLM call asking *"Is this completion grounded in the document?"* What did Microsoft say about that approach?

- A. It had perfect recall
- B. This **ad hoc approach resulted in insufficient recall** of ungrounded claims, which is why a detector fine-tuned for NLI was built
- C. It was cheaper and always preferable
- D. It couldn't be implemented

**Answer: B**

- **B is correct.** That is the stated rationale.
- **A is wrong.** Contradicts the statement.
- **C and D are wrong.** Not stated.

> **Exam caution:** the retirement notice recommends *customer-owned grounding validation using an LLM or a system prompt* as one forward path. The 2024 blog describes the original rationale for the dedicated detector. Know both statements and their dates.

---

## Q8. Mitigation matching

A groundedness check flags ungrounded statements. Match each follow-up action to its purpose.

| # | Action |
|---|---|
| 1 | Show ungrounded sentences highlighted to internal reviewers |
| 2 | Re-generate the answer using a corrected version before returning it |
| 3 | Fix the underlying document set after repeated failures on one topic |
| 4 | Check groundedness of synthetic data before using it to fine-tune |

Options: **(a)** Knowledge base editing, **(b)** Trigger a rewrite / correction, **(c)** Highlight for fact check, **(d)** Evaluate training data quality

**Answer:** 1-c, 2-b, 3-a, 4-d

---

## Q9. Correction capability

A team wants ungrounded sentences **rewritten to match the sources** automatically before the response reaches the user. Which feature fits, and what is its status?

- A. Prompt Shields document attack detection
- B. **Groundedness correction (preview)** in Content Safety groundedness detection
- C. Protected material detection
- D. Higher `top_p`

**Answer: B**

- **B is correct.** Correction revises ungrounded content to align with grounding sources. It's part of the feature that is scheduled to retire on April 30, 2027.
- **A is wrong.** Detects manipulation attacks.
- **C is wrong.** Detects copyrighted content.
- **D is wrong.** Increases randomness.

---

## Q10. Grounded but wrong (stale source)

The knowledge base contains last year's price list. The bot answers with last year's price. Groundedness scores are high. What does this show?

- A. The groundedness evaluator is broken
- B. Groundedness is measured **against the provided source**, not against current reality. The failure is **stale grounding data**. Fix with source governance: audit and update grounding data, add recency metadata filtering
- C. The model hallucinated
- D. Increase `temperature`

**Answer: B**

- **B is correct.** The best practices say to regularly audit and update grounding data, and to use metadata such as recency or source reliability.
- **A is wrong.** The evaluator is doing exactly what it was designed to do.
- **C is wrong.** The model followed the source.
- **D is wrong.** Unrelated.

---

## Q11. Retrieval-side fixes (select TWO)

An investigation shows hallucinations come from **poor retrieval**: vague queries fetch off-topic chunks, and long documents are indexed as single blobs. Which **TWO** changes fit the documented RAG best practices?

- A. **Chunk** documents sensibly and use **hybrid or semantic search** with **reranking**
- B. Use **query transformation** (for example sub-queries for complex questions) and **metadata filtering** (recency, source reliability)
- C. Lower the model's `max_output_tokens`
- D. Add "be accurate" twice to the system message
- E. Store embeddings as plain text

**Answer: A and B**

- **C is wrong.** Output length doesn't improve retrieval.
- **D is wrong.** Repetition in a prompt doesn't fix bad context.
- **E is wrong.** Not a fix.

---

## Q12. "All green except the answer" (RAG triad)

A team measures only **Groundedness** and sees high scores, yet users still get wrong answers about **returns**. Logs show the retriever often fetches **shipping** policy chunks. What should they do?

- A. Nothing. High groundedness means no hallucination
- B. Evaluate the **full triad** (context relevance / **Retrieval**, **Groundedness**, **Relevance**) and fix retrieval. A grounded answer built on irrelevant context is still wrong
- C. Switch to BLEU
- D. Disable retrieval

**Answer: B**

- **B is correct.** The triad checks each edge: retrieval to query, response to context, response to query. Irrelevant context can be woven into a faithful-looking answer.
- **A is wrong.** Groundedness alone misses retrieval failures.
- **C is wrong.** BLEU needs reference text and doesn't measure grounding.
- **D is wrong.** Removes the grounding source.

---

## Q13. Fabricated personal attributes

A call-center assistant tells agents *"This caller is elderly and frustrated"* although nothing in the conversation indicates either. Which evaluator targets this kind of fabrication?

- A. Code vulnerability
- B. **Ungrounded attributes**
- C. Protected material
- D. Task Navigation Efficiency

**Answer: B**

- **B is correct.** It measures ungrounded inferences about personal attributes such as demographics or emotional state.
- **A, C and D are wrong.** Different risks (insecure code, copyrighted text, agent tool-call paths).

---

## Q14. Fabricated citations

A research assistant outputs references such as *"Policy 7.4, section C"* that don't exist in the corpus. Which is the **best** structural control?

- A. Tell the model to include more references
- B. Require citations that **map to retrieved passages** (IDs or URLs from the retrieval step), **validate** that each cited ID exists in the retrieved set, and flag or block answers that cite anything else
- C. Increase `temperature`
- D. Remove citations

**Answer: B**

- **B is correct.** Make citations verifiable programmatically *(my reasoning)*, and combine with a groundedness check.
- **A is wrong.** Encourages more fabrication.
- **C is wrong.** Raises randomness.
- **D is wrong.** Removes transparency and traceability.

---

## Q15. Mode choice

A customer-facing assistant needs a groundedness check on every response with minimal latency. The team also wants to understand **why** specific sentences are flagged while testing. Which assignment is correct?

- A. Reasoning mode in production, Non-Reasoning in development
- B. **Non-Reasoning** in production (fast, binary), **Reasoning** in development and debugging (explains flagged segments)
- C. Reasoning in both
- D. Non-Reasoning in both

**Answer: B**

- **B is correct.** This matches the stated guidance. Reasoning also needs an Azure OpenAI GPT deployment.
- **A is wrong.** Reverses it.
- **C is wrong.** Adds latency and needs a GPT deployment in production.
- **D is wrong.** Loses explanations during debugging.

---

## Q16. High-stakes domain

A medical-information assistant must minimize fabricated dosage details. Which design is **most appropriate**?

- A. A single prompt with a disclaimer
- B. Layered controls: **curated authoritative sources**, answers **restricted to retrieved content with an "I don't know" fallback**, **groundedness checking** (with human review of flagged cases), **human-in-the-loop** for high-impact outputs, and continuous monitoring
- C. Use the highest temperature for completeness
- D. Disable monitoring to protect privacy

**Answer: B**

- **B is correct.** Ungroundedness is a top risk in law, medicine and finance, and the answer is continuous monitoring and layered mitigation. Human oversight is the standard control for consequential output.
- **A is wrong.** A prompt line isn't an enforced control.
- **C is wrong.** More randomness, more risk.
- **D is wrong.** Monitoring is how you detect failures. Use data minimization and retention controls for privacy.

---

## Q17. Responsible AI lifecycle ordering

Order the steps for managing hallucination risk, following the Azure OpenAI responsible AI practices.

1. **Identify** the harm (for example, fabricated policy details) through red teaming and analysis
2. **Measure** its frequency and severity with metrics and a test set
3. **Mitigate** (grounding, prompt changes, groundedness checks, guardrails)
4. **Repeat measurement** to confirm the mitigations work
5. **Operate** with monitoring, alerts and an incident plan

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Q18. Real-world consequence (secondary source)

A third-party article reports that an airline **lost a court case** after its RAG chatbot hallucinated details of a refund policy. What lesson best applies to your own design?

- A. Chatbots are never accountable for statements
- B. Outputs about **policies, prices and commitments** should be tied to the **official policy source**, checked for groundedness, and escalated to a **human** when the source is silent or the stakes are high
- C. Add a longer disclaimer and nothing else
- D. Only use fine-tuning

**Answer: B**

- **B is correct.** Treat consequential statements as controlled outputs. This case comes from a vendor-authored article (Cleanlab), so treat it as an illustration, not an authoritative legal source.
- **A is wrong.** The reported case went the other way.
- **C is wrong.** A disclaimer doesn't fix wrong content.
- **D is wrong.** Fine-tuning alone doesn't guarantee facts.

---

## Q19. Retirement-aware design

A new production RAG system will run well past mid-2027. Which guidance best fits the Learn banner?

- A. Build entirely around Content Safety groundedness detection because it's permanent
- B. Don't depend solely on it. It **retires April 30, 2027**. Plan for **Foundry evaluation tooling** and/or **customer-owned grounding validation** (an LLM or system-prompt-based check)
- C. Ignore groundedness
- D. Use Prompt Shields instead

**Answer: B**

- **B is correct.** Matches the migration guidance.
- **A is wrong.** Ignores the notice.
- **C is wrong.** Removes a key control.
- **D is wrong.** Prompt Shields detect manipulation, not unsupported claims.

---

## Q20. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | Microsoft describes ungrounded output as an inherent feature of generative AI models that can be significantly reduced through monitoring and mitigation | **Yes** |
| 2 | Adding RAG guarantees no hallucination | **No** |
| 3 | A response can be fully grounded in its source and still be wrong in the real world | **Yes** |
| 4 | A system message guarantees the model will follow every instruction | **No** |
| 5 | Lowering temperature alone is a complete fix for hallucination | **No** |
| 6 | Prompt Shields detect ungrounded claims | **No** |
| 7 | The Groundedness evaluator measures precision, and Response Completeness measures recall | **Yes** |

**Why:** 1. That is the Microsoft blog's framing. 2. RAG reduces it. Bad retrieval can still cause it. 3. Stale or wrong sources. 4. Microsoft says it influences but doesn't guarantee compliance. 5. *(my reasoning / general knowledge)* Temperature changes randomness, not what the model knows or what the sources say. 6. They detect manipulation attacks. 7. Groundedness = nothing outside the context. Completeness = nothing critical missing vs ground truth.

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Plausible but unsupported output | Hallucination / ungroundedness |
| "RAG solved it" | RAG reduces, doesn't eliminate |
| Source silent, model answers anyway | Fallback instruction ("I don't know") + groundedness check |
| Prompt line "never make things up" | Influences only. Layer and evaluate |
| Grounded answer, wrong price | Stale source. Audit and refresh grounding data |
| Grounded but off-topic | Check Retrieval and Relevance |
| Wrong chunks retrieved | Chunking, hybrid/semantic search, reranking, query transformation, metadata filters |
| Claims judged entailed / refuted / neutral | NLI-based groundedness detection |
| Fast real-time check | Non-Reasoning mode |
| Why was it flagged? | Reasoning mode (needs Azure OpenAI GPT) |
| Auto-rewrite to match sources | Correction (preview) |
| Invented demographics or emotions | Ungrounded attributes evaluator |
| Invented citations | Validate citations against retrieved IDs |
| High-stakes (law, medicine, finance) | Layered controls + human-in-the-loop + monitoring |
| Planning past April 30, 2027 | Foundry evaluators or your own validation |
| Identify -> Measure -> Mitigate -> Operate | Responsible AI lifecycle. Re-measure after mitigating |

## Memory Aid

```text
HALLUCINATION = plausible + unsupported
CAUSES   : missing knowledge | bad retrieval | irrelevant context woven in | stale source | model over-reach
LAYERS   : 1) GROUND   (curated, current sources; good chunking/hybrid/rerank)
           2) INSTRUCT (answer only from sources; "I don't know" fallback)   <- influences, not guarantees
           3) CHECK    (groundedness: offline evaluator + runtime validation; NLI entailed/refuted/neutral)
           4) HUMAN    (HITL for high-stakes output)
           5) MONITOR  (Identify -> Measure -> Mitigate -> Operate; re-measure)
TRIAD    : Retrieval -> Groundedness -> Relevance   (check ALL three)
WATCH    : Content Safety groundedness detection retires April 30, 2027
```

## Sources Used (retrieved this session)

- Microsoft Learn: Groundedness detection in Azure AI Content Safety (definitions, modes, retirement notice)
- Microsoft Learn: Groundedness detection filter, Microsoft Foundry (same concepts, retirement notice)
- Microsoft Learn: Quickstart: Groundedness detection (preview) (reasoning prerequisite, retirement notice)
- Microsoft Foundry Blog (Mar 28, 2024): Detect and Mitigate Ungrounded Model Outputs (hallucination as plausible yet unsupported, inherent to generative AI, NLI detector, mitigation options, recall limitation of ad hoc LLM chains)
- Microsoft Foundry Blog (Sep 24, 2024): Hallucination correction capability (preview)
- Microsoft Learn: Safety system messages; System message design; Safety system message templates (influence not guarantee, fallback behavior, "approved knowledge base" placeholders)
- Microsoft Learn: Overview of responsible AI practices for Azure OpenAI models (Identify, Measure, Mitigate, Operate)
- Microsoft Learn: Retrieval-Augmented Generation (RAG) evaluators; Built-in evaluators reference (Groundedness 1-5 and pass/fail, Groundedness Pro, Relevance, Response Completeness)
- Microsoft partner solutions repo (GitHub): Mitigating Hallucinations in LLMs with Azure AI Services (RAG data prep, search and retrieval techniques, prompt practices). The retrieved snippet was truncated, so I used only what was visible.
- Secondary: TruLens RAG Triad (context relevance, groundedness, answer relevance); Towards Data Science / Cleanlab article (RAG failure reasons, airline example; vendor-authored); arXiv GASP preprint (RAG reduces but does not eliminate hallucination).
- *(my reasoning / general knowledge)*: the hallucination type table, the temperature statements, the citation-validation design in Q14, and the scenario construction. These are not quoted from Microsoft.
