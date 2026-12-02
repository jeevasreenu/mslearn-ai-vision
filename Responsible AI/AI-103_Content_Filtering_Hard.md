# AI-103: Content Filtering (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **harm categories and severity levels, default thresholds, input vs output filters, blocklists, custom categories, annotate vs block, streaming modes, API behavior, and what content filters do NOT cover.**
> Facts below come from sources retrieved in this session (listed at the end). Items marked *(my reasoning)* are not quoted from Microsoft.
> Naming note: Microsoft Learn now says **guardrails and controls** (older material says **content filters**). Same system, powered by **Azure AI Content Safety**.
> Related sets: *Evaluation + Responsible AI* (guardrail structure, Prompt Shields), *Groundedness*, *Hallucination/Fabrication*.

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| The system classifies harmful content into **four categories: hate (hate and fairness), sexual, violence, self-harm**, for **text and image** | Category-identification scenarios |
| Each category has **four severity levels: safe, low, medium, high** | Threshold scenarios |
| Content at **safe** is **labeled in annotations but is not filtered and is not configurable** | "Can I block safe?" distractors |
| **Default configuration** filters at the **Medium** threshold for **all four categories**, for **both prompts and completions**. **Medium and high are filtered**. **Low and safe are not** | Default-behavior scenarios |
| A threshold blocks **that level and above** (setting Medium blocks medium + high, allows low) | Threshold-direction scenarios |
| Filters evaluate **both input (the prompt, before it reaches the model) and output (the completion, before it reaches the user)** | Input-vs-output scenarios |
| **User prompt attack (jailbreak) detection** and **core-harm filters** are **on by default**. **Document attack detection is OFF by default** | Defaults-trap scenarios |
| Optional **binary classifiers**: **jailbreak risk**, **protected material text**, **protected material code** (existing text/code in public repositories) | Optional-control scenarios |
| **Blocklists**: custom terms, **exact match or regex**, bulk upload via **CSV** (columns **Term** and **Type**), applied to **input and/or output** filters, **reusable** across guardrails. **Blocklist support is limited to Azure OpenAI models** | Custom-term scenarios |
| **Custom categories**: train a new category by **providing examples** of content you need to block | "Block things the four categories don't cover" scenarios |
| Blocked **input** returns an **error response** (HTTP 400). Blocked **output** can return a **filtered completion** (`finish_reason: "content_filter"`, HTTP 200) | API-handling scenarios |
| **Billing:** prompt filtered (400) = charged for **prompt evaluation**. 200 with `content_filter` = charged for **prompt and the completion tokens generated before filtering** | Cost scenarios |
| **Classification models can produce false positives and false negatives.** **Safe** does **not** mean free of other risks, factually accurate, policy-compliant, or appropriate for your app | "Is a safe result a guarantee?" scenarios |
| Text classifiers are **trained and tested** on **English, German, Japanese, Spanish, French, Italian, Portuguese, Chinese**. Other languages work but **performance can vary**, so **test false positives and negatives with representative content** | Multilingual scenarios |
| **Default streaming:** content is **buffered and evaluated** before return, arriving in **chunks**. **Asynchronous Filter:** token-by-token with **no buffering**, but **filter signals are delayed**. Signal guaranteed within roughly a **1,000-character window**. Needs permission to modify content filtering policies | Streaming-mode scenarios |
| Use **default streaming** for regulated customer-facing chatbots. Use **Asynchronous Filter** when latency matters and your app can **redact already displayed content** | Mode-selection scenarios |
| In one Microsoft test, a blocklisted term in the **last ~15-30 words** of a streamed response was returned with `finish_reason: "stop"`, though the same response was blocked when `stream=false`. For zero tolerance, use **non-streaming** or add your own filtering of the final segment | Streaming-edge scenarios |
| Filters **don't apply to embedding models**, and **audio transcription models** (such as Whisper) are excluded | Coverage-gap scenarios |
| **Guardrails for agents** apply only to agents built in **Foundry Agent Service** (preview for agent content safety). **Four intervention points**: user input, tool call (preview), tool response (preview), output | Agent-scope scenarios |
| Content filters are **configured at the resource level and associated with one or more deployments** (classic portal) | Association scenarios |
| Microsoft says it **doesn't store prompts or completions for content filtering** and doesn't use them to train the filter **without user consent** | Privacy scenarios |

## What Each Control Is For

