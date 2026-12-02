# AI-103 — Phase 5: Vision → Image Generation (Hard Exam Practice)

> **Concept 2 of 7 in Phase 5:** Multimodal models ✔ → **Image generation** → Image editing/inpainting → Video generation → Image understanding → Video understanding → Vision Responsible AI  
> **Style:** Scenario-based, hard, distractors that look right. Answer first, then read the explanation.  
> **Source labels:**  
> ✅ = stated on a Microsoft Learn / Microsoft Foundry catalog page / Microsoft blog I retrieved this session.  
> 📎 = third-party blog or non-Azure (OpenAI platform) page. Useful, but not official Azure wording.  
> 🧠 = my own exam reasoning. Not a documented statement.  
> ⚠️ Model names, access status and limits change quickly. The sources below **disagree in places** (see Section 8). Re-check the Foundry catalog entry before relying on any single number.

---

## 1. Core Concept

**Image generation** = a model creates **new images** from a text prompt and, optionally, input images.

✅ Learn: OpenAI image generation models "create images from user-provided text prompts and optional images." You can generate through the **image generation API** or the **Responses API**, or experiment in the **Foundry portal**.

### The mental model

```text
Text prompt  ─┐
              ├─►  image generation model  ──►  IMAGE (not text)
Input image(s)─┘      (deployed in Foundry)
```

🧠 Connect this to the last concept: a vision-enabled **chat** model (`gpt-4.1`, `gpt-4o`) is image **understanding** (text out). An **image generation** model is image **output**. Check the catalog **Output type** first.

✅ Catalog evidence: `gpt-image-1.5` and `gpt-image-1-mini` both list **Input type: text, image** and **Output type: image**.

---

## 2. Model Families You Must Tell Apart

### A. OpenAI GPT-image series in Foundry

✅ From the current Learn how-to table:

| Model | Availability (per how-to table) | Strengths (per how-to table) | Sizes |
|---|---|---|---|
| **GPT-Image-2.5-Sunburst** | Generally Available | Most capable for generation **and editing**; best when **editing precision** matters most | Custom WIDTHxHEIGHT (see rules below); above 2560×1440 is **experimental** |
| **GPT-Image-2.5-Flare** | Generally Available | **Fastest** model for high-quality, everyday generation | Custom WIDTHxHEIGHT; above 2560×1440 experimental |
| **GPT-Image-2** | Generally Available | Best for **high-resolution and 4K**, improved editing, broad aspect-ratio support | Arbitrary resolutions (see rules below) |
| **GPT-Image-1.5** | Limited access preview (apply) | Realism, instruction-following, multimodal context, improved speed/cost | **1024×1024, 1024×1536, 1536×1024** |
| **GPT-Image-1** | Limited access preview (apply) | Realism, instruction-following, multimodal context | 1024×1024, 1024×1536, 1536×1024 |
| **GPT-Image-1-Mini** | Limited access preview (apply) | **Fast prototyping, bulk generation, cost-sensitive** use | 1024×1024, 1024×1536, 1536×1024 |

✅ Same page: **text + image input; image output**. For GPT-Image-2, 1.5, 1 and Mini the page says images are returned **only in base64 (no URL option)**.

### Custom-size rules (Sunburst / Flare / GPT-Image-2)

✅ From the how-to page:
- Both edges must be **multiples of 16 px**.
- Aspect ratio between **1:3 and 3:1**.
- Neither edge exceeds **3,840 px**.
- Total pixels between **655,360 and 8,294,400** (4K).
- 🧠 The 2.5 rows add: resolutions above **2560×1440 are experimental**. For GPT-Image-2 the retrieved text states the arbitrary-resolution rules without that note.

🧠 Quick check formula for any size question: *multiples of 16? ratio ≤ 3:1? long edge ≤ 3840? pixels in range?* 1024×1024 = 1,048,576 ✓.

### B. Black Forest Labs FLUX models

✅ From the Foundry FLUX page:

