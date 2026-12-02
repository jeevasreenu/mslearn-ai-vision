# AI-103: Tracing / Observability (Hard Exam-Style Set)

> Scenario-based questions with close distractors, "select TWO", Yes/No, matching and ordering formats.
> Focus: **the three observability capabilities, what a trace captures, server-side vs client-side tracing, Application Insights and OpenTelemetry, required roles, privacy and content recording, framework integrations, custom spans, trace-based debugging, and how tracing feeds evaluation and monitoring.**
> Facts below come from sources retrieved in this session (listed at the end). Items marked *(secondary)* come from blogs or third-party guides, and items marked *(my reasoning)* are not quoted from Microsoft.
> Related sets: *Agent Evaluation / Monitoring* (evaluators, dashboard, continuous evaluation), *Model/App Evaluation*, *Guardrails*, *Prompt Injection*.
> Several tracing features are **preview**, and Learn pages disagree slightly on GA status. See the status note below.

## Status Note (read first)

| Item | What the retrieved pages say |
|---|---|
| Tracing for **prompt** and **hosted** agents | **Generally available** on every page |
| Tracing for **workflow** agents | **Preview** on every page |
| Tracing for **external** agents | **Conflict:** the *Set up tracing* page says GA, while the *Agent tracing overview* and *framework tracing* pages say preview |
| **Client-side tracing** article | Marked **preview** |
| **Framework tracing** integrations (Agent Framework, Semantic Kernel, LangChain, LangGraph, OpenAI Agents SDK) | Marked **preview** |

If a question names "external agents", check which Learn page your exam version follows.

## Core Facts You Must Know First

