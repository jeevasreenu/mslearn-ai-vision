# AI-103: Guardrails (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **guardrail structure (risk + intervention point + action), the four intervention points, agent vs model scope, assignment and precedence, network egress controls for hosted agents, Task Adherence, and what guardrails do NOT replace.**
> Facts below come from sources retrieved in this session (listed at the end). Items marked *(my reasoning)* are not quoted from Microsoft.
> Related sets: *Content Filtering* (categories, severity, streaming, blocklists), *Evaluation + Responsible AI* (Prompt Shields, evaluators), *Human-in-the-Loop*, *Groundedness*.
> Many agent guardrail features are **preview**, and egress status wording differs between pages. Check your exam outline.

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| A **guardrail** is a **named collection of controls**. A **control** defines a **risk to detect**, the **intervention point(s)** to scan, and the **response action** | Structure scenarios |
| Guardrails apply to **models and agents**. Risks are flagged by **classification models from Azure AI Content Safety** | Scope scenarios |
| **Four intervention points:** **User input**, **Tool call (preview, agents only)**, **Tool response (preview, agents only)**, **Output** | Where-to-scan scenarios |
| **Why agents need more than model-level guardrails:** when an agent calls tools, writes to databases or triggers downstream processes, attacks or malfunctions can leak data or run harmful actions. Model-only guardrails leave these vectors exposed | "Why tool-level points?" scenarios |
| **User input** example: *user input attack* (jailbreak) control, **annotate and block**. A detected attack stops the input from reaching the model and halts the interaction | Input scenarios |
| **Tool call** example: *hate (high)* control, **annotate and block**. The content the agent is about to send to a tool is scanned. If detected, **the tool call isn't executed and the agent stops until there is another user input** | Tool-call scenarios |
| **Tool response** example: *indirect attack*, **annotate and block**. The payload each tool returns is scanned **before it is added to the agent's memory or returned to the user**. If detected, the agent **stops operating immediately** and the malicious content isn't saved | Indirect-injection scenarios |
| **Output** example: *protected material for text*, **annotate only**. A flag appears in the API's **annotation response** | Output scenarios |
| Some risks can only be scanned at certain points. For example **user input attacks** can be scanned **only at user input**, because by definition they are malicious content added to the user input | Applicability scenarios |
| Control wizard: pick a **risk**, pick **intervention point(s)** and **one action**. Recommended defaults are shown | Portal-configuration scenarios |
| **Latency:** guardrail processing at **each** intervention point adds roughly **50-100 ms** | Performance scenarios |
| **Create** in the Foundry portal: **Build > Guardrails > Create Guardrail**. Needs **Foundry Account Owner** role or higher (previously named **Azure AI Account Owner**; the rename didn't change role IDs or permissions) | Permission scenarios |
| A guardrail is represented by a **Responsible AI (RAI) policy** | Terminology scenarios |
| **Precedence (Microsoft azure-skills repo):** a guardrail **assigned to a hosted agent fully overrides** the model deployment's guardrail. **If none is assigned, the agent inherits** the deployment's guardrail | "Which guardrail wins?" scenarios |
| Attach targets: **hosted agent** (`rai_config` / `rai_policy_name` = **full ARM resource ID**), **model deployment** (`raiPolicyName` = **guardrail name only**), **toolbox** | Assignment scenarios |
| **Request-time override** of a deployment's guardrail: **`x-policy-id` header**. **Not available for image input** scenarios | Per-request scenarios |
| Guardrails apply to **all Foundry Models sold by Azure except audio transcription models**. For agents, **only agents developed in Foundry Agent Service**, not other agents registered in the Foundry Control Plane | Coverage scenarios |
| **Network egress controls** govern **outbound connections** a **hosted agent** makes. Also supported for **prompt agents that use the Microsoft Copilot harness (preview)**. They **don't affect other prompt agents or model deployments**. Configured in the **same guardrail (RAI policy)** | Egress-scope scenarios |
| Egress rules (Microsoft Message Center, Learn, blog): **ordered**, matched on **destination host** (FQDN, wildcards like `*.contoso.com`). **First match wins**. If none match, the policy's **default action** applies. Actions: **Allow, Deny, Transform** (modify request headers), **Rewrite** (send elsewhere) | Rule-evaluation scenarios |
| **Allow-list** = `defaultAction: Deny` plus allow rules. **Deny-list** = `defaultAction: Allow` plus deny rules | Default-action scenarios |
| Egress **modes:** **audit** (logs would-deny decisions without blocking) and **enforce** (blocks denied traffic). **Audit only softens Deny actions.** Start in audit, review real traffic, then enforce | Rollout scenarios |
| Foundry keeps its **own foundational domains allow-listed** so the hosted agent still functions. Every egress decision is emitted to **Application Insights** | Platform-plumbing scenarios |
| **Azure Policy governance for egress** (preview, hosted agents only): the **RAI policy stores egress rules**. An **Azure Policy definition checks** whether a configuration meets your requirements. **Assigning a definition doesn't create or attach an RAI policy.** Use **Audit** first, then **Deny**. Allow **30-60 minutes** for data-plane propagation. A **project-scoped assignment doesn't cover account-level RAI policies** | Governance scenarios |
| **Task Adherence** (preview): detects tool calls **misaligned with the user's request or instructions**, with reasoning, as a signal to **block** the tool call or **escalate to a human**. Now also a native risk in the guardrail stack at the **tool call** point (secondary source) | Agent-drift scenarios |
| **PII detection** is described for the **output** point, **Prompt Shields** for **user input and tool response** (secondary source) | Control-placement scenarios |
| Guardrails **don't establish identity or authorization**. Use **Entra ID** (who), **RBAC** (which resources), **application authorization** (which records), plus network isolation, Defender for Cloud and Purview. Guardrails evaluate whether the interaction is **unsafe, malicious or policy-violating** | Defense-in-depth scenarios |
| **Foundry Control Plane** lets you apply and update controls centrally so every agent reflects your standards | Fleet-governance scenarios |

## Intervention Point Quick Reference

| Point | What is scanned | Typical risks | Typical action | Availability |
|---|---|---|---|---|
| **User input** | Prompt sent to a model or agent | Jailbreak (user input attack), harm categories | Annotate and block | Models and agents |
| **Tool call** | Tool name, arguments and data the agent proposes to send | Harm in arguments, task misalignment, prohibited actions | Annotate and block | **Agents only, preview** |
| **Tool response** | Payload returned by a tool, before memory or user | Indirect prompt injection | Annotate and block | **Agents only, preview** |
| **Output** | Final completion to the user | Harm categories, protected material, PII | Annotate or block | Models and agents |

---

## Q1. Anatomy

Which description of a Foundry **guardrail** is correct?

- A. A single regex applied to every request
- B. A **named collection of controls**, where each control defines a **risk to detect, the intervention points to scan, and the response action**
- C. A fine-tuning dataset
- D. A dashboard of evaluation scores

**Answer: B**

- **B is correct.** That is the documented structure.
- **A, C and D are wrong.** None describes how guardrails are built.

---

## Q2. Why tool-level intervention points?

A team already has strong model-level content filters on their deployment. A security reviewer still requires **tool call** and **tool response** controls for their agent. Which statement best justifies this?

- A. Model-level filters scan tool traffic automatically
- B. When an agent calls tools, writes to databases or triggers downstream processes, attacks can steer it off course or leak data through paths **that model-level guardrails alone leave exposed**
- C. Tool-level controls replace the need for output filters
- D. Tool-level controls are required for all models

**Answer: B**

- **B is correct.** The intervention-points page makes this argument for agents.
- **A is wrong.** Model-level filters don't cover the tool path.
- **C is wrong.** Output filters still protect the final response.
- **D is wrong.** Tool points are agent-only.

---

## Q3. Blocked tool call, what happens next?

A *hate (high)* control with **annotate and block** is configured at the **tool call** point. The agent proposes a tool call whose arguments contain hateful text. What happens?

- A. The tool runs, and the output is filtered later
- B. **The tool call isn't executed**, and the agent stops functioning until there is another user input
- C. The guardrail rewrites the arguments and runs the tool
- D. The model deployment is deleted

**Answer: B**

- **B is correct.** This matches the documented example.
- **A is wrong.** Block means the call doesn't run.
- **C is wrong.** Guardrails don't rewrite tool arguments. *(Egress Transform rules modify request headers on outbound traffic, which is a different control.)*
- **D is wrong.** Not a guardrail action.

---

## Q4. Indirect injection through a tool

An agent reads web pages through a tool. A page hides instructions telling the agent to leak data. The user's own prompt is harmless. Which control and point best stops this **before the content enters the agent's memory**?

- A. User input attack control at **user input**
- B. **Indirect attack** control at **tool response** (annotate and block)
- C. Protected material at **output**
- D. Hate control at **tool call**

**Answer: B**

- **B is correct.** The tool response is scanned before it's added to the agent's memory or returned to the user. If detected, the agent stops and the malicious content isn't saved.
- **A is wrong.** The user's prompt isn't the carrier.
- **C is wrong.** Detects copyrighted text, not injections.
- **D is wrong.** That scans what the agent sends out, not what comes back.

---

## Q5. Applicability (select TWO)

Which **TWO** statements about where risks can be scanned are correct?

- A. **User input attacks** can be scanned **only at user input**, because by definition they are malicious content added to the user's input
- B. The portal shows **recommended** intervention points and actions for the risk you select, and some points aren't offered when inapplicable
- C. Every risk can be scanned at all four intervention points
- D. A control can be configured with several different actions at once
- E. Tool call is available for models and agents

**Answer: A and B**

- **C is wrong.** Applicability differs by risk.
- **D is wrong.** The wizard lets you pick **one action** per control.
- **E is wrong.** Tool call is agents only (preview).

---

## Q6. Annotate only

A *protected material for text* control at the **output** point is set to **annotate only**. A response contains copyrighted lyrics. What is the result?

- A. The response is blocked
- B. The response is delivered, and a **flag appears in the annotation response** returned by the API
- C. The agent is deleted
- D. The user input is blocked retroactively

**Answer: B**

- **B is correct.** Annotate only records the detection without blocking.
- **A is wrong.** That would be annotate and block.
- **C and D are wrong.** Not guardrail behavior.

---

## Q7. Latency budget

An architect plans guardrails at **all four** intervention points on a latency-sensitive agent. Which statement from the documentation should she factor in?

- A. Guardrails add no latency
- B. Guardrail processing at **each** intervention point adds approximately **50-100 ms**
- C. Guardrails add a fixed 10 seconds
- D. Latency applies only to the output point

**Answer: B**

- **B is correct.** More points mean more cumulative overhead, so enable the points your risk analysis justifies. *(my reasoning on the design implication)*
- **A, C and D are wrong.** Contradict the performance note.

---

## Q8. Precedence

A model deployment has guardrail **G-Model**. A hosted agent running on that deployment is assigned guardrail **G-Agent**. Which statement is correct?

- A. Both apply and the strictest result wins
- B. **G-Agent fully overrides** the deployment's guardrail for that agent. If no guardrail were assigned to the agent, it would **inherit** G-Model
- C. G-Model always wins
- D. Neither applies until an administrator merges them

**Answer: B**

- **B is correct.** This is the documented precedence in Microsoft's azure-skills repo.
- **A is wrong.** There is no merge or strictest-wins rule stated.
- **C and D are wrong.** Contradict the precedence.

> *Tip:* because the agent's guardrail **replaces** the deployment's, a weaker agent guardrail can silently drop protections the deployment had. Review both. *(my reasoning)*

---

## Q9. Assignment syntax (select TWO)

Which **TWO** statements about attaching guardrails are correct?

- A. For a **hosted agent**, `rai_policy_name` must be the **full ARM resource ID** of the RAI policy
- B. For a **model deployment**, `raiPolicyName` is the **guardrail name** (not the full resource ID)
- C. Both paths accept either the name or the resource ID interchangeably
- D. A guardrail attaches automatically to every resource in the subscription
- E. Hosted agents can't have guardrails

**Answer: A and B**

- **C is wrong.** The two paths differ, which is a common source of errors.
- **D is wrong.** You assign guardrails explicitly.
- **E is wrong.** Hosted agents are a primary target.

---

## Q10. Per-request override

A developer wants one call to use a stricter guardrail than the deployment default without changing the deployment. What does the documentation describe?

- A. Redeploy the model
- B. Send the **`x-policy-id` header** with the guardrail name. Note that **request-time override isn't available for image input** scenarios
- C. Add the guardrail name to the prompt
- D. Change the temperature

**Answer: B**

- **B is correct.** Documented override mechanism and its limitation.
- **A is wrong.** Unnecessary.
- **C is wrong.** A prompt isn't an enforcement mechanism.
- **D is wrong.** Unrelated.

---

## Q11. Scope trap

A company registers several third-party agents in the **Foundry Control Plane** and assumes Foundry guardrails now protect them all. What is the correct position?

- A. Correct. Guardrails apply to every registered agent
- B. The guardrail system currently applies to **agents developed in Foundry Agent Service**, **not** to other agents registered in the Control Plane. Models are covered, except **audio transcription models**
- C. Guardrails apply only to image models
- D. Guardrails apply only outside Foundry

**Answer: B**

- **B is correct.** The overview states this scope and the audio exclusion.
- **A is wrong.** Registration doesn't extend runtime guardrails.
- **C and D are wrong.** Don't match the stated scope.

---

## Q12. Egress scope (select TWO)

Which **TWO** resources do **network egress controls** apply to?

- A. **Hosted agents**
- B. **Prompt agents that use the Microsoft Copilot harness** (preview)
- C. Every prompt agent
- D. Every model deployment
- E. Embedding deployments

**Answer: A and B**

- **C, D and E are wrong.** Egress controls don't affect other prompt agents or model deployments.

---

## Q13. Rule evaluation

An egress policy has these ordered rules and `defaultAction: Deny`:
1. Allow `api.finance.contoso.com`
2. Deny `*.contoso.com`
3. Allow `*.contoso.com`

The agent calls `api.finance.contoso.com`, then `files.contoso.com`, then `evil.example.net`. What happens?

- A. All three are allowed
- B. Call 1 **allowed** (rule 1 matches first). Call 2 **denied** (rule 2 matches first, rule 3 never reached). Call 3 **denied** (no match, so the default action **Deny** applies)
- C. Call 1 denied by rule 2
- D. Rules are evaluated bottom to top

**Answer: B**

- **B is correct.** Rules are evaluated top to bottom, the first match wins, and unmatched traffic gets the default action.
- **A is wrong.** Ignores rule order and default.
- **C is wrong.** Rule 1 matches before rule 2.
- **D is wrong.** Evaluation is top-down.

---

## Q14. Match the egress action

| # | Need |
|---|---|
| 1 | Let a request to an approved host through unchanged |
| 2 | Block a request to an unapproved host |
| 3 | Let the request through but add or modify outbound request headers |
| 4 | Send the request to a different destination |

Options: **(a)** Allow, **(b)** Deny, **(c)** Transform, **(d)** Rewrite

**Answer:** 1-a, 2-b, 3-c, 4-d

> **Status note:** Learn's guardrails overview says egress controls are **generally available except Transform rules (preview)**, while a Foundry blog and Message Center post describe the capability as **public preview** (not for production). The blog's own wording is older than the Learn text *(my reasoning)*, so treat Learn as authoritative and verify your exam version.

---

## Q15. Safe rollout

A team will move a hosted agent from open internet access to an **allow-list**. They aren't sure which destinations the agent really calls. What is the recommended rollout?

- A. Enable **enforce** mode on day one
- B. Start in **audit** mode (logs would-deny decisions without blocking), review real traffic in Application Insights, refine rules, then switch to **enforce**
- C. Disable logging
- D. Remove all rules

**Answer: B**

- **B is correct.** Audit mode lets you observe before blocking. Audit only softens Deny actions, and every egress decision goes to Application Insights.
- **A is wrong.** May break legitimate calls.
- **C is wrong.** Removes visibility.
- **D is wrong.** Removes control.

---

## Q16. Platform domains

A team sets `defaultAction: Deny` and worries the hosted agent will break because they can't list Microsoft's internal service endpoints. What does Microsoft state?

- A. The agent will certainly break
- B. Foundry keeps its **foundational domains allow-listed** so the hosted agent can still function. A deny default doesn't block every runtime connection
- C. Internal endpoints must be listed manually
- D. Deny default is unsupported

**Answer: B**

- **B is correct.** Stated in the Message Center item and the Foundry blog.
- **A, C and D are wrong.** Contradict that statement.

---

## Q17. Azure Policy and egress

A governance team wants to **require** that every hosted agent in the tenant has an egress policy meeting company rules. They assign an Azure Policy definition and expect agents to receive an RAI policy automatically. What is wrong with that expectation?

- A. Nothing. Assignment attaches an RAI policy
- B. **Assigning an Azure Policy definition doesn't create or attach an RAI policy.** The RAI policy stores the egress rules, and Azure Policy only **checks** compliance. Audit first, then switch to Deny
- C. Azure Policy can't govern egress at all
- D. It applies to every prompt agent

**Answer: B**

- **B is correct.** Learn states this explicitly.
- **A is wrong.** Reverses it.
- **C is wrong.** Governance for hosted-agent egress exists (preview).
- **D is wrong.** Supported only for hosted agents.

---

## Q18. Azure Policy gotchas (select TWO)

Which **TWO** are documented considerations for Azure Policy governance of egress guardrails?

- A. Allow **30-60 minutes** for data-plane policy changes to propagate, including when you switch from Audit to Deny
- B. An assignment scoped **only to a project doesn't cover account-level RAI policies** outside that project's hierarchy
- C. Changes take effect instantly with no delay
- D. It works for all prompt agents
- E. It needs no permissions

**Answer: A and B**

- **C is wrong.** There's a propagation delay.
- **D is wrong.** Hosted agents only.
- **E is wrong.** You need permission to create policy assignments (for example Resource Policy Contributor).

---

## Q19. Task adherence at the tool call

A user asks *"How much annual leave do I have left?"* The agent plans to call `apply_leave()`. No harmful content is involved. Which guardrail-related capability targets this problem, and what can you do with its signal?

- A. Hate severity threshold
- B. **Task Adherence** (preview): flags tool calls misaligned with the user's request, provides reasoning, and lets you **block the tool call or escalate to human review**
- C. Protected material detection
- D. Groundedness detection

**Answer: B**

- **B is correct.** It catches intent mismatches such as a read request turning into a write action.
- **A is wrong.** Harm categories don't detect misalignment.
- **C and D are wrong.** Different risks.

---

## Q20. Guardrails vs identity

A support agent shows a customer record to a user who isn't authorized to view it. The content is harmless, and no guardrail triggers. What is the **best** conclusion?

- A. Tighten the hate severity threshold
- B. This is an **authorization** issue. Guardrails evaluate unsafe, malicious or policy-violating content, while **Entra ID, RBAC and application authorization** decide who can access which records
- C. Enable Prompt Shields document attack detection
- D. Increase temperature

**Answer: B**

- **B is correct.** Guardrails don't establish identity or authorization.
- **A is wrong.** Not a harm issue.
- **C is wrong.** No injection involved.
- **D is wrong.** Unrelated.

---

## Q21. Defense in depth (select TWO)

An agent can read from storage, call APIs and email customers. Which **TWO** combinations are the best layered design?

- A. Guardrails (injection, harm, task adherence) **plus** a distinct agent identity with **least-privilege RBAC**
- B. **Human approval** for sensitive actions plus **network egress allow-listing** for hosted agents
- C. Guardrails alone, with the agent running as an admin
- D. A system prompt that says "stay safe" as the only control
- E. Disable logging so attackers can't read it

**Answer: A and B**

- **C is wrong.** Over-privilege defeats the purpose.
- **D is wrong.** A prompt isn't an enforced control.
- **E is wrong.** Logging supports audit and detection.

---

## Q22. Place the control (matching)

| # | Risk |
|---|---|
| 1 | A user types a jailbreak prompt |
| 2 | A tool returns a document with hidden instructions |
| 3 | The agent proposes to send hateful text to a tool |
| 4 | The final answer reproduces copyrighted lyrics |
| 5 | The agent tries to call an unapproved external host |

Options: **(a)** Tool response, **(b)** User input, **(c)** Tool call, **(d)** Output, **(e)** Network egress control (hosted agent)

**Answer:** 1-b, 2-a, 3-c, 4-d, 5-e

---

## Q23. Permissions

A developer can view the Foundry project but can't create guardrails. What does the how-to article list as the minimum?

- A. Reader on the subscription
- B. **Foundry Account Owner** role or higher on the Azure AI resource (formerly **Azure AI Account Owner**)
- C. Billing Reader
- D. No role is needed

**Answer: B**

- **B is correct.** The rename didn't change role IDs or core permissions.
- **A, C and D are wrong.** Don't grant guardrail authoring.

---

## Q24. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | A control defines a risk, intervention points and an action | **Yes** |
| 2 | Tool call and tool response intervention points apply to models | **No** |
| 3 | A guardrail assigned to a hosted agent overrides the deployment's guardrail | **Yes** |
| 4 | Egress controls affect all prompt agents and model deployments | **No** |
| 5 | In egress rules, the first matching rule wins | **Yes** |
| 6 | Guardrails replace RBAC and application authorization | **No** |
| 7 | Guardrails add no latency | **No** |

**Why:** 1. The documented structure. 2. They're agent-only (preview). 3. Documented precedence. 4. Only hosted agents and Copilot-harness prompt agents. 5. Rules are ordered top-down. 6. They evaluate content and activity, not identity or authorization. 7. About 50-100 ms per intervention point.

---

## Q25. Ordering: building a guardrail for an agent

Order the steps.

1. Identify risks for the use case (jailbreak, indirect injection, harmful tool arguments, copyrighted output, outbound calls)
2. Create the guardrail (**Build > Guardrails > Create Guardrail**) and add **controls**: risk, intervention point(s), one action each
3. Assign the guardrail to the **agent** (hosted agent: full resource ID) or the **model deployment** (name)
4. **Test** with representative and adversarial inputs, starting with annotate or audit where appropriate
5. Move to block/enforce, then **monitor** annotations and Application Insights and refine

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Guardrail structure | Named collection of controls. Control = risk + intervention point(s) + action |
| Four intervention points | User input, Tool call*, Tool response*, Output (*agents only, preview) |
| Jailbreak in the prompt | User input attack control at user input |
| Hidden instructions returned by a tool | Indirect attack at tool response (agent stops, content not saved) |
| Dangerous arguments to a tool | Tool call control (call not executed, agent stops until the next input) |
| Copyright check on the final text | Output, protected material (annotate only flags it) |
| Latency per intervention point | About 50-100 ms |
| Guardrail on agent and on deployment | Agent's guardrail fully overrides. If none, inherits |
| Hosted agent attach | `rai_policy_name` = full ARM resource ID |
| Model deployment attach | `raiPolicyName` = name only |
| Per-request override | `x-policy-id` header (not for image input) |
| Control Plane-registered third-party agents | Not covered. Only Foundry Agent Service agents |
| Audio transcription models | Excluded |
| Outbound calls from a hosted agent | Network egress controls (Allow/Deny/Transform/Rewrite) |
| Egress evaluation | Ordered, first match wins, then default action |
| Allow-list design | `defaultAction: Deny` plus allow rules |
| Observe before blocking | Audit mode, then enforce |
| Enforce egress standards across tenant | Azure Policy (hosted agents, preview). Audit then Deny. Allow 30-60 min |
| Read request turns into write action | Task Adherence (block or escalate to human) |
| Unauthorized record access | Identity/RBAC/app authorization, not guardrails |
| Need to create guardrails | Foundry Account Owner or higher |

## Memory Aid

```text
GUARDRAIL = named set of CONTROLS
CONTROL   = RISK + INTERVENTION POINT(S) + ACTION (annotate | annotate and block)

THE FOUR POINTS (trace one agent turn):
  USER INPUT -> [model] -> TOOL CALL* -> [tool] -> TOOL RESPONSE* -> [agent memory] -> OUTPUT
  (* agents only, preview)  ~50-100 ms per point

SCOPE   : Models (not audio transcription) + Foundry Agent Service agents
PRECEDENCE: agent guardrail > deployment guardrail (agent replaces, else inherits)
EGRESS  : hosted agents (+ Copilot-harness prompt agents) | ordered rules | first match | default action | audit -> enforce
NOT     : identity, authorization, or a replacement for RBAC
```

## Sources Used (retrieved this session)

- Microsoft Learn: Guardrails and controls overview in Microsoft Foundry (structure, four intervention points, scope, egress status, exclusions)
- Microsoft Learn: Intervention points concepts (examples of controls and actions at each point, latency note, rationale for agent-level guardrails)
- Microsoft Learn: How to configure guardrails and controls in Microsoft Foundry (portal steps, wizard behavior, role requirements and role rename, network control scope)
- Microsoft Learn: Add guardrails to a hosted agent (`rai_config`, full ARM resource ID, attach methods, invocations-protocol note)
- Microsoft Learn: Govern hosted agent egress with Azure Policy (preview) (RAI policy vs Azure Policy, audit then deny, propagation time, scope limits)
- Microsoft Learn: Agentic Workflows Task Adherence (preview) (purpose, block and HITL escalation)
- Microsoft GitHub repo (microsoft/azure-skills): Attach a Guardrail (precedence, attach targets, `x-policy-id` header, image-input limitation)
- Microsoft Message Center item AZ571821 and Microsoft Foundry Blog (Sep 2026): network egress controls (ordered rules, actions, audit and enforce modes, Application Insights logging, foundational domains)
- Azure product pages: Foundry Control Plane; Content Safety in Foundry Control Plane (central controls, Entra Agent ID)
- Secondary: Simon Painter (MVP) blog on egress (first-match, default action, audit softens Deny); James Westall blog (Prompt Shields, Task Adherence, PII placement across intervention points); GapVelocity blog (Task Adherence promoted to a native guardrail risk, example scenarios); The Data Community SC-500 prep post (guardrails vs identity and authorization, defense in depth); LinkedIn post by Jasjit Chopra (layered stack explanation).
- *My reasoning*: the scenario design in Q8's tip, Q13's rule-order example, Q7's design implication and Q14's status reconciliation. Not quoted from Microsoft.