| Model | Key capability |
|---|---|
| **FLUX.2 [flex]** | Text-to-image; multi-reference editing with **up to 10** reference images |
| **FLUX.2 [pro]** | Text-to-image; multi-reference editing with **up to 8** reference images |
| **FLUX.1 Kontext [pro]** | In-context generation and editing; **character consistency** |
| **FLUX1.1 [pro]** | **Fast** text-to-image |

✅ Details: deploy via **global standard deployment** (available in all regions per the page); authenticate with **Microsoft Entra ID or API keys**; you can call the **BFL provider-specific API** or the **Image API**; deploying needs **Cognitive Services Contributor** on the Foundry resource; multi-reference images work through the **API, not the playground**.

### C. DALL·E 3 (retired)

✅ Learn: `dall-e-3` **was retired on March 4, 2026**, is no longer available for new deployments, and **existing deployments are non-functional**. Use a `gpt-image-` series model.  
✅ Microsoft Q&A (moderator answer, Feb 2026): the policy "update to new default version" applies **within the same model family**. DALL·E 3 is retired, not upgraded, so there is **no automatic cross-model upgrade**. You must create a new deployment, update code (model name, request parameters, response handling), validate behavior, and switch traffic.

---

## 3. Generation Workflow in Foundry (what the Learn lab does)

✅ From the Microsoft Learn lab "Generate images with AI":
1. Create a Foundry project.
2. **Deploy** an image model from the catalog (the lab deploys `gpt-image-2`).
3. **Test in the playground**, starting with a prompt, then refine with **follow-up prompts**.
4. Note the **model deployment name** — the client app needs it.
5. Build a client app with the **OpenAI Python SDK** using the **Azure OpenAI endpoint**.

✅ The Learn module "Generate images with AI" covers: what image-generation models are, exploring them in the Foundry portal, and creating a client application that uses an image generation model.

---

## 4. Which API?

✅ The how-to page has separate sections **"Call the image generation API"** and **"Call the image edit API"**, and says generation is possible through the **Responses API** too.

| Need | Think |
|---|---|
| Create a brand-new image from a prompt | Image generation API |
| Change an existing image | Image **edit** API (next concept covers inpainting in depth) |
| Image generation as part of a conversation / agent flow | Responses API ✅ (Azure page mentions it) |
| Let the model decide when to generate during a conversation | 📎 OpenAI docs: the `image_generation` tool in the Responses API. Not Azure wording. |

---

## 5. Migration From DALL·E (high-risk for exams)

📎 (third-party dev blog; verify against Azure docs) A naive swap from `dall-e-3` to `gpt-image-1` breaks clients because:
- `response_format` is gone; images come back **base64** (`b64_json`), so code reading `data[0].url` gets nothing.
- The DALL·E `style` parameter (vivid/natural) is gone; put style in the prompt.
- `quality` values changed (standard/hd → low/medium/high/auto).

✅ The base64-only point is consistent with the Learn table. The other two are 📎 third-party only.

---

## 6. Related Services That Are NOT Image Generation

✅ The Learn path "Develop computer vision solutions with Microsoft Foundry" has separate modules: vision-enabled chat app, **Generate images with AI**, **Generate videos** (Sora 2), and **Analyze images with Content Understanding**.

🧠 If the requirement is "analyze, caption, extract metadata from existing images", that is **understanding**, not generation.

---

## 7. Responsible AI (light touch here, full concept comes last in Phase 5)

✅ The how-to page has a **"Responsible AI and Image Generation"** section.  
✅ The Sora 2 page says Azure provides **input and output moderation across all image generation models**, with content filtering and abuse monitoring.  
✅ The GPT-image-1 announcement says it is built with a safety stack including **C2PA** and input/output moderation.  
🧠 Prompt wording alone is not a safety control.

---

## 8. Source Conflicts and Cautions (read this)

