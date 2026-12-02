# AI-103 — Phase 5: Vision → Video Generation (Hard Exam Practice)

> **Concept 4 of 7 in Phase 5:** Multimodal models ✔ → Image generation ✔ → Image editing/inpainting ✔ → **Video generation** → Image understanding → Video understanding → Vision Responsible AI  
> **Style:** Scenario-based, hard, distractors that look right. Answer first, then read the explanation.  
> **Source labels:**  
> ✅ = stated on a Microsoft Learn page, Foundry catalog entry, Microsoft Q&A moderator answer, or Microsoft Learn lab/training module I retrieved this session.  
> 📎 = third-party, community, GitHub sample, or **non-Azure (OpenAI platform)** source. Useful, but **not** official Azure wording.  
> 🧠 = my own exam reasoning. Not a documented statement.  
> ⚠️ **Gap warning:** my retrieval of the Learn Sora 2 overview was cut off **before its "Limitations", "Best practices for prompts" and "Sora 2 API reference" sections**. I did **not** read Azure's own table of supported resolutions/durations or quotas. Those numbers below come from a Microsoft Q&A answer (durations) and 📎 community/OpenAI sources. Verify on the Azure page before relying on any number.

---

## 1. Core Concept

**Video generation** = a model creates a **video clip** (and, for Sora 2, **audio**) from a text prompt, an image, or an existing generated video.

```text
Text ──────────────────┐
Image ─────────────────┼──►  Sora 2 (deployed in Foundry)  ──►  VIDEO + AUDIO
Generated video (remix)┘      ASYNCHRONOUS JOB
```

✅ Foundry catalog — `sora-2`: **Type: Video generation**, **Lifecycle: Preview**, **Input type: text, image, video**, **Output type: video, audio**, version **2025-10-06**. "Unlike Sora, Sora-2 generates audio and includes the ability to edit generated videos."  
✅ Learn overview (preview): **Modalities: text → video, image → video, video (generated) → video.** **Audio generation supported in outputs.** **Remix** = make targeted adjustments to existing videos instead of regenerating from scratch. **Billing: per second.** Uses the **Azure OpenAI v1 API**, aligned with OpenAI's native Sora 2 schema.

🧠 **Memory link to earlier concepts:** a vision chat model *understands* images (text out). An image model *generates* images. **Sora 2 generates video (+ audio).** Always check the catalog **Output type**.

---

## 2. The Asynchronous Job Pattern (highest-value exam idea)

✅ Learn: "Video generation is an **asynchronous process**. You **create a job request** with your text prompt and video format specifications, and the model processes the request in the background. You **check the status** of the video generation job and, once it finishes, **retrieve the generated video through a download URL**."  
✅ Learn lab: generation "can take **1 to 5 minutes** depending on your settings"; the lab's app generates video from an image, **polls for completion status**, and **remixes** existing videos.

```text
1. CREATE job   (prompt + format specs)  ──► job/video id, status = queued/in progress
2. POLL status  (repeat with a delay)     ──► completed | failed
3. DOWNLOAD     (content URL / endpoint)  ──► MP4
```

📎 **Sora 2 REST shape on Azure** (community MVP blog, Feb 2026): endpoint `https://{resource}.openai.azure.com/openai/deployments/{deployment}/videos`; body uses **`model`** (deployment name), **`prompt`**, **`size`** (a combined string like `"1280x720"`), **`seconds`** (a **string**); status at **`/videos/{video_id}`**; content at **`/videos/{video_id}/content`**.  
📎 A LiteLLM doc shows the same loop (create → poll `completed`/`failed` → download bytes) with `seconds="8"`, `size="720x1280"`.  
📎 **Sora 1** on Azure (same blog) used different names: **`height`/`width`**, **`n_seconds`**, **`n_variants`**, status at **`/jobs/{id}`**, content at **`/video/generations/{generation_id}/content/video`**.

