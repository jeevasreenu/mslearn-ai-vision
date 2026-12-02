# AI-103 — Phase 5: Vision → Image Editing / Inpainting (Hard Exam Practice)

> **Concept 3 of 7 in Phase 5:** Multimodal models ✔ → Image generation ✔ → **Image editing / inpainting** → Video generation → Image understanding → Video understanding → Vision Responsible AI  
> **Style:** Scenario-based, hard, distractors that look right. Answer first, then read the explanation.  
> **Source labels:**  
> ✅ = stated on a Microsoft Learn page / Foundry catalog entry / Microsoft blog I retrieved this session (or earlier in this study series).  
> 📎 = third-party, community, GitHub sample, or **non-Azure (OpenAI platform)** source. Useful, but not official Azure wording.  
> 🧠 = my own exam reasoning. Not a documented statement.  
> ⚠️ **Gap warning:** my retrieval of the Azure how-to's **"Call the image edit API"** section and of the REST reference's **"Image generations - Edit"** operation was **cut off**. I could confirm those sections *exist*, but I did **not** read Azure's own mask rules, size limits, or parameter lists for editing. Everything about *mask format* below comes from 📎 non-Azure sources. Verify against the Azure edit-API page before relying on it.

---

## 1. Core Concept

**Image editing** = change an **existing** image using a prompt (and sometimes a mask or reference images), instead of creating a new image from nothing.  
**Inpainting** = edit **only a selected region** of an image and keep the rest.

```text
GENERATION:   prompt ───────────────────────────────► NEW image
EDITING:      prompt + existing image ──────────────► changed image
INPAINTING:   prompt + existing image + MASK ───────► only the masked region changes
MULTI-REF:    prompt + several reference images ────► new/edited image using all of them
```

✅ Foundry catalog evidence:
- `gpt-image-1.5`: key capabilities include **text to image, image to image, inpainting, face preservation**, and "adding/removing one aspect of the image while retaining others". Input type **text, image**; Output type **image**.
- `gpt-image-1-mini`: "contains the same capabilities of GPT-image-1 **except for face preservation**" — still lists **image to image** and **inpainting**.
- `Flux.1-Kontext-pro`: "in-context **image editing**"; "change existing images based on an edit instruction"; character, style and object reference "without any finetuning"; successive edits "with minimal visual drift".

✅ The Learn image-generation how-to has separate sections **"Call the image generation API"** and **"Call the image edit API"**. The REST reference lists **"Image generations - Create"** and **"Image generations - Edit"** as separate operations.

🧠 **Core exam habit:** *Does the requirement say "new image" or "change this image"?* Then: *must the rest stay untouched?* Then: *is there a mask, instruction only, or reference images?*

---

## 2. Three Ways to Edit (memorize the differences)

| Approach | How you say what to change | Typical model | Best when |
|---|---|---|---|
| **Mask-based inpainting** | Supply image + **mask** + prompt for the masked area | GPT-image series (`gpt-image-1`, `1.5`, `1-mini`; catalog lists inpainting) | You know exactly which region changes (background swap, remove/replace an object) |
| **Instruction-based / in-context editing** | Image + **edit instruction**, no mask needed | `FLUX.1 Kontext [pro]` | Natural-language edits; keep a character/object consistent across edits |
| **Multi-reference editing** | Several **reference images** + prompt | `FLUX.2 [flex]` (up to **10**), `FLUX.2 [pro]` (up to **8**) — **API only, not playground** | Combine product/people/style references into one result |

🧠 GPT-image models also accept **text-only edit instructions** (cookbook examples below), so a mask is **optional**, not mandatory. The mask is for *region control*.

---

## 3. GPT-image Editing Details

### 3.1 Fidelity: `input_fidelity` and face/logo preservation

✅ `gpt-image-1.5` catalog: "supports **high input_fidelity**" and "face preservation".  
✅ Dec 2025 blog: GPT Image 1.5 delivers "stronger image preservation and editing capabilities, maintaining critical details like **facial likeness, lighting, composition, and color tone** across iterative changes", and "more consistent preservation of **branded logos** and key visuals".  
📎 OpenAI cookbook (archived; may reference outdated models/APIs): `input_fidelity` is available in the Image API and the Responses image generation tool; **`input_fidelity="high"` is especially useful when editing images with faces, logos, or any other details that require high fidelity**. Example edits: *item edit* (make the mug olive green), *remove item*, *add item*.  
📎 A community CLI sample exposes `--input-fidelity (low|high)`, `--quality (low|medium|high)`, `--background (auto|transparent|opaque)`, and `--size`.