1. **Availability of 1.5 / Mini:** The how-to table says GPT-Image-1.5 and GPT-Image-1-Mini are **limited access preview**. Their catalog pages say **Lifecycle: Generally available (GA)**, and the Dec 2025 blog says GPT Image 1.5 is GA with access requested. **Do not assume.** In an exam stem, use what the stem states.
2. **DALL·E 3 dates differ by source:** Learn says retired **March 4, 2026**; a Feb 2026 Q&A thread cited **18 Feb 2026** for that user's deployment version; third-party posts cite **May 12, 2026** for the **OpenAI API**. Memorize the outcome (retired, non-functional, migrate), not a date.
3. **gpt-image-1 on OpenAI vs Azure:** 📎 OpenAI's own API page states `gpt-image-1` was shut down on **October 23, 2026** on **OpenAI's platform**. The Azure how-to page still lists GPT-Image-1. Do not transfer an OpenAI-platform date to Azure without checking Azure's lifecycle page.
4. **Catalog "Type" quirk:** `gpt-image-1-mini` lists Type **"Text to image"** while its capabilities text includes image-to-image and inpainting. Read capabilities, not only the Type label.
5. **Not retrieved:** the how-to page's **quotas and limits**, **quality options** and prompt-writing guidance were cut off in my retrieval. I have not stated specifics for them.

---

## 9. Exam Traps (read before the questions)

1. **Understanding ≠ generating.** A vision chat model that outputs text cannot create images.
2. **Retired model.** A DALL·E 3 deployment is non-functional. There is no automatic upgrade to a gpt-image model.
3. **URL vs base64.** GPT-Image-2/1.5/1/Mini return base64 only. A client expecting a URL breaks.
4. **Fixed vs custom sizes.** 1.5, 1 and Mini use three fixed sizes. GPT-Image-2 and the 2.5 models accept custom sizes under the 16 px / 3:1 / 3,840 px / pixel-range rules.
5. **The "multiple of 16" trap.** 1366×768 fails (1366 ÷ 16 is not whole). 1360×768 passes.
6. **The "3:1" trap.** 3840×1080 is about 3.56:1 and fails the ratio rule even though each edge is ≤ 3,840.
7. **Cheapest ≠ every feature.** `gpt-image-1-mini` has the GPT-image-1 capabilities **except face preservation** (catalog).
8. **FLUX reference counts.** [flex] up to 10, [pro] up to 8, and only through the API.
9. **Deployment name.** The client calls your **deployment name**, not necessarily the catalog model name. 🧠
10. **Access gating.** A model can be listed but need an access application or regional availability.
11. **Safety is built in and configurable.** Input and output moderation applies to image generation models. Do not rely on prompt text alone.
12. **Preview/experimental labels.** Resolutions above 2560×1440 on the 2.5 rows are described as experimental.

---

# Hard Practice Questions

> Try each question before reading the answer.

## Q1 — Retired model

A production app generates images with a `dall-e-3` deployment. Calls have started failing. The deployment's upgrade policy is "Once a new default version is available". What should the team do?

A. Wait for Microsoft to automatically upgrade the deployment to a newer model family  
B. Create a new deployment of a gpt-image series model, update the code for the new model's request and response handling, validate output, then switch traffic  
C. Increase the deployment quota  
D. Switch to a vision-enabled chat model such as `gpt-4.1`

**Answer: B**

- ✅ **B** Learn: `dall-e-3` is retired and existing deployments are non-functional; use a gpt-image model. Q&A: no automatic cross-model upgrade; migration needs a new deployment, code updates, validation, traffic switch.
- ❌ **A** The upgrade policy only applies within the same model family.
- ❌ **C** Quota does not fix a retired model.
- ❌ **D** `gpt-4.1` outputs text (catalog).

**Trap:** Trusting the version-upgrade policy to cross model families.

---

## Q2 — The missing URL

After migrating, a web app that reads `response.data[0].url` now gets `None`. The prompt and size are valid. What is the most likely cause, and the best fix?

A. The prompt is too long; shorten it  
B. The gpt-image models return images only as base64 per the Learn table; decode the base64 and store or serve the image yourself  
C. The model must be redeployed in another region  
D. The playground is required to get URLs

**Answer: B**

✅ Learn: GPT-Image-2, 1.5, 1 and Mini output images only in base64 (no URL option). 📎 A dev blog describes the same break when migrating from DALL·E.

**Trap:** Assuming a URL output is universal.

---

## Q3 — Custom size

A marketing team needs a **2048×1152** hero banner. Which model choice is valid under the documented size rules?