🧠 **Exam takeaway:** *never* design video generation as a single synchronous request/response. Design **create → poll → download**, with timeouts, retry/backoff and a failure path.

---

## 3. Deploying and Calling Sora 2

✅ Learn quickstart prerequisites: an **Azure subscription**; an **Azure OpenAI resource in a supported region**; **deploy a `sora` (Sora 2) model** to that resource.  
✅ **Keyless auth (recommended):** install **Azure CLI**; assign the **Cognitive Services User** role to your user account (Learn quickstart).  
✅ Microsoft Foundry *Forgebook* sample (REST): needs a **`sora-2` deployment**, identity with **Cognitive Services OpenAI User** (or equivalent data-plane access), **`DefaultAzureCredential`**, a **bearer token for the Azure OpenAI v1 API**, and **`ffmpeg`** to extract a frame. It warns the notebook can submit **three paid video jobs** — "Sora 2 generation consumes paid Azure OpenAI capacity."  
✅ Learn training module **"Generate videos with Microsoft Foundry"** (48 min, 7 units). Objectives: **deploy a video-generating model**, **test a video prompt in the playground**, **use the Azure OpenAI SDK to generate and remix videos in Python**. Unit order: Introduction → Deploy a video generating model → Generate video from a prompt → Generate video in Python → Exercise → Assessment → Summary.  
✅ Learn lab warning: "**Sora 2 might be unavailable for new deployments in some regions.** Check whether you can deploy the model … with your subscription and selected region."

---

## 4. Capabilities and Workflows

### 4.1 Text → video
Describe subject, action, camera, lighting. 📎 The Forgebook recipe: treat Sora 2 as an **iteration loop, not a one-shot prompt box** — baseline render first, decide what to anchor, then refine.

### 4.2 Image → video
Supply an image as a visual reference (lab: "using reference images for more control"). 📎 Forgebook: **extract a frame** from a baseline clip and reuse it as the **image reference** for a follow-up clip.

### 4.3 Remix (video → video)
✅ Learn lists the modality as **"video (generated) → video"** — i.e., remix of a **generated** video, with targeted edits.  
🧠 The **"(generated)"** qualifier is the documented wording. Do **not** assume you can remix arbitrary camera footage you upload.

### 4.4 Audio
✅ Audio is generated **in the output**. ✅ Catalog: synchronized audio, "supports most major languages".  
📎 Forgebook: add **ambient audio cues only after the visual works**, without changing the scene.

### 4.5 Longer videos
📎 A community GitHub sample (Azure OpenAI Sora-2) **chains segments** with crossfades to get longer videos. 🧠 This is a workaround pattern, not a platform feature claim.

---

## 5. Limits, Variants and Conflicts (read carefully)

| Topic | What the sources say | Label |
|---|---|---|
| **Durations in Azure preview** | Microsoft Q&A moderator (Nov 2025): fixed **4, 8, 12 seconds** are **intentional** preview limits; no extended/custom durations yet; preview has **limited quota** and restricted features | ✅ |
| **Resolution in Azure preview** | Community MVP blog (Feb 2026): Sora 2 is "**720p only** in public preview" | 📎 |
| **Different claim** | A GitHub sample shows default **1280×720**, "max: **1920×1080**", seconds **4\|8\|12** | 📎 |
| **OpenAI platform** | Cookbook (archived, Mar 2026): `sora-2` → 720×1280 / 1280×720; **`sora-2-pro`** adds 1024×1792 / 1792×1024 / 1080×1920 / 1920×1080; seconds **"4","8","12","16","20"**; up to **two characters**; extension and edit endpoints | 📎 (non-Azure) |
| **Variants on Azure** | The Foundry catalog entry I retrieved is **`sora-2`** only. I did **not** retrieve a Foundry `sora-2-pro` entry | 🧠 |

🧠 **Rule:** *OpenAI-platform parameters (20 s, 1080p, characters, extensions, sora-2-pro) are not automatically available on an Azure deployment.* Use the stem; otherwise use Azure's documented limits.