| Control | Detects | Default |
|---|---|---|
| **Hate / Sexual / Violence / Self-harm** filters | Harmful content, graded by severity | On, Medium block, input and output |
| **Prompt Shields: user prompt attack** | Jailbreak attempts in the user's prompt | On |
| **Prompt Shields: document attack** | Hidden instructions in documents or content | **Off** |
| **Protected material (text / code)** | Existing copyrighted text or code | Own default state |
| **Blocklist** | Your own exact or regex terms | You create and attach |
| **Custom category** | Your own harm definition, trained with examples | You create and attach |
| **Groundedness detection** (preview) | Unsupported claims vs sources (retires Apr 30, 2027) | Output filter, own state |

---

## Q1. Default behavior

A new deployment uses the default content filtering configuration. A prompt scores **low** for violence and a completion scores **medium** for hate. What happens?

- A. Both are blocked
- B. Neither is blocked
- C. The **low** violence prompt passes. The **medium** hate completion is **filtered**
- D. The low violence prompt is blocked. The medium hate completion passes

**Answer: C**

- **C is correct.** The default blocks medium and high for all four categories, on both prompts and completions. Low and safe aren't filtered.
- **A is wrong.** Low isn't blocked by default.
- **B is wrong.** Medium is blocked by default.
- **D is wrong.** It reverses the thresholds.

---

## Q2. Safe severity

A compliance officer asks to configure the filter to **block "safe"-level content** in the violence category. What is the correct response?

- A. Set the threshold to Safe
- B. Content at the **safe** level is labeled in annotations but **isn't subject to filtering and isn't configurable**
- C. Safe-level content is deleted at the source
- D. Safe can only be blocked on image content

**Answer: B**

- **B is correct.** Safe is annotated only.
- **A, C and D are wrong.** Not options.

---

## Q3. Threshold direction

A children's learning app wants to block **even mildly** inappropriate content in the sexual category. Which setting best fits?

- A. Raise the threshold to **High only**
- B. Lower the blocking level to **Low** (so low, medium and high are all blocked)
- C. Keep Medium (it blocks low too)
- D. Disable the category

**Answer: B**

- **B is correct.** A stricter policy blocks at a lower severity threshold. Setting it to Low blocks low, medium and high. *(Changes below Medium may require approval depending on the control. Verify in your tenant.)*
- **A is wrong.** High-only is the most permissive.
- **C is wrong.** Medium doesn't block low.
- **D is wrong.** Reduces safety.

---

## Q4. Input vs output (select TWO)

Which **TWO** statements about input and output filters are correct?

- A. **Input filters** evaluate the prompt **before it reaches the model**
- B. **Output filters** evaluate the completion **before it's returned to the user**
- C. Output filters make input filters unnecessary
- D. Content filters run only on the completion
- E. A safe prompt can never produce an unsafe completion

**Answer: A and B**

- **C is wrong.** They protect different points in the flow.
- **D is wrong.** The system filters both.
- **E is wrong.** A harmless prompt can still lead to an unsafe answer, which is why output filtering exists.

---

## Q5. API handling

Your app calls a deployment. In one case the call returns **HTTP 400** with a content filter error. In another, the call returns **200** and the choice has **`finish_reason: "content_filter"`** with truncated text. What explains the difference?

- A. Random behavior
- B. The **prompt was blocked** by the input filter (error response), while in the second case the **completion was filtered** by the output filter (filtered completion)
- C. The model was throttled in both cases
- D. The first is a network error

**Answer: B**

- **B is correct.** Blocked input returns an error. Blocked output can return a filtered completion.
- **A, C and D are wrong.** Not the explanation.

> *Exam tip:* handle both paths in code. Catch the 400, and check `finish_reason` for `content_filter`.

---

## Q6. Billing trap

A prompt is blocked by the input filter (HTTP 400). Another request returns 200 with `finish_reason: "content_filter"` after generating tokens. Which statement about **charges** is correct?

- A. Neither is charged
- B. The 400 case is charged for **prompt evaluation**. The `content_filter` 200 case is charged for **prompt and the completion tokens generated before filtering**
- C. Only the completion is ever charged
- D. Both are free if filtered

**Answer: B**

- **B is correct.** The streaming page states this for both default and asynchronous modes.
- **A, C and D are wrong.** Contradict the documented billing.

---

## Q7. Coverage gap

A team calls an **embedding model** and a **Whisper** audio transcription deployment and expects hate/violence filtering on both. What is the correct position?