A. `GPT-Image-1.5`  
B. `GPT-Image-1-Mini`  
C. `GPT-Image-2`  
D. `GPT-Image-1`

**Answer: C**

- ✅ **C** GPT-Image-2 supports arbitrary resolutions. 2048 = 16×128 and 1152 = 16×72, ratio 16:9 (under 3:1), long edge ≤ 3,840, 2,359,296 pixels (within 655,360 to 8,294,400).
- ❌ **A/B/D** Fixed sizes only: 1024×1024, 1024×1536, 1536×1024.

---

## Q4 — Invalid dimensions

A developer requests **1366×768** from a model that accepts custom sizes. The request is rejected. What is the best fix?

A. Use **1360×768**  
B. Use **1366×770**  
C. Increase temperature  
D. Switch to a URL response format

**Answer: A**

- ✅ **A** 1360 = 16×85 and 768 = 16×48; pixels 1,044,480 are within range.
- ❌ **B** 1366 is still not a multiple of 16 (and 770 is not either).
- ❌ **C/D** Unrelated to the size rule.

**Trap:** Missing the "multiple of 16" rule.

---

## Q5 — Ultra-wide banner

A designer asks for **3840×1080** to fill a wide display. Which statement is correct under the documented rules?

A. It is valid because neither edge exceeds 3,840 px  
B. It fails the aspect-ratio rule, because the ratio is about 3.56:1 and the limit is 3:1  
C. It fails because 3840 is not a multiple of 16  
D. It fails the minimum pixel count

**Answer: B**

- ✅ **B** 3840 ÷ 1080 ≈ 3.56 > 3.
- ❌ **C** 3840 = 16×240, so it is a multiple of 16.
- ❌ **D** 4,147,200 pixels is within range.

**Best fix:** 🧠 e.g. 3072×1024 (3:1, both edges multiples of 16, 3,145,728 pixels).

---

## Q6 — Strict GA + 4K

A regulated company requires **generally available models only** and needs **4K-class output**. Using the Learn how-to table, which model best fits?

A. GPT-Image-2  
B. GPT-Image-1-Mini  
C. GPT-Image-1  
D. A vision-enabled chat model

**Answer: A**

- ✅ **A** Table: GPT-Image-2 is Generally Available and best for high-resolution and 4K generation.
- ❌ **B/C** Table lists limited access preview and fixed sizes.
- ❌ **D** Understands images, outputs text.

**Note:** See Section 8: the sources disagree on 1.5/Mini status. If the stem gives a status, use it.

---

## Q7 — Bulk, cost-sensitive

A retailer must generate **thousands of low-risk catalog thumbnails** for fast prototyping, cost matters most, and **no human faces appear**. Which is the best fit?

A. GPT-Image-2.5-Sunburst  
B. GPT-Image-1-Mini  
C. FLUX.1 Kontext [pro]  
D. A text embedding model

**Answer: B**

- ✅ **B** Table strengths: fast prototyping, bulk generation, cost-sensitive. Catalog: cheaper; same capabilities as GPT-image-1 except face preservation (irrelevant here).
- ❌ **A** Most capable and precision-focused, not the cost choice.
- ❌ **C** Character consistency is not the requirement.

---

## Q8 — Faces matter

The same retailer now needs product images in which **a model's face must be preserved** across many variants, and the team wants to use `gpt-image-1-mini` to save cost. What should the architect say?

A. Mini is fine; face preservation is included  
B. Mini's catalog entry says it has the GPT-image-1 capabilities except face preservation; choose a model that supports face preservation, such as `gpt-image-1.5`  
C. Face preservation only works in the playground  
D. Lower the image size

**Answer: B**

✅ Catalog: `gpt-image-1-mini` "except for face preservation"; `gpt-image-1.5` lists face preservation and high `input_fidelity`.

**Trap:** Choosing the cheapest model without checking the excluded feature.

---

## Q9 — Editing precision vs speed

Match each need to the best model from the Learn how-to table.

| # | Need |
|---|---|
| 1 | Most precise edits matter above all else |
| 2 | Fast, high-quality everyday generation |
| 3 | 4K output and broad aspect ratios |
| 4 | Cost-sensitive bulk generation |