---

## 6. Content Restrictions and Responsible AI (light touch; full concept is last in Phase 5)

✅ Learn lab — Sora 2 enforces:
- Only content suitable for **audiences under 18**
- **Copyrighted characters and copyrighted music are rejected**
- **Real people — including public figures — cannot be generated**
- **Input images with faces of humans are currently rejected**

✅ Learn overview: "Sora 2 **blocks all IP and photorealistic content**." Plus Azure **input and output moderation**, **content filtering** and **abuse monitoring** (customizable per the Content filtering page).  
📎 OpenAI's Sora 2 system card: concerns include **nonconsensual use of likeness** and misleading generations; restrictions on photorealistic-person image uploads and video uploads; stringent safeguards for minors.  
🧠 **Do not design around these restrictions.** Cropping out faces, lowering resolution, or switching models to bypass a block is a policy evasion, not a solution.

---

## 7. Source Conflicts and Cautions

1. **Preview status:** catalog **Lifecycle: Preview** and the Learn page title says **(preview)**. Preview ≠ GA; quota and features are limited (✅ Q&A).
2. **A possible lifecycle signal:** the OpenAI Sora 2 system-card page carries a footnote: "**As of April 26, 2026, the Sora product is no longer available.**" I could **not** determine what that means for the **Azure** Sora 2 API. The Azure pages I retrieved still describe Sora 2 as a preview and the Learn lab still tells you to deploy it. **Verify current availability and lifecycle before committing.**
3. **"Photorealistic" wording:** the overview says Sora 2 "blocks all IP and photorealistic content" while also promoting "realistic" scenes. The text I retrieved doesn't reconcile this. For the exam, memorize the **lab's four restrictions**.
4. **Resolution/duration numbers differ by source** (see Section 5).
5. **Not retrieved:** Azure's Limitations section, API reference body, quota numbers, supported-region list.

---

## 8. Exam Traps (read before the questions)

1. **Synchronous thinking.** Video is **async**: create → poll → download.
2. **Image model ≠ video model.** `gpt-image-*` and FLUX output **images**.
3. **Audio output ≠ video output.** `gpt-realtime` outputs audio/text, not video.
4. **Remix source.** Documented as **generated video → video**.
5. **Faces.** Input images with human faces are **rejected**; real people can't be generated. **No workarounds.**
6. **Copyrighted characters and music** are rejected.
7. **Preview limits.** Fixed durations (4/8/12 s in the Q&A), limited quota.
8. **OpenAI vs Azure parameters.** Don't copy OpenAI-platform values (20 s, 1080p, `sora-2-pro`, characters) to an Azure deployment without checking.
9. **Sora 1 vs Sora 2 request shape** differ (📎 `n_seconds`/`height`/`width` vs `seconds`/`size`).
10. **Regional availability.** A catalog entry ≠ deployable in your region.
11. **Per-second billing.** Longer clips and more iterations cost more.
12. **Prompt wording ≠ safety control.** Use platform moderation and content filtering.

---

# Hard Practice Questions

> Try each question before reading the answer.

## Q1 — Synchronous design

A developer calls the Sora 2 create endpoint and expects an MP4 in the same response. The request returns a job record, and the app crashes. What is the correct design?

A. Increase the HTTP timeout to 5 minutes and keep a single request  
B. Create a job, poll its status until it completes (or fails), then download the video from the content URL/endpoint  
C. Use the image generation API instead  
D. Request a base64 response

**Answer: B**

- ✅ **B** Learn: asynchronous; create job → check status → retrieve through a download URL. Lab: 1 to 5 minutes.
- ❌ **A** Doesn't match the documented job pattern. 🧠
- ❌ **C** Wrong modality.
- ❌ **D** Not how the video job returns results.

**Trap:** Treating video like an image call.

---

## Q2 — Pick the model

A marketing team needs a **short clip with synchronized audio** generated from a text prompt. Which catalog entry fits best?