🧠 If the stem says **preserve faces / logos / likeness**, look for `gpt-image-1.5` (or a model with face preservation) and **high input fidelity**. **`gpt-image-1-mini` explicitly lacks face preservation.**

### 3.2 Masks (⚠️ 📎 non-Azure sources — verify on the Azure edit-API page)

📎 A community CLI sample describes the edit as **input image + a PNG mask with an alpha channel**.  
📎 OpenAI developer-forum observations (user reports, not official):
- The **mask's alpha is transparent where the model should edit.**
- The mask acts as a transparency hint; the model **may not obey it pixel-precisely**, and users report **changes outside the masked area** in some cases.
- For `gpt-image-1.5`, one user reports `input_fidelity` seems **forced** and API settings may not be fully obeyed. **Treat this as an unverified report.**

🧠 **Practical exam-safe rule:** *Do not rely on the mask alone to guarantee that unmasked pixels are byte-for-byte unchanged.* If exact preservation of the untouched region is a requirement, **composite the edited region back onto the original** outside the app's model call (or validate with an automated preservation check).

### 3.3 Calling the API (Azure side)

✅ Auth: **API key** (`api-key` header) or **Microsoft Entra ID** (`Authorization: Bearer <token>`).  
✅ The edit operation is in the **data plane inference** API (`/openai/deployments/{deployment-id}/...?api-version=...`), so you call **your deployment**.  
📎 A GitHub sample (Azure OpenAI + `GPT-image-1`) shows the edit as a **multipart/form-data POST** with the **input image file**, a **prompt**, and parameters like **`n`** and **`size`**; the response is **base64**, which it **decodes and saves**; it authenticates with `DefaultAzureCredential` (Entra ID) after `az login`.  
✅ Learn: outputs for GPT-Image-2/1.5/1/Mini are **base64 only (no URL option)** — same as generation.  
✅ Fixed sizes for 1.5 / 1 / Mini (generation table): **1024×1024, 1024×1536, 1536×1024**. 🧠 Whether editing enforces the same list was **not retrieved** — plan to resize/crop to a supported size and re-composite.

### 3.4 Agent Service image tool (preview)

✅ Learn (Foundry Agent Service, **image generation tool — preview**): generates images from text prompts in conversations and multistep workflows. Requirements: the tool **requires the `gpt-image-1` model**; **approval to use gpt-image-1** (apply for access); **two deployments in the same Foundry project** — a compatible **orchestrator model** (for example `gpt-5`) and **`gpt-image-1`** in a supported region; **Foundry User** role to create/manage agent versions. The agent returns **base64-encoded** output to save to a file.  
🧠 The retrieved snippet describes **generation**; I did not confirm editing behavior for this tool.

---

## 4. FLUX Editing Details

✅ FLUX on Foundry: generate and edit from text prompts and reference images. Deploy via **global standard deployment**; auth with **Entra ID or API keys**; call the **BFL provider-specific API** or the **Image API**; **Cognitive Services Contributor** needed to deploy; multi-reference only via **API, not playground**.

| Model | Editing capability (from Learn / catalog) |
|---|---|
| **FLUX.1 Kontext [pro]** | In-context editing by **instruction**; character consistency; minimal drift across successive edits |
| **FLUX.2 [flex]** | Multi-reference editing, up to **10** references |
| **FLUX.2 [pro]** | Multi-reference editing, up to **8** references |
| **FLUX1.1 [pro]** | Fast text-to-image (**not** the editing model) |

---

## 5. The Older Mask-Generation Pattern (know it, don't default to it)