Options: (a) GPT-Image-2.5-Flare (b) GPT-Image-2 (c) GPT-Image-1-Mini (d) GPT-Image-2.5-Sunburst

**Answer: 1→d, 2→a, 3→b, 4→c**

---

## Q10 — Chat model confusion

A team deploys `gpt-4.1` and asks it for a new product illustration through Chat Completions. It returns only text. What is the correct conclusion?

A. The deployment is misconfigured  
B. `gpt-4.1` is a vision-enabled chat model with Output type **text**; use an image generation model for image output  
C. Images are only generated in the Responses API with `gpt-4.1`  
D. The prompt must include the word "photorealistic"

**Answer: B**

✅ `gpt-4.1` catalog: Input text, image; Output text. `gpt-image-1.5` catalog: Output image.

---

## Q11 — API choice

A support assistant must hold a conversation and **decide during the chat** whether to generate an image. Which approach fits?

A. Use only the image generation endpoint for every message  
B. Use the Responses API with an image-generation capability, instead of calling a standalone image endpoint on every turn  
C. Use an embedding model  
D. Use the image edit API for all turns

**Answer: B**

✅ The Azure how-to page says generation is possible through the Responses API. 📎 OpenAI's docs describe the `image_generation` tool letting the model decide when to generate. 🧠 The Azure-specific tool syntax was not retrieved, so verify before coding.

---

## Q12 — Existing image

A user uploads a product photo and wants the background replaced, keeping the product unchanged. Which API family does the Learn how-to page point you to for this kind of operation?

A. The image **edit** API  
B. A text-only chat completion  
C. Speech synthesis  
D. A search index

**Answer: A**

✅ The how-to page has a separate "Call the image edit API" section. The next concept covers editing/inpainting in depth.

**Trap:** Using plain generation when an existing image must be preserved. 🧠

---

## Q13 — FLUX selection

Select the best FLUX model for each need.

| # | Need |
|---|---|
| 1 | Keep the same **character** consistent across scenes (in-context generation/editing) |
| 2 | **Fast** text-to-image |
| 3 | Combine **10** reference images |
| 4 | Combine **8** reference images |

Options: (a) FLUX1.1 [pro] (b) FLUX.1 Kontext [pro] (c) FLUX.2 [flex] (d) FLUX.2 [pro]

**Answer: 1→b, 2→a, 3→c, 4→d** (4 could also be satisfied by (c), since flex supports up to 10; (d) is the documented "up to eight" model)

---

## Q14 — Deploying FLUX

A developer cannot deploy a FLUX model in the Foundry project. Which prerequisite from the Learn page is the most likely gap?

A. Cognitive Services Contributor role on the Foundry resource  
B. A vector index  
C. A speech resource  
D. A video generation quota

**Answer: A**

✅ Learn: you need the Cognitive Services Contributor role on the Foundry resource to deploy models. FLUX is available through global standard deployment in all regions.

---

## Q15 — Playground vs API

A team tests multi-reference editing with FLUX.2 [pro] in the **playground** and finds only one image can be used. What should they do?

A. Move to the API, because multi-reference support is through the API, not the playground  
B. Switch to FLUX1.1 [pro]  
C. Disable authentication  
D. Reduce the image size

**Answer: A**

✅ Learn: support for multiple reference images is available through the API, but not in the playground.

---

## Q16 — Deployment name

In the client app built from the Learn lab, which value should the code use to call the model you deployed?

A. The catalog description text  
B. The model **deployment name** you noted when deploying  
C. The subscription ID  
D. The playground URL

**Answer: B**

✅ The lab: "Note the model deployment name you use — you'll need this later!" 🧠 Using the deployment name as the `model` value is the standard pattern for Azure OpenAI calls.

---

## Q17 — Not generation

A team wants to **extract descriptive metadata and captions from thousands of existing product photos**. A colleague suggests `GPT-Image-2`. What is the best response?

A. Agree; image generation models caption images  
B. This is image analysis. Use image understanding such as a vision-enabled chat model or Content Understanding rather than an image generation model  
C. Use FLUX.2 [flex]  
D. Use DALL·E 3