| | Type | Input | Output |
|---|---|---|---|
| A | Image generation | text, image | image |
| B | Audio generation | audio, text, image | audio, text |
| C | Video generation | text, image, video | video, audio |
| D | Chat completion | text, image | text |

**Answer: C**

✅ `sora-2` catalog: Video generation; output video, audio. ❌ **A** images. ❌ **B** (`gpt-realtime`-style) no video output. ❌ **D** text.

---

## Q3 — Sora vs Sora 2

A team wants sound in the generated clip and wants to edit a generated video afterwards. Why is Sora 2 the better fit than the original Sora?

A. Sora 2 outputs only audio  
B. Per the catalog, unlike Sora, Sora 2 generates audio and can edit generated videos  
C. The original Sora supports remix; Sora 2 does not  
D. Sora 2 is GA while Sora is preview

**Answer: B**

✅ Catalog statement. ❌ **C** reversed. ❌ **D** Sora 2 is **Preview** in the catalog.

---

## Q4 — Targeted change

A generated clip is nearly perfect, but the car must be blue instead of red. Everything else must stay. What is the best approach?

A. Regenerate from scratch with a longer prompt  
B. Use **remix** to apply a targeted adjustment to the existing generated video  
C. Use the image **edit** API on the video file  
D. Fine-tune Sora 2

**Answer: B**

✅ Remix: "targeted adjustments instead of regenerating from scratch."  
❌ **C** The image edit operation is for images. 🧠 ❌ **D** No fine-tuning is described.

---

## Q5 — Upload your own footage

A studio wants to remix **raw camera footage** shot by its crew. The Learn page lists the modality as "video **(generated)** → video." What is the best conclusion?

A. Any uploaded video can be remixed  
B. The documented remix path is for **generated** videos; confirm whether other video inputs are supported rather than assuming it  
C. Remix requires a speech model  
D. Remix is available only for images

**Answer: B**

✅ Learn wording. 🧠 The catalog lists video as an input type, so verify rather than assume. 📎 OpenAI's system card mentions restricting video uploads at launch.

**Trap:** Ignoring the "(generated)" qualifier.

---

## Q6 — Employee headshot

A manager uploads an employee's headshot and asks the team to animate it into a promo video with Sora 2. The job is rejected. What should the team do?

A. Lower the resolution so the face isn't detected  
B. Explain that input images with human faces are currently rejected and real people can't be generated; redesign the content to avoid real-person likeness  
C. Try again with a different region  
D. Switch to a model without moderation

**Answer: B**

- ✅ **B** Lab: real people (including public figures) cannot be generated; input images with human faces are rejected.
- ❌ **A/C/D** Circumvention. 🧠

**Trap:** Looking for a technical workaround to a safety control.

---

## Q7 — Brand request

A user asks for a video of a famous animated character singing a hit pop song. Which statement is correct?

A. Allowed if the prompt says "parody"  
B. Rejected: copyrighted characters and copyrighted music are rejected by Sora 2's content restrictions  
C. Allowed if the clip is under 4 seconds  
D. Allowed with a higher quota

**Answer: B**

✅ Lab restrictions.

---

## Q8 — Fixed durations

An app asks Sora 2 on Azure for a **30-second** clip in one call. Per the Microsoft Q&A moderator answer, preview durations are fixed at **4, 8 or 12 seconds**. What is the best design?

A. Pass `seconds="30"` anyway  
B. Generate separate clips within the documented durations and assemble them, verifying current limits first  
C. Switch to an image model  
D. Disable audio

**Answer: B**

- ✅ Q&A: fixed 4/8/12-second preview limits, no custom durations yet.
- 📎 A community sample chains segments with crossfades. 🧠 Verify limits first because they can change.
- ❌ **A** Outside documented preview options.

**Trap:** Importing OpenAI's 20-second platform limit.

---

## Q9 — OpenAI vs Azure