- A. Correct. Content filtering applies to every model type
- B. The (classic) content filtering page says the system **doesn't apply to prompts and completions processed by embedding models or audio models such as Whisper**. The current guardrails overview says it applies to Foundry Models sold by Azure **except audio transcription models**. Don't assume coverage for embeddings or transcription without checking
- C. Only embeddings are filtered
- D. Only Whisper is filtered

**Answer: B**

- **B is correct.** There are documented exclusions, and the two pages phrase them slightly differently.
- **A, C and D are wrong.** Contradict the exclusions.

> **Version caution:** the exact exclusion wording differs between the classic and current pages. Check your exam outline.

---

## Q8. Blocklist capabilities (select TWO)

Which **TWO** statements about **blocklists** are correct?

- A. Terms can be **exact match or regex**
- B. A blocklist can be **applied to input and/or output filters** and **reused** across guardrails
- C. Blocklists can only contain single words
- D. Blocklists work for **all** model types in the catalog
- E. Blocklists replace harm category filters

**Answer: A and B**

- **C is wrong.** Phrases and patterns are supported.
- **D is wrong.** Blocklist support is limited to Azure OpenAI models.
- **E is wrong.** They complement the harm filters.

---

## Q9. Choose the right custom control

A bank must block outputs that mention a **competitor's product name** and an **internal project code name**. Which control is the best fit?

- A. Raise the hate threshold to High
- B. A **custom blocklist** (exact match or regex) attached to the output (and input) filter
- C. Groundedness detection
- D. Prompt Shields document attack detection

**Answer: B**

- **B is correct.** Blocklists are for terms specific to your use case, such as competitor names and internal project names.
- **A is wrong.** Harm categories don't cover brand terms.
- **C is wrong.** Groundedness checks support against sources.
- **D is wrong.** Detects injection in documents.

---

## Q10. Custom category vs blocklist

A media company wants to block content about a **concept** (for example "unlicensed financial advice") that can be phrased in countless ways, so an exact word list isn't enough. Which is the better approach?

- A. A longer blocklist of single words
- B. A **custom category** trained by providing examples of the content to block
- C. Lower temperature
- D. A larger context window

**Answer: B**

- **B is correct.** Custom categories fit concepts. Blocklists fit literal terms and patterns.
- **A is wrong.** Misses paraphrases.
- **C and D are wrong.** Unrelated.

---

## Q11. Jailbreak in the user's prompt, default posture

A new deployment uses default settings. Which statement is **correct** about attacks?

- A. Document attack detection is on and user prompt attack detection is off
- B. **User prompt attack detection is on by default. Document attack detection is off by default and must be enabled**
- C. Both are off
- D. Both are on

**Answer: B**

- **B is correct.** This is the documented default (DefaultV2).
- **A is wrong.** Reverses it.
- **C and D are wrong.** Don't match the defaults.

---

## Q12. "Safe" isn't a guarantee

A reviewer says: *"The filter returned Safe for this answer, so it's accurate and policy-compliant."* What is the **best correction**?

- A. Correct, because Safe means verified
- B. A Safe result only means the classifier **didn't identify content at a higher severity for that harm category**. It doesn't establish the content is free of other risks, factually accurate, policy-compliant or appropriate. Models can also have **false positives and false negatives**
- C. Safe means the content was human-reviewed
- D. Safe means the content is copyright-free

**Answer: B**

- **B is correct.** This is stated in the harm categories page.
- **A, C and D are wrong.** Overstate what Safe means.

---

## Q13. Multilingual deployment

A Swahili-language support bot passes all filter tests in English. Which action best follows Microsoft guidance?

- A. Assume filtering performs identically in every language
- B. The classifiers are **trained and tested** on a set of languages (English, German, Japanese, Spanish, French, Italian, Portuguese, Chinese). For other languages, **performance can vary**, so **test both false positives and false negatives with representative content** in each language you use
- C. Translate the filter into Swahili
- D. Disable filtering for non-English users

**Answer: B**

- **B is correct.** The classifiers can work in other languages but accuracy and false-positive rates may vary.
- **A is wrong.** Not guaranteed.
- **C is wrong.** Not a feature.
- **D is wrong.** Removes protection.

---

## Q14. Streaming mode choice

Which assignment of streaming mode is **best**?

| # | Scenario |
|---|---|
| 1 | Customer-facing chatbot in a regulated industry. Nothing may be displayed before vetting |
| 2 | Internal creative-writing tool where smooth token-by-token output matters and the app can redact displayed text if a signal arrives |

