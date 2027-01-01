---
name: deev-youtube-thumbnail
description: Design DEEV YouTube thumbnails, vertical covers, controlled A/B tests and targeted thumbnail edits using verified video content and identity references.
---

# DEEV YouTube Thumbnail

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## Intake gate

Extract the title, audience, central question, destination and available references. Identify the specific frame or claim that earns the click. If a comparison has no declared winner, keep the outcome open. Never manufacture a result, an endorsement or an event.

If the user requests concepts, deliver concepts first. For a clear render request, choose a direction from the brief. Ask only when the missing information changes the promise or identity of the image.

## Concept gate

| Format | First read | Secondary cue |
| --- | --- | --- |
| Comparison | Two subjects at comparable scale | One visible distinction |
| Tutorial | Finished result | The tool or action that produced it |
| Personal story | Recognizable person or object | One contextual detail |
| Transformation | Two documented states | A clean boundary with aligned framing |
| Investigation | The unanswered question | A relevant detail from the footage |

Write a one-line concept before rendering. Reduce it until a viewer can understand the subject at a glance.

## Reference order

Use the face reference for identity, the actual object for geometry and the style reference for lighting. Label those roles explicitly. When the user wants a background edit, preserve the original face and expression. Check glasses, hairline and distinctive marks against the source.

## Framing and typography

Use a landscape composition for a conventional YouTube thumbnail and a separately composed vertical version for a short-form cover. Check that the model accepts the chosen ratio. Keep important detail away from playback badges and crop zones.

Keep one dominant subject. Place optional text in a calm area with enough contrast for a phone. For Persian copy, check joining and the order of digits beside Latin names. Preserve supplied wording. If rendering text is unreliable, produce a clean plate and apply a separate overlay when available.

## A/B protocol

For “Can a cheap microphone handle city traffic?” hold the location, title, microphone and color grade fixed. A frames the microphone tightly. B pulls back to reveal traffic. The variable is framing. Quote both only if the user wants both rendered.

## Post-render gate

Inspect at roughly 160 pixels wide, then at full size. Check the first read, face fidelity, title contrast and cutout edges. If the image fails at small size, simplify the competing region before changing the subject. Label the variants by what changed. Only real performance data can establish a click-through winner.

## Choose a visual question

Pick the question a viewer can answer only by watching. Check it against the supplied material before generating. Offer the user a small set of genuinely different directions when the promise is still open.

| Framework | Frame | Honesty check |
| --- | --- | --- |
| Scale | A familiar reference beside an unfamiliar object | Both objects share the same perspective |
| Hidden detail | One visible clue in an otherwise simple setting | The video really explains the clue |
| Process | Freeze the moment just before the decisive action | The action occurs in the footage |
| Contrast | One controlled difference between aligned states | Both states are supported |
| Human stake | One person looking toward the relevant object | The expression is consistent with the story |
| Result first | The finished object with one tool in view | The result was actually achieved |

For a blind test, keep the answer unresolved. For an instructional video, show the payoff. A dramatic facial expression is optional. If a person adds nothing to the question, use the object alone.

## Reference map and shot contract

Write down the role of every attachment. A thumbnail supplied for inspiration can be described through contrast, lighting and visual hierarchy without importing another creator's face or copying their layout.

- One speaker — place the face and the product on separate visual planes. Keep the eye line connected to the product.
- Two speakers — label left and right identities explicitly. Preserve clothing and positional order across takes.
- Split screen — align horizons, camera height and scale. Use a separator only when it clarifies which state belongs to which side.
- Logo — prefer the original artwork as an overlay. When a dimensional treatment is requested, preserve the contour and negative spaces. Check the silhouette against the supplied mark.

Prompt example: “Close shot of the actual silver microphone from A at left, traffic visibly out of focus behind it. The presenter from B is at right, listening with one headphone cup lifted. Cool street light on the pavement, warm edge on the microphone. Leave the upper left quiet. No text, score or winner icon.”

### Text overlay procedure

Use a clean image when no headline is requested. For optional copy, propose two to four words that add information to the title. Preserve a supplied headline verbatim. Set it in the available negative space, check the crop on a narrow display, then inspect the rendered pixels. For Persian text, check joins, punctuation, line direction and mixed model names. Keep a clean master for later text changes.

### Revision ladder

| Fault | First repair | Preserve |
| --- | --- | --- |
| Weak focal point | Crop or reduce background contrast | Real subject and expression |
| Face drift | Local correction with the original reference | Background, lighting and title |
| Headline unreadable | Reflow or add a local contrast plate | Original image |
| Misleading implication | Remove the unsupported visual cue | Verified premise |

Use separate prompts for truly distinct concepts. An A/B pair should isolate one decision. Record the intended variable in the filenames, such as `mic-tight` and `mic-wide`. Select a recommendation using legibility, truthfulness and subject recognition. Keep predicted clicks out of the verdict.

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