**Answer: B**

✅ The Learn path separates "Generate images with AI" from "Analyze images with Content Understanding", and vision-enabled chat is the text-output path. DALL·E 3 is also retired.

**Trap:** Thinking "image model" covers all image tasks.

---

## Q18 — Migration details (select TWO)

A team migrates a legacy DALL·E client. Which TWO changes are most likely required, according to the sources?

A. Handle base64 image data instead of reading a hosted URL  
B. Remove or rework DALL·E-specific parameters such as `style` and re-tune the prompt 📎  
C. Move the app to a speech model  
D. Switch to a text embedding model  
E. Delete all content filtering

**Answers: A and B**

✅ A is supported by the Learn table (base64 only). 📎 B is from a third-party migration post; verify against Azure docs.

---

## Q19 — Safety

A product team plans to prevent harmful images **only** with the instruction "never generate harmful images" in their prompt. What should you recommend?

A. Nothing more is needed  
B. Use Azure's built-in input and output moderation and content filtering and configure them, rather than relying on prompt wording alone  
C. Remove moderation because it slows generation  
D. Use only a larger image size

**Answer: B**

✅ The Sora 2 overview says Azure provides input and output moderation across all image generation models. The GPT-image-1 announcement lists C2PA and input/output moderation in its safety stack.

---

## Q20 — Ordering

Order the steps in the Learn lab approach to building an image generation app.

1. Build a client app with the OpenAI SDK using the Azure OpenAI endpoint  
2. Deploy an image generation model from the catalog  
3. Create a Foundry project  
4. Test and refine prompts in the playground  
5. Note the model deployment name

**Answer: 3 → 2 → 4 → 5 → 1**

(🧠 Steps 4 and 5 are adjacent in the lab, so either order of those two is acceptable.)

---

## Q21 — Yes/No

| Statement | Answer |
|---|---|
| A vision-enabled chat model whose catalog Output type is text can create a new image. | **No** |
| GPT-Image-1.5, 1 and Mini use three fixed output sizes per the how-to table. | **Yes** |
| 1366×768 satisfies the multiple-of-16 rule. | **No** |
| `dall-e-3` deployments continue to work if the version upgrade policy is "latest default". | **No** |
| Multi-reference FLUX editing is available in the Foundry playground. | **No** (API only) |

---

## Q22 — Latest-model trap (select TWO)

A team says "the Learn lab uses `gpt-image-2`, so every project must use it." Which TWO statements are correct?

A. The lab deploys `gpt-image-2`, but other image models exist for other needs  
B. Model choice should follow requirements such as editing precision, speed, resolution, cost, face preservation and availability  
C. `gpt-image-2` is the only model that outputs images  
D. FLUX models cannot be used in Foundry  
E. Image generation models are chosen only by price

**Answers: A and B**

---

## Q23 — Availability conflict

A project plan assumes `gpt-image-1.5` is generally available because its **catalog page** says GA. The Learn how-to table says **limited access preview (apply for access)**. What is the best action?

A. Ignore the conflict  
B. Confirm access and status in your own subscription and region before committing, because the sources differ  
C. Assume the catalog is always wrong  
D. Switch to a retired model

**Answer: B**

✅ Catalog: Lifecycle GA. ✅ Dec 2025 blog: GA, with customers requesting access. ✅ How-to table: limited access preview. 🧠 Verify before committing.

---

## Q24 — Case study

A fashion retailer needs:

1. 4K-class lifestyle banners in a 16:9 ratio, GA models only.
2. Thousands of cheap, low-risk product thumbnails (no faces).
3. A consistent character appearing across a campaign's scenes.
4. Built-in moderation on all image output.

Which design best matches?

A. `gpt-4.1` for all four  
B. `GPT-Image-2` for (1), `gpt-image-1-mini` for (2), `FLUX.1 Kontext [pro]` for (3), and Azure input/output moderation on all generation endpoints for (4)  
C. DALL·E 3 for (1) to (3)  
D. A text embedding model for (1) to (4)

**Answer: B**