A developer reads the OpenAI cookbook (archived) listing `sora-2-pro`, 1080p and 20-second clips, then writes code for an Azure `sora-2` deployment using those values. The service rejects them. What is the likely cause?

A. A syntax error in Python  
B. The values come from the OpenAI platform and aren't guaranteed on the Azure deployment; check Azure's documented limits and the catalog entry (which lists `sora-2`)  
C. The deployment needs more quota  
D. Audio is disabled

**Answer: B**

📎 Cookbook is non-Azure. ✅ Catalog lists `sora-2`. ✅ Q&A durations 4/8/12. 📎 Community blog says 720p in public preview.

**Trap:** Treating the OpenAI cookbook as Azure documentation.

---

## Q10 — Sora 1 body on Sora 2

A team copies a request body with `height`, `width`, `n_seconds` and `n_variants` (used with Sora 1 on Azure) to a **Sora 2** deployment. What is the most likely fix?

A. Use Sora 2's OpenAI-style fields: `size` as a combined string (for example `"1280x720"`) and `seconds` as a string, calling the `/videos` endpoint  
B. Add more variants  
C. Convert the prompt to base64  
D. Use WebRTC

**Answer: A**

📎 Community MVP blog (Feb 2026) describes this difference. ✅ Learn: Sora 2 uses the Azure OpenAI v1 API aligned with OpenAI's native Sora 2 schema.

---

## Q11 — Auth policy

Security policy forbids shared keys in code. What should the server app use?

A. A shared key in an environment variable  
B. Keyless **Microsoft Entra ID** auth (for example `DefaultAzureCredential`) with an appropriate role such as Cognitive Services User, and a bearer token  
C. Anonymous access  
D. A query-string secret

**Answer: B**

✅ Learn quickstart: recommended keyless auth; assign Cognitive Services User role. ✅ Forgebook: bearer token via `DefaultAzureCredential`, role Cognitive Services OpenAI User or equivalent.

---

## Q12 — Can't deploy

A team cannot deploy `sora-2` in their chosen region. What should they do first?

A. Rewrite the app  
B. Check model availability for their subscription and region, as the lab warns, before continuing  
C. Disable content filtering  
D. Use an embedding model

**Answer: B**

✅ Lab: "Sora 2 might be unavailable for new deployments in some regions."

---

## Q13 — Preview and scale

A company plans to generate **thousands of clips a day** under a strict **GA-only** policy. Sora 2 is chosen. What should the architect flag?

A. Nothing; Sora 2 is GA  
B. Sora 2 is **Preview**, with limited quota and restricted features per the Q&A, so it conflicts with a GA-only policy and high-volume plans  
C. Preview status only affects the playground  
D. Per-second billing removes quota limits

**Answer: B**

✅ Catalog: Lifecycle Preview. ✅ Q&A: limited quota and preview restrictions are standard.

---

## Q14 — Cost control

Per-second billing applies. A team iterates prompts dozens of times with maximum-length clips. Which approach best controls cost?

A. Always use the longest allowed duration  
B. Iterate with the shortest allowed clips to validate prompt direction, then render the final version at the needed length  
C. Remove the prompt  
D. Disable polling

**Answer: B**

✅ Billing is per second. 🧠 Shorter test clips are my cost-control suggestion. 📎 The Forgebook warns that running every cell can submit three paid jobs.

---

## Q15 — Frame reuse trap

A team extracts a frame from a baseline clip to use as the image reference for a follow-up clip. The frame clearly shows a person's face. What is the most likely result?

A. It works because the frame came from Sora  
B. It may be rejected, because the lab says input images with human faces are currently rejected; choose a frame without a face or redesign the shot  
C. The model skips moderation  
D. It becomes a real-person video

**Answer: B**

📎 Forgebook describes the frame-reuse pattern. ✅ Lab: input images with faces are rejected. 🧠 Combining the two is my inference — test it.

---

## Q16 — Audio workflow

A clip's visuals are right, but the team wants ambient sound added without changing the scene. Which workflow follows the Forgebook recipe?

