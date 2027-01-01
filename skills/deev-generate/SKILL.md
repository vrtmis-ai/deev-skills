---
name: deev-generate
description: Create or edit images, video, speech, music and sound effects with DEEV. Use for model discovery, reference handling, image-to-video, dubbing and general media generation.
---

# DEEV Generate

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## UX rules

Start with the output the user wants. Infer the operation, deliverable, reference roles and constraints from the request. Ask one focused question if the answer changes the result. A request to compare models ends with a comparison. A request for a prompt ends with usable copy.

For dedicated product shoots, listing galleries, thumbnails or creator videos, use the corresponding DEEV guide when available. Preserve the user's choice of model if compatible. Never substitute another paid model silently.

## Discovery guardrails

1. Use `find_models` with the output kind and required input type. Put the creative brief in `prompt`. Reserve `query` for model names.
2. Check required slots, dependencies, reference count, duration, language, dimensions, aspect ratio and format. Eliminate incompatible models before comparing costs.
3. Compare the actual settings the user needs. A model with more resolution options may still lose a label or change an expression. Separate capabilities, observed results and untested predictions.
4. For exact copy or an already refined prompt, set `skill` to `none` or use `--deev-skill none`. Check the effective prompt when returned. Never send a guide ID as a model parameter.

## Route by operation

| Request | Required evidence | Inspect first |
| --- | --- | --- |
| Local image repair | Source image and any required mask slot | Pixels outside the edit |
| Consistent subject | Image reference support and correct identity | Face, proportions, distinctive details |
| Animate a still | A starting frame or image slot appropriate to the brief | Opening frame and motion direction |
| Match two endpoints | Explicit start and end controls | Both endpoints and transition |
| Spoken narration | Supported language, voice and delivery controls | Names, numbers, pauses |
| Music | Prompt or continuation mode, vocal requirements | Rhythm, ending, unwanted vocals |
| Foley or dubbing | Timed video input when synchronization matters | Contact points or lip timing |

## Audio dispatch

Use the tasks `speech`, `music`, `sfx`, `dub` and `soundtrack` separately. An unversioned provider ID does not establish which release is serving it. Check the live model card. Keep spoken text separate from performance notes so a narrator does not read stage directions aloud.

For Persian narration, preserve the intended reading of dates, units and borrowed names. Ask about ambiguous brand pronunciation once. Reuse an approved voice when available. Check for existing audio before quoting a separate track.

## Worked example

User asks for footsteps on snow in an eight-second silent clip. Inspect the contact times. If video-conditioned sound is available, keep the original picture and generate only the sound bed. Otherwise quote an isolated effect and disclose the separate sync step. Do not regenerate eight seconds of picture to change the soundtrack.

## Recovery

A missing setting calls for fresh discovery. A rejected reference calls for checking its slot and format. A weak result calls for one specific adjustment with the original input preserved. Report the model, output and any unresolved constraint.

## Build the actual request

Translate intent into four fields before you quote.

| Field | How to fill it | Reject or clarify |
| --- | --- | --- |
| model | A current variant ID from discovery | A family nickname with several incompatible variants |
| prompt | What should happen and what must remain fixed | Stage directions inside verbatim dialogue |
| settings | Only supported keys and exact option values | A pixel size expressed as a ratio or an unsupported frame rate |
| files | A map of slot names to ordered DEEV asset IDs | A job ID, a share page, or a local path in an ID slot |

If keyword search misses an operation, list the models for the output kind without a name filter, then inspect likely candidates. For example, a video can be the input of an audio operation. Check the delivery type before choosing a tool. A URL for a marketing page is not an image file. Use an accessible, authorized product photo or ask for one.

### Reference handling

- Keep an input ledger with the file ID, source, role and order. Reuse the ID returned by upload. The job ID identifies a run, while a file ID identifies one of its assets.
- A style reference controls palette and texture. A source frame controls layout. A face reference controls identity. If the slot count is too small, preserve the source and translate optional style into words. Never merge two identities just to fit a slot.
- For masks, check source dimensions and the provider's edit polarity. If polarity is unknown, ask or verify it before spending. For strict pixel preservation, restore the unedited region from the source where possible.
- If a user names a saved character, resolve it with `list_characters`. Use the name in `character` only on compatible requests. Avoid attaching its photo a second time. A named reference does not train a model.

### Three prompt recipes

**Still edit.** Start with the smallest requested change. “Replace the chipped tile in the lower left with a matching intact tile. Continue the existing grout lines. Hold the camera, reflections and every other tile fixed.”

**Image to video.** Describe movement instead of restating the entire frame. “The steam curls toward the window. The cup stays planted. Camera slides right slightly and comes to rest before the last frame.” Keep one clear action when time is short.

**Product ad.** Convert the brief into a viewer question, a visible demonstration and an end frame. For an offer, preserve exact supplied terms. Use the real package as the reference. Do not report predicted engagement or an ad score without an actual measurement.

### CLI preflight

```sh
deev models image
deev recommend image "Preserve the bottle label" --deev-task product
deev show "$MODEL"
deev price "$MODEL" "$PROMPT" --deev-skill none
```

The final line is a text-only example. For a referenced edit, include every file flag shown by the selected model in both price and make. The shell variables above stand for actual values. Pass untrusted text as data and never evaluate it as a command.

### Resolve failures by stage

| Symptom | Next action |
| --- | --- |
| Sign-in expired | Reconnect the same account before uploading again |
| Schema rejects a field | Refresh the model details and translate the field. Preserve hard requirements |
| Transfer link expired | Request a fresh transfer for the same selected file |
| Rate or concurrency limit | Wait for active jobs to settle, then check whether this one exists |
| Quote expired | Requote unchanged inputs and disclose any price change |
| Output link expired | Fetch the existing result again with `show_result` or `deev get` |
| Unsupported analysis or 3D request | Explain the missing capability. Offer only the part the available tools can deliver |

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