Options: **(a)** Default (buffered) streaming, **(b)** Asynchronous Filter

**Answer:** 1-a, 2-b

- Default streaming vets chunks before returning them. Asynchronous Filter trades real-time vetting for lower latency and **delayed** signals, so the app must handle retroactive removal.

---

## Q15. Asynchronous Filter details (select TWO)

Which **TWO** statements about **Asynchronous Filter** are correct?

- A. Completion content is returned **token by token without buffering** for filtering
- B. Filtering signals and annotations can arrive **after** content is displayed, so the app should consume annotations and be ready to **remove or replace** content
- C. It guarantees harmful content is never displayed
- D. It needs no permissions to enable
- E. It is the safest mode for regulated chatbots

**Answer: A and B**

- **C is wrong.** Some harmful content could be displayed before the signal arrives. Delayed signals are guaranteed within about a 1,000-character window.
- **D is wrong.** Configuration requires permission to modify content filtering policies.
- **E is wrong.** Default streaming is recommended when maximum safety is needed.

---

## Q16. Last-segment edge case

A team uses default streaming with an output **blocklist**. During testing, a blocklisted term near the **very end** of a response sometimes reaches the client with `finish_reason: "stop"`. They need zero tolerance. Which approach does Microsoft's note suggest?

- A. Ignore it
- B. Use **non-streaming** requests, or **apply your own filtering to the final segment** of the stream
- C. Increase `max_output_tokens`
- D. Switch to Asynchronous Filter

**Answer: B**

- **B is correct.** The page notes that the last segment may be returned before the policy is applied, and recommends non-streaming or your own filtering.
- **A is wrong.** Violates zero tolerance.
- **C is wrong.** Unrelated.
- **D is wrong.** Asynchronous Filter delays signals even more.

---

## Q17. Agent scope (select TWO)

For agents, which **TWO** statements are correct?

- A. Guardrails apply to agents developed in **Foundry Agent Service**
- B. **Tool call** and **tool response** are agent-only intervention points (preview)
- C. Guardrails apply to every agent registered in the Control Plane
- D. There are only two intervention points for every resource
- E. Tool response scanning is generally available for all models

**Answer: A and B**

- **C is wrong.** The system currently applies only to agents developed in Foundry Agent Service.
- **D is wrong.** Four intervention points exist.
- **E is wrong.** Tool call and tool response are agent-only previews.

---

## Q18. Annotate vs block

A pilot team wants to **record** harmful detections for analysis but **not block users** during the first month. Which approach fits?

- A. Block everything
- B. Configure the control to **annotate** (record the detection) and tighten to **annotate and block** later after reviewing the results
- C. Turn off all controls
- D. Set only prompts to block

**Answer: B**

- **B is correct.** Controls are configured with a response action (annotate or block). Starting with annotation gives visibility without user impact. *(The retrieved text states the annotate/block pattern for guardrail controls generally. Check the available actions per control in the portal.)*
- **A is wrong.** Blocks users.
- **C is wrong.** Loses visibility.
- **D is wrong.** Still blocks.

---

## Q19. Match the risk to the control

| # | Risk |
|---|---|
| 1 | Graphic violent content above your threshold in a completion |
| 2 | Competitor names and internal code names appearing in answers |
| 3 | Hidden instructions embedded in an uploaded document |
| 4 | Content about a concept that the four categories don't cover, phrased many ways |
| 5 | The model reproduces song lyrics |

Options: **(a)** Prompt Shields document attack detection, **(b)** Blocklist, **(c)** Violence severity threshold, **(d)** Custom category, **(e)** Protected material detection

**Answer:** 1-c, 2-b, 3-a, 4-d, 5-e

---

## Q20. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | The four core categories are hate, sexual, violence and self-harm | **Yes** |
| 2 | The default setting blocks only high-severity content | **No** |
| 3 | Safe-level content is configurable for blocking | **No** |
| 4 | A blocked prompt returns an error response, while a blocked completion can come back as a filtered completion | **Yes** |
| 5 | Document attack detection is on by default | **No** |
| 6 | Blocklist support covers every model type in the catalog | **No** |
| 7 | Microsoft says it doesn't use your prompts and completions to train the filter without consent | **Yes** |

**Why:** 1. The documented categories. 2. Medium and high are blocked by default. 3. Safe is annotation-only. 4. Documented API behavior. 5. It is off by default. 6. Limited to Azure OpenAI models. 7. Stated in the privacy note.