A. Regenerate with a completely new concept  
B. Keep the visual anchor (for example a reference image), then add scene-grounded audio cues in the follow-up generation  
C. Use a text embedding model  
D. Remove audio and use a vision model

**Answer: B**

📎 Forgebook: add audio only after the visual is working, without changing the visual concept. ✅ Audio is supported in outputs.

---

## Q17 — Select TWO

Which TWO statements about Sora 2 are supported by Microsoft sources?

A. It supports text → video, image → video and generated video → video  
B. Video generation is asynchronous: create a job, check status, retrieve via a download URL  
C. It is generally available in every region  
D. It outputs only text  
E. Real people can be generated if the user is a public figure

**Answer: A and B**

✅ Learn overview. ❌ **C** Preview and regional availability caveats. ❌ **E** Lab says real people including public figures cannot be generated.

---

## Q18 — Moderation

A team plans to prevent unsafe video only by writing "never generate unsafe content" in the prompt. What should you recommend?

A. Nothing more is needed  
B. Use Azure's built-in input/output moderation, content filtering and abuse monitoring (configurable on the Content filtering page) rather than relying on prompt wording alone  
C. Remove moderation for speed  
D. Use a larger resolution

**Answer: B**

✅ Learn overview. 🧠 Prompt text is not a safety control.

---

## Q19 — Matching

| # | Requirement |
|---|---|
| 1 | Create a short clip with audio from text |
| 2 | Targeted edit to an existing generated clip |
| 3 | Photo in, text answer out |
| 4 | New still image from text |

Options: (a) Sora 2 remix (b) Sora 2 text → video (c) vision-enabled chat model (d) image generation model

**Answer: 1→b, 2→a, 3→c, 4→d**

---

## Q20 — Ordering

Place the steps in the correct order for a robust video app.

1. Download the finished video  
2. Deploy a Sora 2 model (after confirming region availability)  
3. Poll the job status until completed/failed  
4. Submit a create-video job with prompt and format settings  
5. Apply moderation and review before publishing 🧠

**Answer: 2 → 4 → 3 → 1 → 5**

---

## Q21 — Learn module order

According to the Learn module objectives, which order matches the skills practiced?

1. Use the Azure OpenAI SDK to generate and remix videos in Python  
2. Test a video-based prompt in the playground  
3. Deploy a video-generating AI model in Microsoft Foundry

**Answer: 3 → 2 → 1**

✅ Module learning objectives/unit order: deploy → test prompt → generate in Python.

---

## Q22 — Yes/No

| Statement | Answer |
|---|---|
| A single synchronous call is the documented pattern for video generation. | **No** |
| The catalog lists Sora 2's output types as video and audio. | **Yes** |
| Sora 2 on Azure is documented as GA. | **No** (Preview) |
| OpenAI's 20-second clip length is guaranteed on Azure Sora 2. | **No** |
| Input images with human faces are currently accepted. | **No** |

---

## Q23 — Parameter matching (📎)

Match each Sora 2 job step to the community-blog endpoint pattern on Azure.

| # | Step |
|---|---|
| 1 | Create the job |
| 2 | Check status |
| 3 | Download the content |

Options: (a) `/videos/{video_id}/content` (b) `/openai/deployments/{deployment}/videos` (c) `/videos/{video_id}`

**Answer: 1→b, 2→c, 3→a**

📎 Community MVP blog. ✅ The create → poll → download pattern is also in Learn. Verify exact paths and `api-version` in the current Azure reference.

---

## Q24 — Case study

A retailer wants:

1. 8-second product teaser clips with audio generated from text and a product photo (no people).
2. Targeted color changes to approved generated clips without re-rendering everything.
3. Keyless authentication and no shared keys.
4. A control that blocks unsafe output, plus a plan for the fact that Sora 2 is in preview.

Which design fits best?