✅ A Nov 2024 Microsoft Foundry community blog ("Image editing using Azure OpenAI and Azure Machine Learning") describes: **(1) generate a mask** over the region to change (it lists **five ways**, including prompting **GPT-4o** to return polygon coordinates, and **SAM — Segment Anything Model**), then **(2) edit the masked area** using an inpainting model (the sample deploys **runwayml-stable-diffusion-inpainting** on **Azure Machine Learning**). It advises preparing the image as a **square** (the example is 720×720) and notes the GPT-4o response included extra text, so a **second prompt** was needed to get the coordinate array only.  
🧠 This is a **two-stage** pattern from the DALL·E 2 era. For current GPT-image edits, the model can also take **text-only edit instructions**. The exam may still test the idea that **mask generation** (finding the region) and **inpainting** (changing it) are **separate steps**.

---

## 6. Responsible AI for Editing (light touch; full concept comes last in Phase 5)

✅ Azure provides **input and output moderation across all image generation models** with content filtering and abuse monitoring (Sora 2 overview). ✅ April 2025 GPT-image-1 announcement lists a safety stack with **C2PA** and moderation.  
✅ Learn how-to has a **"Responsible AI and Image Generation"** section.  
🧠 **Editing raises extra risks** vs pure generation: altering photos of **real, identifiable people** (impersonation, deepfakes), changing evidence/documents, and removing watermarks or logos. A face-preserving model makes realistic edits **easier**, so consent, policy and provenance matter. Do not design around restrictions.

---

## 7. Source Conflicts and Cautions (read this)

1. **Edit-API specifics not retrieved:** Azure's mask requirements, edit sizes, quotas and parameter list were **cut off** in my retrieval. Mask rules here are 📎 only.
2. **Access/lifecycle conflict:** how-to table says GPT-Image-1.5 / 1 / Mini are **limited access preview**, while the catalog pages say **GA** and the Dec 2025 blog says GA with access requested. **Verify in your subscription.**
3. **Cookbook archived:** the OpenAI `input_fidelity` cookbook states it **may reference outdated models or APIs**.
4. **Agent tool says `gpt-image-1`:** while newer models appear in the how-to table, the Agent Service tool page says it **requires `gpt-image-1`**. Use the stem; don't assume newer models work with that tool.
5. **Preview API version:** the REST reference I retrieved is **2025-04-01-preview**; Microsoft notes a **newer preview inference API** exists. Check the current one.
6. **Community mask reports** (mask not pixel-precise; forced fidelity) are **user observations**, not documented behavior.

---

## 8. Exam Traps (read before the questions)

1. **Edit ≠ generate.** Changing an existing image uses the **edit** operation, not a fresh generation.
2. **Mask is optional, region control is its job.** Instruction-only edits exist.
3. **Mask ≠ guarantee.** Unmasked pixels may still shift (📎 reports). Composite back when exact preservation is required. 🧠
4. **`gpt-image-1-mini` lacks face preservation.** Cheapest ≠ right for faces.
5. **Base64 output.** Decode it; don't read a URL.
6. **Kontext is instruction/in-context editing; FLUX.1.1 [pro] is fast text-to-image.** Don't swap them.
7. **Multi-reference = FLUX.2 + API only.** [flex] 10, [pro] 8; not the playground.
8. **Vision chat models understand images; they don't edit them.** Output type is text.
9. **Agent Service image tool is preview** and needs gpt-image-1 + an orchestrator model in the **same project** + approval.
10. **A model in the catalog ≠ deployable** (region, access, lifecycle).
11. **Never design around restrictions.** Editing real people raises consent/deepfake risk. 🧠
12. **Mask creation ≠ inpainting.** Finding the region (SAM, GPT-4o) and changing it are two steps.

---

# Hard Practice Questions

> Try each question before reading the answer.

## Q1 — Generate vs edit

A retailer has an approved product photo. The only change needed is a **new background**; the product must stay exactly as shot. Which approach fits best?

A. Generate a new image from a text prompt with `gpt-image-1.5`  
B. Use the image **edit** operation with the original image, a mask over the background and a prompt describing the new background  
C. Send the photo to a vision-enabled chat model such as `gpt-4.1` and ask it to replace the background  
D. Use `FLUX1.1 [pro]`

**Answer: B**

- ✅ **B** Edit/inpainting changes a selected region of an existing image; catalog lists inpainting for GPT-image models.
- ❌ **A** Fresh generation won't preserve the exact product.
- ❌ **C** `gpt-4.1` outputs text (catalog: input text, image; output text).
- ❌ **D** FLUX1.1 [pro] is documented as fast text-to-image, not the editing model.