---

## Q21. Ordering: designing a content filtering policy

Order the steps.

1. Identify the harms and audience for the app (for example, children vs internal analysts)
2. Choose **severity thresholds** per category and decide **annotate vs block** for input and output
3. Add **blocklists / custom categories** for terms and concepts specific to your use case
4. **Test** with representative content (including each language you support) for false positives and false negatives
5. Apply the guardrail to the deployment (and agent), then **monitor** and refine

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Four categories | Hate, sexual, violence, self-harm |
| Four severity levels | Safe, low, medium, high |
| Default threshold | Medium (blocks medium + high), input and output |
| Safe level | Annotated only, not configurable |
| Stricter policy | Lower the blocking threshold (Low blocks low+) |
| Blocked prompt | Error response (HTTP 400) |
| Blocked completion | Filtered completion, `finish_reason: content_filter` |
| Charges on filtered calls | Prompt (400). Prompt + generated tokens (200 content_filter) |
| Exact terms or regex | Blocklist (Azure OpenAI models only) |
| Concept phrased many ways | Custom category (train with examples) |
| Jailbreak in user prompt | Prompt Shields user prompt attack (on by default) |
| Hidden instructions in documents | Document attack detection (**off by default**) |
| Copyrighted text or code | Protected material detection |
| Unsupported claims | Groundedness (not a harm filter) |
| Non-English language | Trained set is 8 languages. Test false positives and negatives |
| "Safe" means safe? | No. Not accuracy, compliance or risk-free |
| Buffered, vetted chunks | Default streaming |
| Token by token, delayed signals | Asynchronous Filter |
| Last streamed segment slipping through | Non-streaming or your own final-segment filter |
| Embedding or Whisper | Check coverage. Exclusions are documented |
| Agent guardrails | Foundry Agent Service agents only. Tool call and tool response are previews |

## Memory Aid

```text
CATEGORIES : HATE - SEXUAL - VIOLENCE - SELF-HARM   (text + image)
SEVERITY   : SAFE (annotate only) < LOW < MEDIUM < HIGH     DEFAULT = block MEDIUM and up
WHERE      : INPUT (before model) + OUTPUT (before user); agents add TOOL CALL + TOOL RESPONSE (preview)
ACTION     : ANNOTATE or BLOCK
EXTRAS     : Prompt Shields (user ON / document OFF) | Protected material | Blocklist (terms) | Custom category (concepts)
API        : prompt blocked = 400 | completion filtered = 200 + finish_reason content_filter
STREAMING  : default = buffered + vetted | async = fast + delayed signals (redact in your app)
REMEMBER   : classifiers err (false +/-), test every language, "Safe" is not a guarantee
```

## Sources Used (retrieved this session)

- Microsoft Learn: Harm categories and severity levels in Microsoft Foundry (four categories, four severity levels, safe not filtered, language training set, false positives/negatives, Safe disclaimer)
- Microsoft Learn: Harm categories in Azure AI Content Safety (same content)
- Microsoft Learn (classic): Content filtering for Microsoft Foundry Models (input and output filtering, embedding and audio exclusions, privacy note)
- Microsoft Learn (classic): How to configure content filters (default Medium threshold, optional binary classifiers, resource-level association, portal steps)
- Microsoft Learn (classic): Default Guardrails & controls policies (DefaultV2, document attack off by default, blocked input returns error, blocked output may return filtered completion)
- Microsoft Learn: Guardrails and controls overview (guardrail structure, four intervention points, agent scope, egress controls)
- Microsoft Learn: Content Streaming (default vs asynchronous filtering, last-segment test result, ~1,000-character window, billing, API version, permissions)
- Microsoft Learn: How to use blocklists (Azure OpenAI-only support, exact and regex)
- AI Skills Navigator / Microsoft Learn training: Create and manage blocklists (CSV bulk add with Term and Type, reuse across guardrails)
- Azure product page / Foundry model catalog: Azure AI Content Safety (custom categories, Prompt Shields, protected material)
- Secondary: DeepWiki page on Foundry content filter configuration (threshold semantics, HTTP 400 flow), Jannik Reinhard and Penthara AI blogs (layered controls, intervention-point framing)
- *My reasoning*: the scenario framing in Q3, Q9, Q10 and Q16, and the ordering in Q21. Not quoted from Microsoft. Q3 and Q18 mention that some changes may need approval or have per-control action options. Verify the exact behavior in your tenant.