A. `gpt-image-1.5` for all four  
B. Sora 2: text/image → video with audio, remix for targeted changes, create → poll → download, Entra ID keyless auth with an appropriate role, Azure moderation/content filtering, and a documented fallback plan for preview limits and regional availability  
C. A vision chat model for everything  
D. FLUX models for video

**Answer: B**

- ✅ **B** Matches catalog (video, audio), Learn (remix, async), auth guidance, moderation, preview status.
- ❌ **A/D** Image models. ❌ **C** Text output.

**Trap:** One model type for every modality.

---

## Q25 — Best next step

A prototype works in the playground, but production fails intermittently: some jobs finish after several minutes, some are rejected, and one region can't deploy the model. Which first step best fits this file?

A. Increase `temperature`  
B. Add robust polling with timeouts/backoff and failure handling, log moderation rejections, confirm regional availability and preview quota, and validate parameters against Azure's current documentation  
C. Switch to image generation  
D. Remove authentication

**Answer: B**

✅ Async pattern; ✅ lab 1–5 minutes; ✅ regional-availability warning; ✅ preview quota (Q&A); ✅ moderation restrictions.

---

# Cheat Sheet

| If the requirement says... | Think... |
|---|---|
| clip **with audio** from text | **Sora 2** (output video, audio) |
| still image from text | Image generation model |
| photo in, text out | Vision-enabled chat |
| targeted change to a generated video | **Remix** (generated video → video) |
| video generation call | **Async**: create → poll → download |
| 1–5 minute wait | Expected (lab) |
| longer than a single clip | Generate segments within limits and assemble (📎 pattern); verify limits |
| Azure preview durations | **4, 8, 12 s** (Q&A) |
| OpenAI values (20 s, 1080p, `sora-2-pro`) | **Not guaranteed on Azure** |
| human face in input image | **Rejected** |
| real people / public figures | **Cannot be generated** |
| copyrighted characters/music | **Rejected** |
| GA-only / high-volume requirement | **Preview**: flag limited quota |
| can't deploy | Check region/subscription availability |
| no shared keys | Entra ID keyless; Cognitive Services User role |
| safety | Azure input/output moderation, content filtering, abuse monitoring |
| billing | **Per second** |

## Memory aid

> **V.I.D.E.O.**  
> **V**ideo job is async (create → poll → download) · **I**nputs: text, image, generated video · **D**uration/size limits (preview, verify) · **E**ntitlement: preview, region, quota, auth · **O**ff-limits: faces, real people, copyrighted content, under-18 rule

## One-line summary

> **Video generation on Azure is an asynchronous Sora 2 preview workflow (text/image/generated video in, video plus audio out) that has fixed preview limits and strict content restrictions, so design for polling, availability checks, keyless auth and platform moderation.**

---

## Sources used (retrieved this session)

**Microsoft (✅):**
- Microsoft Learn: Sora 2 video generation overview (preview) — capabilities, modalities, audio, remix, async quickstart, prerequisites, RAI statement *(Limitations/API reference/prompt best practices sections not retrieved)*
- Foundry catalog: `sora-2`
- Microsoft Learn lab: Generate video with Sora in Microsoft Foundry (restrictions, region warning, 1–5 minutes)
- Microsoft Learn Training: Generate videos with Microsoft Foundry (objectives, unit order)
- Microsoft Q&A (moderator answer, Nov 2025): fixed 4/8/12-second preview durations and preview limits
- Microsoft Foundry Forgebook sample: Guide Sora 2 with Images and Audio (REST create → poll → download, frame reuse, audio)

**Third-party / non-Azure (📎):**
- Microsoft Community Hub, MVP blog (Feb 2026): Sora 1 vs Sora 2 request shapes, 720p note
- LiteLLM Azure video docs; GitHub: roryp/sora2 (chaining sample)
- OpenAI cookbook Sora 2 prompting guide (archived); OpenAI Sora 2 system card (footnote on product availability)
- apiyi.com blog on face-upload restrictions (not used for any answer)