| Fact | Why it matters in questions |
|---|---|
| Foundry **observability** has **three core capabilities**: **Evaluation**, **Monitoring**, **Tracing**. Tracing captures the **execution flow**: **LLM calls, tool invocations, agent decisions and inter-service dependencies** | Capability-matching scenarios |
| A Foundry trace captures **inputs, outputs, tool usage, retries, latencies and costs** for an agent run, shown **in the order invoked**, with **nesting** (an agent calls a tool, which calls another process) | "Where did the error enter?" scenarios |
| Foundry uses **OpenTelemetry (OTel) semantic conventions** and stores trace data in **Azure Monitor Application Insights** | Standard and storage scenarios |
| **Server-side tracing** is the recommended start. It turns on **automatically after you connect an Application Insights resource** to the project. **No code changes**, traces appear **within minutes**, works for **any agent hosted in Foundry** | "Simplest fix" scenarios |
| **Client-side tracing** (preview) is a **second step** that extends visibility into **your own application code**: spans for model calls, tool invocations and custom logic | Client-vs-server scenarios |
| Client-side traces can be exported to **Azure Monitor Application Insights**, the **console**, or **any OTLP-compatible backend** (for example Datadog, Grafana Tempo, Jaeger, Honeycomb) | Backend-choice scenarios |
| Portal path to connect: **Build > Agents > Traces > Connect** (with the **New Foundry** toggle on). Create a new Application Insights resource or connect an existing one | Setup scenarios |
| **Tracing is off by default.** It starts when a project is **connected to Application Insights**. A **Foundry Account Owner or Foundry Owner** enables it. Then trace data is collected for **all agents in the project** | Default-state scenarios |
| **Disable tracing** by **disconnecting or removing the Application Insights resource** | Off-switch scenarios |
| To **view traces** you need access to the Foundry project and **Log Analytics Reader** on the connected Application Insights resource. If the underlying Log Analytics tables are **protected**, also **Privileged Monitoring Data Reader**. The data-handling page also lists **Monitoring Reader** or **Reader** (at a suitable scope) as ways to grant read access | RBAC scenarios |
| For **trace ingestion** by framework integrations you need **Contributor or higher on the Application Insights resource**. Client-side tracing needs **Contributor or higher on the Foundry project** | Write-side RBAC scenarios |
| Trace data is **Customer Data**: user inputs and prompts, model inputs and outputs, tool calls and intermediate steps, plus metadata (timestamps, latency, token usage, errors). It **may include personal data** | Privacy scenarios |
| Anyone with **Log Analytics Reader** in App Insights can see trace data, which **might contain personal data and customer content**. **Review what trace data is collected and who can view it** | Access-review scenarios |
| Trace storage may incur **Application Insights cost** based on **data volume and retention**. Tracing and evaluation results in App Insights are **billed as logs**. **AI-assisted evaluations** are priced per input and output token | Cost scenarios |
| **Five layers of AI observability** (Microsoft Azure Architecture blog): **technical, agent execution, safety/policy, quality, business**. Traditional APM covers **only layer 1** | "HTTP 200 but wrong action" scenarios |
| Evaluation must be **continuous**: signals at development, at every CI/CD commit and on **live production traffic**, using the **same evaluator definitions** | Observability-lifecycle scenarios |
| Evaluation can score **production traces**, existing datasets, test inputs or simulated conversations. **Traces to dataset** turns real traces into test data | Trace-to-eval scenarios |
| Framework tracing (preview): **Microsoft Agent Framework and Semantic Kernel** (automatic configuration), **LangChain and LangGraph** (via the **Microsoft OpenTelemetry distro**, `microsoft-opentelemetry` package), **OpenAI Agents SDK**, plus **OpenInference** instrumentation libraries. Python **3.10 or later** for the samples | Framework scenarios |
| Client-side requirements: **azure-ai-projects 2.0.0 or later** (Python 3.10+), **.NET 8.0+** with `Azure.AI.Projects`, **Node.js 20 LTS+** | Package scenarios |
| Client-side features: **content recording**, **trace context propagation (Python)**, **custom functions** (`@trace_function` in Python, `ActivitySource` in C#), **custom span attributes**, **env-variable control** | Custom-span scenarios |
| *(secondary)* **Content recording defaults to false** on SDK instrumentation paths. Flag for OpenAI SDK + `OpenAIInstrumentor`: **`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`**. Flag for Azure AI Agents SDK: **`AZURE_TRACING_GEN_AI_CONTENT_RECORDING_ENABLED`**. Server-side **portal thread logs are always captured** | Content-flag scenarios |
| *(secondary)* Message content attributes follow OTel GenAI conventions: `gen_ai.input.messages`, `gen_ai.output.messages`, `gen_ai.system_instructions`, `gen_ai.tool.definitions`, `gen_ai.tool.call.arguments`, `gen_ai.tool.call.result`, `gen_ai.evaluation.explanation` | Attribute-name scenarios |
| *(secondary)* Foundry **doesn't detect PII**. It moves the content of those attributes into a separate App Insights table, **`AppGenAIContent`**. **Protect the table** and grant **Privileged Monitoring Data Reader** to the few who need conversations. This **hides** content from others, it **does not mask or redact** | Sensitive-content scenarios |
| *(secondary)* Using a **project endpoint** for tracing needs **Microsoft Entra ID** configured. Without it, use the **Application Insights connection string** (Tracing > Manage data source > Connection string) | Auth-fallback scenarios |
| *(secondary, Microsoft azure-skills repo)* Trace analysis uses **Application Insights + KQL** with **GenAI OTel attribute mappings**: search conversations, **find by response ID**, conversation detail, failures, latency, eval correlation | Debugging-workflow scenarios |

## Observability vs the Three Capabilities

| Capability | Question it answers | Typical tool |
|---|---|---|
| **Tracing** | *What exactly did the agent do in this run?* | Traces tab, Application Insights, OTel spans |
| **Evaluation** | *How good were the outputs against criteria?* | Evaluators, datasets, red teaming |
| **Monitoring** | *How is it behaving over time in production?* | Monitoring dashboard, alerts, continuous evaluation |

---

## Q1. Pick the capability

A support lead asks: *"For ticket #4471, which tool did the agent call, with what arguments, and how long did each step take?"* Which observability capability answers this directly?

- A. Evaluation
- B. Monitoring dashboard only
- C. **Tracing**
- D. Red teaming

**Answer: C**

- **C is correct.** Tracing records the execution flow: LLM calls, tool invocations, arguments, latencies and decisions, in order, for a specific run.
- **A is wrong.** Evaluation scores output quality against criteria.
- **B is wrong.** The dashboard shows aggregate trends, not one run's steps.
- **D is wrong.** Red teaming probes adversarial behavior.

---

## Q2. Healthy but wrong

A refund agent returns HTTP 200 with normal latency and no exceptions, but it called the refund tool with $5,000 instead of $500. Which statement is **most accurate**?

- A. The agent is healthy because every technical metric is green
- B. Traditional APM covers only the **technical** layer. **Traces** expose the **agent execution** layer (which tool, which arguments), and evaluation and policy checks cover the quality, safety and business layers
- C. Increase the request timeout
- D. Lower temperature to zero

**Answer: B**

- **B is correct.** The Microsoft architecture blog frames five layers (technical, agent execution, safety/policy, quality, business) and says APM covers only the first.
- **A is wrong.** HTTP 200 says nothing about whether the action was correct.
- **C is wrong.** There is no timeout problem.
- **D is wrong.** Lower temperature doesn't guarantee correct tool arguments *(my reasoning)*.

---

## Q3. "No traces appear"

A team deployed a **prompt agent** in Foundry and sees nothing in the Traces tab. They never connected a monitoring resource. What is the **simplest** fix?

- A. Add OpenTelemetry code to every agent call
- B. **Connect an Application Insights resource** to the project. Server-side tracing turns on automatically with **no code changes**
- C. Fine-tune the model
- D. Request more quota

**Answer: B**

- **B is correct.** Server-side tracing works for any agent hosted in Foundry once Application Insights is connected, and traces usually appear within minutes.
- **A is wrong.** Client-side instrumentation is an optional second step.
- **C and D are wrong.** Unrelated.

---

## Q4. When client-side tracing adds value

A prompt agent is traced server-side. The app **calls a pricing API and applies business rules before and after** the agent call, and the team can't see those steps in the trace. What should they do?

- A. Nothing. Server-side tracing covers all application code
- B. Add **client-side tracing** (OpenTelemetry instrumentation) so spans for **your own application logic** appear alongside the agent's
- C. Disable Application Insights
- D. Switch to a hosted agent

**Answer: B**

- **B is correct.** Server-side tracing shows the agent's behavior. Client-side tracing extends visibility into your own code.
- **A is wrong.** Server-side tracing doesn't see your surrounding code.
- **C and D are wrong.** Unrelated.

---

## Q5. Default state (select TWO)

Which **TWO** statements about enabling tracing are correct?

- A. Tracing is **off by default**. No trace data is collected until a project is **connected to Application Insights**
- B. Once enabled, trace data is collected for **all agents in the project**
- C. Tracing is on by default for every new project
- D. Tracing can be enabled per single agent only
- E. Disabling requires deleting the Foundry project

**Answer: A and B**

- **C is wrong.** It's off by default so customers control when collection starts.
- **D is wrong.** Collection applies to all agents in the project.
- **E is wrong.** You disable it by **disconnecting or removing the Application Insights resource**.

---

## Q6. Roles to read traces (select TWO)

An engineer can open the Foundry project but **can't see trace data**. The underlying Log Analytics tables are **protected**. Which **TWO** assignments are needed?

- A. **Log Analytics Reader** (or an equivalent read role such as Monitoring Reader or Reader) on the connected Application Insights or Log Analytics resource
- B. **Privileged Monitoring Data Reader**, because the tables are protected
- C. Billing Reader
- D. Global Administrator only
- E. Storage Blob Data Owner

**Answer: A and B**

- **C, D and E are wrong.** They don't grant telemetry read access, and Global Administrator is excessive.

> Version note: the setup page names **Log Analytics Reader** as the required role. The data-handling page also lists **Monitoring Reader** and **Reader** as read-access options. Know **Log Analytics Reader** first.

---

## Q7. Ingestion vs viewing

A framework integration (for example Agent Framework or LangGraph) must **write** traces into Application Insights, and a separate group only needs to **read** them. Which pairing matches the framework tracing article?

- A. Writers need **Contributor or higher on the Application Insights resource**. Viewers need **access to the connected resource** (and Log Analytics Reader for log-based queries)
- B. Writers need Reader. Viewers need Contributor
- C. Both need Global Administrator
- D. No roles are needed

**Answer: A**

- **A is correct.** The framework article lists Contributor or higher for ingestion and access to the connected resource for viewing.
- **B is wrong.** Reverses it.
- **C and D are wrong.** Not required.

---

## Q8. Who sees what?

A team connects Application Insights, and a developer with only **Log Analytics Reader** shows a stakeholder a trace containing a customer's full message. What is the **best conclusion**?

- A. Traces never contain customer content
- B. Tracing records **Customer Data** (user inputs, model outputs, tool calls). Project members with read access can see it, so **review what is collected and who can view it**, and restrict access (for example with protected tables)
- C. Only the Foundry Account Owner can ever see traces
- D. Traces are automatically anonymized

**Answer: B**

- **B is correct.** The data-handling page says the data might contain personal data and customer content and tells you to review collection and access.
- **A and D are wrong.** Contradict the page.
- **C is wrong.** Anyone with the right read role can see them.

---

## Q9. Content recording flags *(secondary source)*

Match each instrumentation path to its content-recording control.

| # | Path |
|---|---|
| 1 | OpenAI SDK instrumented with `OpenAIInstrumentor` |
| 2 | Azure AI Agents SDK with Azure SDK tracing |
| 3 | Foundry portal thread logs (server-side) |

Options: **(a)** `AZURE_TRACING_GEN_AI_CONTENT_RECORDING_ENABLED`, **(b)** `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`, **(c)** No flag. Always captured

**Answer:** 1-b, 2-a, 3-c

> Source: a third-party architecture guide. For the SDK flags, the default is **false**, meaning metadata (model name, token counts, latency, status) is captured without message content. Verify against the Learn "Enable content recording" section before relying on the exact variable names.

---

## Q10. Locking down content *(secondary source)*

A compliance team wants most engineers to debug with **spans, timings and errors** but **not** read customer prompts and model replies. Which statements match the described Foundry approach? (select TWO)

- A. Content attributes (such as `gen_ai.input.messages` and `gen_ai.tool.call.arguments`) are moved to a separate App Insights table (**`AppGenAIContent`**), which can be marked **Protected**
- B. Only people with **Privileged Monitoring Data Reader** can read that content, while others keep normal access to spans and timings
- C. Foundry automatically masks PII inside the content
- D. The only option is to disable tracing
- E. Protection redacts the text before it is stored

**Answer: A and B**

- **C and E are wrong.** The approach **hides** the whole content from people without access. It doesn't detect PII or redact it. If you need redaction, that's a separate step.
- **D is wrong.** You can keep debugging with spans and timings.

> This comes from a community article that describes dates (new data from September 30, 2026, and a temporary opt-out ending September 30, 2027). Verify those dates on Learn before citing them.

---

## Q11. Backend choice

A company already uses **Grafana Tempo** and wants Foundry agent spans there, in addition to Foundry's Traces view. What does the client-side tracing article say?

- A. Only Application Insights is supported
- B. Client-side OpenTelemetry instrumentation can export to **Azure Monitor Application Insights, the console, or any OTLP-compatible backend** such as Grafana Tempo, Datadog, Jaeger or Honeycomb
- C. Only the console is supported
- D. Exports require rewriting the agent in C#

**Answer: B**

- **B is correct.** OTLP compatibility is a documented option.
- **A and C are wrong.** Contradict the list of destinations.
- **D is wrong.** Python, C# and JavaScript/TypeScript are listed.

---

## Q12. Framework integrations

Match the framework to its tracing path.

| # | Framework |
|---|---|
| 1 | Microsoft Agent Framework / Semantic Kernel |
| 2 | LangChain / LangGraph |
| 3 | OpenAI Agents SDK |

Options: **(a)** Microsoft OpenTelemetry distro (`microsoft-opentelemetry` package), **(b)** Instrument with OpenTelemetry for the OpenAI Agents SDK, **(c)** Automatic tracing configuration

**Answer:** 1-c, 2-a, 3-b

> The framework article is marked **preview**. It also lists **OpenInference** instrumentation libraries as another route.

---

## Q13. Custom logic

A Python team wants a **span** around their own `apply_discount()` function and a custom attribute `customer_tier`. A C# team wants the same. What does the client-side article describe?

- A. Python: use the **`@trace_function` decorator**. C#: create spans manually with **`ActivitySource`**. Custom attributes can be added to spans in both
- B. Custom functions can't be traced
- C. Only the console exporter supports custom attributes
- D. Python needs a separate agent resource

**Answer: A**

- **A is correct.** Both patterns appear in the article, and custom attributes are a documented feature.
- **B, C and D are wrong.** Contradict the article.

---

## Q14. Distributed traces

An app calls a Foundry agent and then a downstream microservice, and the team wants **one connected trace** across both. Which client-side feature targets this?

- A. Content recording
- B. **Trace context propagation** (Python)
- C. Disabling automatic instrumentation
- D. Console export

**Answer: B**

- **B is correct.** The article lists trace context propagation for distributed tracing. It also mentions controlling baggage propagation.
- **A is wrong.** Controls whether message content is captured.
- **C is wrong.** Opposite goal.
- **D is wrong.** Output destination only.

> The one-line explanation of propagation (carrying trace identifiers across service calls so spans join one trace) is standard OpenTelemetry knowledge *(my reasoning)*, not a quote from the retrieved snippet.

---

## Q15. Debugging by identifier *(secondary source)*

A user reports a wrong answer and gives you a **response ID**. According to Microsoft's open-source trace-analysis guidance, how do you find the run?

- A. Search the model deployment's billing logs
- B. Query **Application Insights with KQL** using the **GenAI OpenTelemetry attribute mappings**, searching by **response ID** (or conversation ID), then inspect the **span tree**
- C. Retrain the model
- D. Ask the user to resend the question

**Answer: B**

- **B is correct.** The trace skill describes KQL workflows for searching conversations, finding by response ID, conversation detail, failures and latency.
- **A, C and D are wrong.** Not the documented workflow.

> *(secondary)* This is a Microsoft GitHub skill document, not a Learn page.

---

## Q16. From traces to evaluation

A team wants to **grade real production behavior automatically** without opening each trace by hand. Which statement fits Microsoft's guidance?

- A. Traces are only for humans and can't feed evaluation
- B. Evaluation can score **production traces**, and the same evaluator definitions should be used in development, CI/CD and production so results are comparable. **Traces to dataset** can also turn real traces into reusable test data
- C. Evaluation can only use synthetic data
- D. Monitoring replaces evaluation

**Answer: B**

- **B is correct.** The observability overview lists evaluating production traces as an evaluation input, and the monitoring blog stresses continuous evaluation with the same evaluator definitions.
- **A is wrong.** Structured traces are a natural input to evaluators.
- **C is wrong.** Multiple data sources are supported.
- **D is wrong.** Monitoring tracks behavior over time. Evaluation scores quality.

---

## Q17. Debugging value of span structure (select TWO)

An agent's final answer quotes a **wrong price**. Which **TWO** things does a trace help you determine?

- A. Whether a **tool returned stale or wrong data** versus the model misusing correct data
- B. Which **span** (model call, tool call, retrieval) is responsible for **latency or token cost** spikes
- C. The user's private intent that was never sent to the system
- D. Whether the model's weights were fine-tuned correctly
- E. The exact temperature the model "felt" like using

**Answer: A and B**

- **A and B are correct.** Traces give a causal call graph with per-span inputs, outputs, latency and tokens *(the cost-attribution framing is from a secondary blog)*.
- **C, D and E are wrong.** Not information a trace records.

---

## Q18. Cost surprise

After connecting Application Insights, a team's monitoring bill rises. Which statement is correct?

- A. Tracing is free in every case
- B. Trace data stored in Application Insights **may incur cost based on data volume and retention** and is **billed as logs**. AI-assisted evaluations are charged per input and output token
- C. Only evaluations cost money
- D. Costs depend only on the model deployment

**Answer: B**

- **B is correct.** Both the tracing overview and the Foundry observability product page say so.
- **A and C are wrong.** Contradict the pricing notes.
- **D is wrong.** Storage and evaluation costs are separate.

---

## Q19. Status trap

Which statement about **tracing status** is correct across the retrieved Learn pages?

- A. All tracing features, including client-side instrumentation and framework integrations, are GA
- B. Tracing is **GA for prompt and hosted agents**. **Workflow agents are preview**, and the **client-side tracing and framework integration articles are marked preview**
- C. Tracing is preview for every agent type
- D. Tracing is GA only for workflow agents

**Answer: B**

- **B is correct.** Matches the status note. External agents are described inconsistently (GA on one page, preview on two others), so avoid answering confidently for that agent type.
- **A is wrong.** Client-side and framework articles carry preview labels.
- **C is wrong.** Prompt and hosted agents are GA.
- **D is wrong.** Reversed.

---

## Q20. Authentication fallback *(secondary source)*

A developer wants to send client-side traces using the **project endpoint**, but their app doesn't use Microsoft Entra ID. What is the guide's workaround?

- A. Disable tracing
- B. Use the **Application Insights connection string** (Tracing > Manage data source > Connection string)
- C. Use a storage key
- D. Ask for Owner on the subscription

**Answer: B**

- **B is correct.** Per the third-party guide, a project endpoint requires Entra ID, so otherwise use the connection string directly.
- **A, C and D are wrong.** Not described.

---

## Q21. Yes / No statements

| # | Statement | Answer |
|---|---|---|
| 1 | Foundry stores traces in Azure Monitor Application Insights using OpenTelemetry semantic conventions | **Yes** |
| 2 | Server-side tracing requires code changes in every agent | **No** |
| 3 | Tracing is on by default in every new project | **No** |
| 4 | Disconnecting the Application Insights resource disables tracing | **Yes** |
| 5 | Traditional APM metrics alone can reveal a wrong tool argument | **No** |
| 6 | Client-side traces can go to any OTLP-compatible backend | **Yes** |
| 7 | Anyone with Log Analytics Reader may be able to see customer content in traces | **Yes** |

**Why:** 1. That is the storage and format. 2. Connect Application Insights. 3. It's off until connected. 4. Documented off-switch. 5. APM covers only the technical layer. 6. Datadog, Grafana Tempo, Jaeger and Honeycomb are listed. 7. The data-handling page warns about personal data and customer content.

---

## Q22. Ordering: setting up tracing and investigating a bad answer

Order the steps.

1. **Connect Application Insights** to the Foundry project (Build > Agents > Traces > Connect)
2. Grant read access (**Log Analytics Reader**, plus **Privileged Monitoring Data Reader** if tables are protected)
3. Run the agent and open the **Traces** view to see spans for model calls, tool calls and latencies
4. If your own code matters, add **client-side instrumentation** (custom spans and attributes)
5. Locate the failing span, turn the case into a **test dataset** or evaluation, and **re-evaluate** after the fix

**Answer: 1 -> 2 -> 3 -> 4 -> 5**

---

## Rapid-Fire Cheat Sheet

| If you see... | Think... |
|---|---|
| Three capabilities | Evaluation, Monitoring, Tracing |
| "What exactly did the agent do?" | Tracing |
| What a trace records | LLM calls, tool calls, decisions, retries, latencies, costs, in order, nested |
| Standard and storage | OpenTelemetry semantic conventions, Application Insights |
| No traces, no code changes wanted | Connect Application Insights (server-side) |
| Need your own code in the trace | Client-side tracing (preview) |
| Export to Datadog, Grafana Tempo, Jaeger | Client-side OTLP export |
| Tracing off by default | On when App Insights is connected, for all agents in the project |
| Turn it off | Disconnect or remove the Application Insights resource |
| Who can enable | Foundry Account Owner or Foundry Owner |
| Read traces | Log Analytics Reader (+ Privileged Monitoring Data Reader if tables protected) |
| Write traces from frameworks | Contributor or higher on Application Insights |
| Customer content in traces | Customer Data, may include personal data, so control access |
| Content hidden from most people | Protected content table (secondary), not redaction |
| Python custom span | `@trace_function` |
| C# custom span | `ActivitySource` |
| Cross-service trace | Trace context propagation |
| LangChain / LangGraph | Microsoft OpenTelemetry distro |
| HTTP 200 but wrong action | Layers 2 to 5 need traces + evaluation, not APM |
| Grade production behavior | Evaluate production traces, same evaluators across environments |
| GA status | Prompt and hosted GA, workflow preview, client-side and frameworks preview, external conflicting |

## Memory Aid

```text
OBSERVABILITY = EVALUATE (how good?) + TRACE (what happened?) + MONITOR (how is it over time?)

TRACE ANATOMY : run -> spans (model call, tool call, retrieval, custom) -> inputs / outputs / latency / tokens / errors, nested in order
STORAGE       : Application Insights  +  OpenTelemetry (OTel) semantic conventions

TWO STEPS     : 1) SERVER-SIDE  = connect App Insights, no code, any Foundry-hosted agent, minutes
                2) CLIENT-SIDE  = OTel in YOUR code (preview), export to App Insights / console / any OTLP backend

ACCESS        : read = Log Analytics Reader (+ Privileged Monitoring Data Reader if protected)
                write (frameworks) = Contributor+ on App Insights
PRIVACY       : traces hold Customer Data. Off by default. Disconnect App Insights to stop. Restrict who reads content.
FIVE LAYERS   : technical | agent execution | safety/policy | quality | business   (APM sees only the first)
```

## Sources Used (retrieved this session)

- Microsoft Learn: Set up tracing in Microsoft Foundry (server-side vs client-side, connect Application Insights, roles, GA and preview status)
- Microsoft Learn: Add client-side tracing to Foundry agents (preview) (OTLP backends, prerequisites, content recording, trace context propagation, custom functions, custom attributes)
- Microsoft Learn: Agent tracing overview (what a trace captures, nesting, OpenTelemetry, cost note, GA and preview status)
- Microsoft Learn: Observability in generative AI (three capabilities, evaluation inputs including production traces)
- Microsoft Learn: Configure tracing for AI agent frameworks (preview) (Agent Framework, Semantic Kernel, LangChain, LangGraph, OpenAI Agents SDK, roles for ingestion, Python 3.10+)
- Microsoft Learn: Tracing and data handling (Customer Data captured, off by default, who enables, Log Analytics Reader and other read roles, disabling)
- Microsoft Azure product page: Observability in Foundry Control Plane (end-to-end tracing across single and multi-agent systems, billing as logs)
- Microsoft Azure Architecture Blog (Sep 2026): Microsoft Foundry Observability (five layers, refund scenario)
- Microsoft Foundry Blog (May 2026): Monitoring & Observability in Microsoft Foundry (continuous evaluation with the same evaluator definitions)
- *(secondary)* Azure architecture guidance site (calinl.github.io): content recording flags and defaults, project endpoint vs connection string
- *(secondary)* C# Corner article: sensitive content attributes and the AppGenAIContent table, with its dates
- *(secondary)* DEV Community posts: span-tree benefits (causal call graph, cost attribution, regression detection), and the observation that Learn pages still attach preview labels to individual pieces
- *(secondary, Microsoft GitHub repo)* azure-skills trace skill: KQL trace analysis, response ID and conversation ID search
- *(my reasoning)*: the scenario construction throughout, the explanation of trace context propagation in Q14, and the temperature remarks in Q2. These are not quoted from Microsoft.