**Trap:** Generation when the requirement is "keep the existing product".

---

## Q2 — Decode

A developer's edit call succeeds, but the app throws an error reading `response.data[0].url`. What should it do?

A. Increase `n`  
B. Decode the base64 image data from the response and save/serve it, because these models return base64 only  
C. Switch to the playground  
D. Add an `api-key` header

**Answer: B**

✅ Learn table: GPT-Image-2/1.5/1/Mini output **only base64 (no URL option)**. 📎 The Azure GitHub edit sample decodes the base64 and saves it.

---

## Q3 — Which model preserves faces

A studio edits portraits and must preserve **facial likeness** across iterative changes. The team proposes `gpt-image-1-mini` to save cost. What should the architect do?

A. Approve it; all GPT-image models preserve faces  
B. Reject it for this requirement because the mini catalog entry lists "except for face preservation"; choose a model with face preservation such as `gpt-image-1.5`  
C. Reduce image size  
D. Use a text embedding model

**Answer: B**

✅ Mini: "except for face preservation". ✅ `gpt-image-1.5`: face preservation and high `input_fidelity`.

**Trap:** Cost-optimizing past a stated capability gap.

---

## Q4 — Logo preservation

A brand team edits product shots and the **logo must stay crisp** while only the surface color changes. Which choice best matches the sources?

A. Use `gpt-image-1.5` and set `input_fidelity` to high, and validate the logo area after the edit  
B. Use the lowest `quality` setting  
C. Use a vision chat model  
D. Use `gpt-image-1-mini` because it is the cheapest

**Answer: A**

- ✅ Dec 2025 blog: more consistent preservation of branded logos. ✅ catalog: high `input_fidelity`.
- 📎 Cookbook: high input fidelity is especially useful for faces and logos.
- 🧠 "Validate" because preservation isn't guaranteed.
- ❌ **D** Mini lacks face preservation and is the cost choice, not the fidelity choice.

---

## Q5 — No mask available

A support tool lets users type "make the mug olive green" on a photo, with no mask drawn. Which statement is correct?

A. This is impossible; every edit requires a mask  
B. Instruction-only edits are supported: GPT-image edits can run from a text instruction (📎 cookbook), and FLUX.1 Kontext [pro] is documented for instruction-based in-context editing  
C. Only FLUX1.1 [pro] can do this  
D. It requires a speech model

**Answer: B**

✅ Kontext catalog: "Change existing images based on an edit instruction." 📎 Cookbook example: "Make the mug olive green".

**Trap:** Assuming inpainting requires a mask.

---

## Q6 — Mask area (⚠️ 📎)

A developer paints a **black-and-white JPEG mask**, but the edit ignores the intended region. According to the non-Azure sources I retrieved, what is the most likely fix?

A. Provide the mask as a **PNG with an alpha channel**, with the area to be edited transparent  
B. Increase temperature  
C. Convert the mask to audio  
D. Remove the prompt

**Answer: A**

📎 A community CLI sample takes "a PNG mask with alpha channel"; 📎 an OpenAI forum post says the mask's alpha is transparent where the model should edit. **Not confirmed on an Azure page** — check the Azure edit-API reference before coding.

---

## Q7 — Unmasked pixels changed

After an edit, QA finds the model also altered pixels **outside** the mask. Exact preservation of the rest of the image is required. What is the best response?

A. Ignore it; masks are exact  
B. Composite only the edited region back onto the original image using the mask (or reject results that fail an automated preservation check), instead of relying on the model to leave pixels untouched  
C. Use a larger prompt  
D. Switch to `FLUX1.1 [pro]`

**Answer: B**

📎 Community reports of masks not constraining edits. 🧠 Deterministic compositing is the dependable control.

**Trap:** Treating a probabilistic generative edit as a pixel-exact tool.

---

## Q8 — Multi-reference limit

A team must combine **9 reference images** into one edited scene using FLUX. Which is correct?

A. `FLUX.2 [pro]` in the playground  
B. `FLUX.2 [flex]` through the **API**  
C. `FLUX.1 Kontext [pro]` in the playground  
D. `FLUX1.1 [pro]` through the API

**Answer: B**

✅ [flex] up to **10**, [pro] up to **8**; multi-reference through the **API, not the playground**.