- ✅ **B** Each choice is mapped to the documented strength: 4K/GA, cost/bulk, character consistency, built-in moderation.
- ❌ **A** `gpt-4.1` outputs text.
- ❌ **C** DALL·E 3 is retired.
- ❌ **D** Embeddings do not generate images.

**Trap:** One model for everything.

---

## Q25 — Best next step

A team's image app works in testing, but in production the output must be **exactly 1920×1080** and the chosen model is `gpt-image-1.5`. Requests for that size fail. What is the best fix?

A. Increase retries  
B. Use a model that accepts custom sizes (such as GPT-Image-2 or a 2.5 model) with a valid size (1920 = 16×120, 1080 is not a multiple of 16, so adjust, for example to 1920×1088), or generate at a supported size and resize afterwards  
C. Ask the model to ignore the size rule  
D. Switch to a URL response format

**Answer: B**

- ✅ `gpt-image-1.5` supports 1024×1024, 1024×1536, 1536×1024 only. 1080 ÷ 16 = 67.5, so even custom-size models need a multiple-of-16 value such as 1088. 🧠 Resizing or cropping afterwards is a valid alternative.
- ❌ **A/C/D** Do not change the size rules.

**Trap:** The famous 1080 problem. Full HD height is not a multiple of 16.

---

# Cheat Sheet

| If the requirement says... | Think... |
|---|---|
| create an **image** from text | Image generation model (GPT-image series, FLUX) |
| text in, **text** out, image understood | Vision-enabled chat, not generation |
| `dall-e-3` | Retired; migrate to a gpt-image model |
| client needs a **URL** | GPT-Image-2/1.5/1/Mini return base64 only; host it yourself |
| fixed 1024 sizes only | GPT-Image-1.5 / 1 / Mini |
| custom size / 4K | GPT-Image-2 or 2.5 rows; multiple of 16, ≤ 3:1, ≤ 3,840 px, 655,360 to 8,294,400 pixels |
| most precise edits | GPT-Image-2.5-Sunburst |
| fastest everyday quality | GPT-Image-2.5-Flare |
| cheap bulk, no faces | GPT-Image-1-Mini |
| preserve faces | GPT-Image-1.5 (Mini lacks face preservation) |
| 10 references | FLUX.2 [flex] (API only) |
| 8 references | FLUX.2 [pro] (API only) |
| character consistency | FLUX.1 Kontext [pro] |
| fast text-to-image | FLUX1.1 [pro] |
| deploy FLUX fails | Cognitive Services Contributor role |
| metadata/captions from existing images | Image understanding, not generation |
| safety | Built-in input/output moderation; not prompt wording alone |

## Memory aid

> **S.I.Z.E.D.**  
> **S**ource of output (image, not text) · **I**nput images allowed? · **Z**ize rules (16 px, 3:1, 3,840 px) · **E**dit vs generate API · **D**eployment (name, access, status, retired models)

## One-line summary

> **Match the model to the requirement (editing precision, speed, resolution, cost, faces, references), respect the size rules, expect base64 output, check availability, and never treat a retired DALL·E deployment as upgradable.**

---

## Sources used (retrieved this session)

- Microsoft Learn: How to use image generation models from OpenAI (Foundry): model table, size rules, base64-only note, DALL·E 3 retirement, Responses API mention
- Microsoft Foundry catalog entries: `gpt-image-1.5`, `gpt-image-1-mini`
- Microsoft Foundry blog: Introducing OpenAI's GPT-image-1.5 in Microsoft Foundry (Dec 2025)
- Microsoft Azure blog: GPT-image-1 (April 2025): safety stack, C2PA
- Microsoft Learn: Deploy and use FLUX models in Microsoft Foundry
- Microsoft Learn: Sora 2 video generation overview (moderation statement)
- Microsoft Learning lab: Generate images with AI (and the mslearn-ai-vision exercises index)
- Microsoft Learn Training: Develop computer vision solutions with Microsoft Foundry; Get started with computer vision in Azure
- Microsoft Q&A: DALL·E 3 model retirement and its upgrade (moderator answer)
- 📎 DEV Community migration post; OpenAI API image generation guide (non-Azure); third-party migration blogs
