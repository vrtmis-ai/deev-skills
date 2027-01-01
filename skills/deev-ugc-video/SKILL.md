---
name: deev-ugc-video
description: Create DEEV creator-style demos, voiceover ads, unboxings, wearable try-ons, tutorials and screen tours with shot timing, product continuity and localized speech.
---

# DEEV UGC Video

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## Runtime contract

Identify the requested endpoint first. A script, a storyboard, generated clips and an edited master are different deliverables. Check available rendering, voice, caption and assembly tools before promising a finished file. Ask only for missing assets that block the chosen format.

## Choose one primary format

| Format | Essential input | Direct the action |
| --- | --- | --- |
| Creator to camera | Authorized identity and approved talking points | Eye line, breathing and a natural pause |
| Hands-only demo | Product and actual use | One clear action in close-up |
| Unboxing | Package and verified contents | Reveal items in physical order |
| Wearable try-on | Garment and person references | Keep seams, fit and body proportions stable |
| Tutorial or screen tour | Real steps or screenshots | Follow the actual UI in sequence |
| Off-screen narration | Approved script and supporting visuals | Time the action to the sentence |

A product URL alone does not mean the user wants a screen recording. Never invent personal experience, testimonials or measurable claims.

## Script and shot plan

Open with a visible action or a concrete viewer question. Demonstrate one benefit. Close on evidence of the result. Use the user's voice and locale. Keep the call to action optional.

### Example — 15-second hand grinder demo

| Time | Picture | Spoken line |
| --- | --- | --- |
| 0–3 s | One bean rolls across the counter. A hand stops it. | “How do you grind your morning coffee?” |
| 3–10 s | Beans drop into the chamber. Cut to the handle turning. | “Drop the beans in here and turn the handle.” |
| 10–15 s | The grounds fall onto pale paper. Hold the texture in focus. | “Here's the grind up close.” |

Check the read aloud. If the words overrun, shorten the line before speeding up the voice. For Persian delivery preserve natural pauses, colloquial phrasing where requested, and the approved pronunciation of the brand.

## Production sequence

1. Lock continuity across shots. Track the dominant hand, counter surface, lid position, fill level, key light and wardrobe. Use the original product image for identifying details.
2. Inspect live video durations and image slots. If the model cannot cover the whole runtime, plan cuts at completed actions. A storyboard time range is an editing target, not a guaranteed model setting.
3. For a visible speaker check native speech and lip timing. For voiceover choose a speech model using language and performance controls. Skip a second paid voice pass when the original track meets the brief.
4. Quote dependent stages as their inputs become available. Keep the user aware of estimated assembly costs. For independent clips, batch only the approved shots.
5. Assemble in the requested aspect ratio if the host supports it. Align contact sounds and final words to picture. Keep captions clear of platform controls.

## Failure and delivery

Review fingers, product markings, continuity across cuts, speaker consistency and the end frame. If a voice line fails, preserve the approved picture. If one shot fails, return to its starting reference. Deliver either the verified master or clearly labeled clips with a cut list, audio and remaining work.

## Format playbooks

Use only the branch that fits the brief. Build a short shot list before any paid board or clip. A text shot list is enough when there is no need to settle visual uncertainty.

### Presenter review or personal story

Start with a real situation the audience recognizes. Give the presenter a single thought per breath. Separate a supplied personal experience from a product fact. If no genuine experience is available, write a demonstration or a question. For a story with no product, remove product inserts and sales copy.

Use the authorized portrait to anchor the face, hair, wardrobe and framing. For an existing saved character, resolve the name first. Describe the initial posture, one natural gesture and the final eye line. Keep props out of the mouth area during speech.

### Product-only voiceover

Give the product a clear orientation in the opening frame. Let the viewer see the action before the narration describes its result. Cover the cut with a hand movement or the product's motion. Record the narration once per approved script when possible, then fit the visual edits to it. Do not purchase a speaking avatar for a hands-only brief.

### Unboxing

Build a state sequence: sealed package → opening → first reveal → inventory → assembled item. For each cut, record which seals are broken, which hand holds the lid and where removed items landed. If inside packaging is undocumented, request evidence or cut from the closed package to a verified product shot. Avoid a fictional insert or accessory.

### Wearable try-on

Map the person and garment separately. Record neckline, sleeve, hem, fastening and logo position. Establish the fit in a neutral stance, then use a small movement to show drape. A jump cut is safer than synthesizing a continuous wardrobe transformation when the exact garment must remain recognizable. Do not claim size or fit measurements from an image.

### Tutorial

Begin with the problem visible. For each step specify the starting state, one action and an observable end state. Keep the relevant control unobstructed. Check handedness and object orientation before joining clips. When a step requires unsupported footage, ask for the missing view or mark that step as a planned insert.

### Website or app tour

Use authorized screen recordings or screenshots. Hide private data before submission. Keep interface text and pointer movement on a separate screen layer if possible. A generated device frame may surround a real screen. Do not redraw a checkout, analytics result or working button as factual evidence. For missing screens, deliver a capture list with the exact state needed.

## Board and continuity ledger

Use one row per intended edit. A board is a planning artifact. Do not pass an entire grid into a single-frame slot when separate frames are needed.

| Shot | Source and initial state | Action and exit state | Audio cue |
| --- | --- | --- | --- |
| A | Original closed jar, label facing camera | Right hand loosens cap, left hand supports base | Spoken question ends |
| B | Same jar, cap already loose | Cap lands to the right, opening remains visible | Contact sound |
| C | Open jar and cap in recorded positions | Camera settles on texture | Last line ends before cut |

Name references by role in every prompt. Use the approved end frame as the next start only when the selected model supports it. If a generated frame drifts, return to the last accepted anchor. Do not propagate the defect.

## Duration and assembly

Time the actual reading. For a rough planning estimate divide spoken word count by the speaker's measured words per second, then add pauses and product holds. A 28-word read at 2.5 words per second takes roughly 11.2 seconds before pauses. Fifteen seconds leaves about 3.8 seconds for the opening, breathing and final hold. Use a real read for approval.

If a model offers only fixed clip lengths, quote the full generated seconds and list the planned cut points. Keep a short handle around edits when possible. Mix narration first, lower competing music under speech and align impacts to contact. Inspect captions on a phone-sized preview. If assembly is unavailable, return a numbered edit list and separate assets. Do not label that bundle a finished video.

For retries, preserve the approved narration and accepted clips. Match each output to its shot number, poll only submitted jobs, and distinguish submission failure from generation failure. Quote only the missing work.

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