---

## Q9 — Character consistency

A campaign needs the **same character** to stay consistent across several successive edits with minimal visual drift. Which model fits best?

A. `FLUX1.1 [pro]`  
B. `FLUX.1 Kontext [pro]`  
C. A vision-enabled chat model  
D. A text embedding model

**Answer: B**

✅ Kontext catalog: character consistency; successive edits with minimal drift.

---

## Q10 — Wrong tool

A developer sends a photo to a deployed `gpt-4.1` with "remove the person on the left". The model describes how it *would* do this in text. Why?

A. Quota is low  
B. `gpt-4.1` is a vision-enabled chat model whose Output type is text, not an image editing model  
C. The image is too large  
D. Missing `api-key`

**Answer: B**

✅ `gpt-4.1` catalog: Input text, image; Output text. (Same trap as Phase 5's first two concepts.)

---

## Q11 — Auth

A server app calls the Azure image edit endpoint. Security policy forbids shared keys. What should it use?

A. A shared `api-key` in code  
B. **Microsoft Entra ID** authentication (`Authorization: Bearer <token>`), for example via `DefaultAzureCredential`  
C. Anonymous access  
D. A query-string password

**Answer: B**

✅ Azure OpenAI supports API keys or Microsoft Entra ID. 📎 The Azure GitHub edit sample uses `DefaultAzureCredential`.

---

## Q12 — Agent tool requirements (select TWO)

You want an agent to generate images through the **Foundry Agent Service image generation tool**. Which TWO are required according to the Learn page?

A. A compatible **orchestrator model** (for example `gpt-5`) deployed in the same project  
B. A `gpt-image-1` deployment in the same project, with approval to use it  
C. A video generation deployment  
D. A text embedding deployment  
E. A speech resource

**Answer: A and B**

✅ The page requires both deployments in the same Foundry project and approval for `gpt-image-1`. The tool is labeled **preview**.

---

## Q13 — Mask generation vs inpainting

A pipeline first finds the **region of the sofa** in a room photo and then replaces it. Which description is correct?

A. One step; mask creation and inpainting are the same thing  
B. Two steps: first **mask generation** (for example using SAM, or prompting a vision model for polygon coordinates), then **inpainting** the masked region  
C. Image understanding only  
D. Video generation

**Answer: B**

✅ The Nov 2024 Microsoft community blog separates **mask generation** (five methods, including SAM and GPT-4o prompting) from **editing the masked area**.

**Trap:** Treating "find the area" and "change the area" as one operation.

---

## Q14 — Mask from a vision model

A developer prompts GPT-4o to return a polygon for the mask, and the response includes extra explanatory text, breaking the parser. According to the Microsoft community blog, what did the author do?

A. Ignored the text  
B. Used a **second prompt** to get the coordinate array only  
C. Switched to speech  
D. Deleted the polygon

**Answer: B**

✅ Blog: the response included text besides the polygon coordinates, so another prompt was needed to generate the numpy array only. 🧠 Production code should validate/parse structured output.

---

## Q15 — Prompt design for edits

For a single-object edit, which prompt is best?

A. "Make it better"  
B. "Change only the mug to olive green. Keep the desk, lighting and everything else unchanged."  
C. "Regenerate the whole scene in a different style"  
D. "Remove all objects"

**Answer: B**

📎 Cookbook examples show targeted single-item edits. 🧠 State the change **and** what to preserve.

---

## Q16 — Size planning

The source photo is **1920×1080**. The team uses `gpt-image-1.5`. Per the Learn table, generation sizes for 1.5 are 1024×1024, 1024×1536 and 1536×1024. What is the safest plan?

A. Send 1920×1080 and hope  
B. Resize/crop to a supported size for the model call, then resize and composite the result back at the original resolution, after confirming the edit endpoint's size limits on the Azure edit-API page  
C. Switch to a speech model  
D. Request a URL response format

**Answer: B**

✅ Fixed sizes for 1.5 (generation table). 🧠 Edit-specific size rules were **not retrieved**, so confirm them.

---

## Q17 — Availability conflict

A plan assumes `gpt-image-1.5` is GA for editing. The catalog says GA; the Learn how-to table says **limited access preview (apply)**. What is the best action?

A. Ignore the conflict  
B. Confirm access and status in your own subscription and region before committing  
C. Assume the catalog is wrong  
D. Switch to a retired model

**Answer: B**

✅ Catalog: GA. ✅ Dec 2025 blog: GA with access requested. ✅ How-to table: limited access preview.

---

## Q18 — Real people (Responsible AI)

A marketing manager wants to use image editing to place a **real public figure** into a product photo without that person's agreement. What is the best response?

A. Proceed; editing is not generation  
B. Decline or escalate: editing real identifiable people raises consent and deepfake risk; use consent, policy review, moderation and provenance controls rather than workarounds  
C. Lower the resolution so the face isn't recognizable  
D. Use a different model to avoid moderation

**Answer: B**

✅ Azure applies input/output moderation to image generation models. 🧠 Consent/impersonation risk is my reasoning, and options C/D are circumvention.

---

## Q19 — Matching

Match each requirement to the best fit.

| # | Requirement |
|---|---|
| 1 | Replace a masked background; preserve faces; cost isn't the priority |
| 2 | Edit by plain instruction with character consistency across edits |
| 3 | Combine up to 10 reference images (API) |
| 4 | Cheap edits, no faces involved |

Options: (a) `FLUX.2 [flex]` (b) `FLUX.1 Kontext [pro]` (c) `gpt-image-1.5` (d) `gpt-image-1-mini`

**Answer: 1→c, 2→b, 3→a, 4→d**

---

## Q20 — Ordering

Place a robust inpainting workflow in the best order.

1. Validate that the unmasked region is preserved and run safety/quality checks  
2. Create the **mask** for the region to change  
3. Call the **edit** operation with image, mask and a prompt that states the change and what to keep  
4. Decode the **base64** result  
5. Composite the edited region back onto the original if exact preservation is required 🧠

**Answer: 2 → 3 → 4 → 5 → 1**

---

## Q21 — Yes/No

| Statement | Answer |
|---|---|
| A vision-enabled chat model with Output type text can edit an image and return the new image. | **No** |
| GPT-image edit results are returned as base64, not URLs, per the Learn table. | **Yes** |
| A mask guarantees pixel-identical results outside the mask. | **No** (📎 reports; verify) |
| `gpt-image-1-mini` supports face preservation. | **No** |
| Multi-reference FLUX editing is available in the Foundry playground. | **No** (API only) |

---

## Q22 — Select TWO

Which TWO statements about `gpt-image-1-mini` editing are supported by the sources?

A. It lists image-to-image and inpainting among its capabilities  
B. It lacks face preservation  
C. It is the best choice when facial likeness must be preserved  
D. It outputs video  
E. It requires FLUX.2 [pro]

**Answer: A and B**

✅ Catalog: image to image, inpainting; "except for face preservation".

---

## Q23 — Case study

A real-estate company builds a staging app:

1. Users upload a room photo and draw the area to restyle (for example a sofa).
2. The rest of the room must remain exactly as photographed.
3. Occasionally a family portrait is on the wall; its faces must not be altered.
4. The company wants consistent safety moderation and a Microsoft-managed deployment.

Which design best fits?

A. A vision chat model for the edit and no checks  
B. A GPT-image edit workflow (`gpt-image-1.5` or another model with face preservation) using a user-drawn mask, high input fidelity, a deterministic composite of the edited region over the original, an automated preservation check on the unmasked area, and Azure's built-in input/output moderation  
C. `gpt-image-1-mini` with no verification  
D. `FLUX1.1 [pro]` for everything

**Answer: B**

- ✅ Catalog: inpainting, face preservation, high `input_fidelity`; moderation applies to image generation models.
- 🧠 Compositing and preservation checks address "must remain exactly as photographed".
- ❌ **A** Text output only. ❌ **C** Mini lacks face preservation, no verification. ❌ **D** Not the editing model.

**Trap:** Trusting the mask alone for the "exactly as photographed" requirement.

---

## Q24 — Evaluation

A team evaluates an inpainting feature using only "does the output look good" scores. Which addition best fits the requirement "the unedited region must remain unchanged"?

A. Fluency evaluators  
B. A **preservation check** comparing unmasked regions of input and output (for example pixel/perceptual difference), plus manual review of high-risk cases  
C. Embedding similarity of the prompt  
D. Latency only

**Answer: B**

🧠 Ties to the evaluation concept from Phase 4: pick a measure that matches the property you must guarantee.

---

## Q25 — Best next step

A prototype works on demo photos, but in production users report faces drifting and edits spilling outside the selected area. Which first step best matches this file?

A. Move straight to a larger model without testing  
B. Confirm the model has face preservation (`gpt-image-1.5`), use high input fidelity, state "keep everything else unchanged" in the prompt, composite the edited region back, and add a preservation check before release  
C. Remove the mask  
D. Raise `n`

**Answer: B**

✅ Catalog and Dec 2025 blog support preservation features; 📎 cookbook and community reports support high fidelity and mask limitations; 🧠 compositing and checks are the deterministic safeguards.

---

# Cheat Sheet

| If the requirement says... | Think... |
|---|---|
| change an **existing** image | **Edit** operation (not generation) |
| change only a **region** | **Inpainting** with a mask |
| mask format | 📎 PNG with alpha, transparent = edit area — **verify on Azure page** |
| no mask, plain instruction | Instruction-based editing (`FLUX.1 Kontext [pro]`; GPT-image text edits 📎) |
| preserve faces / likeness | `gpt-image-1.5` (+ high `input_fidelity`); **not** Mini |
| preserve logos | `gpt-image-1.5`, high fidelity, validate |
| cheap edits, no faces | `gpt-image-1-mini` |
| keep a character across edits | `FLUX.1 Kontext [pro]` |
| 8 / 10 references | `FLUX.2 [pro]` / `FLUX.2 [flex]` — **API only** |
| result format | **base64**; decode it |
| pixels outside the mask must be identical | Composite back + preservation check |
| find the area to edit | **Mask generation** (SAM, vision model), a separate step |
| agent generates images | Image tool (preview): gpt-image-1 + orchestrator in same project + approval |
| real identifiable people | Consent, moderation, provenance; no workarounds |
| auth | API key or **Entra ID** |

## Memory aid

> **E.D.I.T.S.**  
> **E**xisting image? use edit · **D**efine region (mask) or instruction · **I**nput fidelity & faces (1.5, not Mini) · **T**est preservation (composite + check) · **S**afety & consent

## One-line summary

> **Use the edit operation for existing images, choose mask-based or instruction-based editing to match the requirement, pick a face-preserving model when faces or logos matter, decode base64 output, and verify (or composite) the unedited region instead of trusting the mask.**

---

## Sources used

**Microsoft (✅):**
- Microsoft Learn: How to use image generation models from OpenAI (Foundry) — model table, base64-only note, edit API section exists *(content for the edit section not retrieved)*
- Microsoft Learn: Azure OpenAI image and audio REST API reference (2025-04-01-preview) — auth methods; "Image generations - Edit" operation listed *(operation body not retrieved)*
- Foundry catalog: `gpt-image-1.5`, `gpt-image-1-mini`, `Flux.1-Kontext-pro`
- Microsoft Foundry blog: Introducing OpenAI's GPT-image-1.5 in Microsoft Foundry (Dec 2025)
- Microsoft Learn: Deploy and use FLUX models in Microsoft Foundry
- Microsoft Learn: Image generation tool (preview) in Foundry Agent Service
- Microsoft Foundry blog (Nov 2024): Image editing using Azure OpenAI and Azure Machine Learning
- Microsoft Learn Training: Develop computer vision solutions with Microsoft Foundry
- Earlier in this series: Sora 2 overview (moderation statement); April 2025 GPT-image-1 announcement (C2PA, moderation)

**Third-party / non-Azure (📎):**
- GitHub: LazaUK/AIFoundry-GPT-image-1-Editing (Azure OpenAI edit sample, multipart request)
- GitHub: erikmalk/image-edit-demo (OpenAI API CLI; PNG mask with alpha, `input_fidelity`, `quality`, `background`)
- OpenAI cookbook: Generate images with high input fidelity (archived)
- OpenAI developer-forum threads on mask/transparency behavior (user reports)
- GitHub: Arturo-Quiroga-MSFT/GPT-IMAGE1-WPP-Demo (Azure AI Foundry demo notebooks for editing/inpainting)
