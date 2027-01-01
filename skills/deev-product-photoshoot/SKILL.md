---
name: deev-product-photoshoot
description: Direct DEEV product photography from references, including studio packshots, lifestyle scenes, macro details, hero banners, wearable try-ons and campaign variants.
---

# DEEV Product Photoshoot

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## Scope

Use this guide when the product itself carries the image. For a retail gallery with specifications, use the Marketplace Cards workflow. For a moving demonstration, use UGC Video. If the user asks for a single edit, keep the existing composition unless the brief changes it.

## Mode selection

| Mode | Use when | Protect |
| --- | --- | --- |
| Studio | Clean packshot | True color and outline |
| Lifestyle | Product in daily use | Scale and plausible placement |
| Macro | Stitching, ports, finish | Actual construction |
| In hand | Grip and scale matter | Finger contact and logo visibility |
| Wearable | Fit on a person | Seams, drape and identity |
| Hero | Site banner or campaign | Copy space and responsive crop |
| Carousel | Connected social frames | Lighting and visual rhythm |
| Ad variants | Testing one creative decision | All other variables |
| Concept | Surreal or sculptural setting | Recognizable silhouette |
| Restyle | Change season, palette or set | Original product geometry |

These are art directions. Send only parameters exposed by the selected model.

## Before the shoot

Read the reference at full available size. Record the cap-to-body ratio, print position, edge profile, finish, color and visible component count. Identify which details must survive exactly. When a label is unreadable, request a close crop only if the deliverable depends on that text.

Assign one role per input. Image A owns the product. B can own lighting or framing. C can own the wearer's identity. State the roles in the prompt and verify the model accepts that many inputs. If it accepts one image, keep A and describe the others in words where feasible.

## Light by material

- Glass — use a rear diffusion panel and black cards to define both edges. Move the brightest reflection off the label.
- Chrome — shape a broad gradient across the curve. Trace reflected props and remove distracting duplicates.
- Leather and textiles — rake light across the grain. Check stitching density and avoid smoothing the texture.
- Matte packaging — use a large side key and controlled fill. Preserve the difference between paper white and the background.

## Prompt construction

Write in this order: identity constraints, camera, placement, surface, light, negative space and exclusions. Add the requested aspect ratio through the actual model control.

> Keep the amber bottle from image A, including the rib count on the cap and every printed line. Camera level with the label. Place it left of center on pale limestone. A narrow window behind the bottle lights the liquid. Keep the right third clear for the supplied headline. No added drops, lettering or second bottle.

## Variants and delivery

For a coherent series, establish one approved anchor before using it in dependent shots. For independent options, quote the set together. Change one variable per comparison. Use masks or a compositing pass when an exact product cutout must survive.

Compare the base, cap, logo, typography, shadow and item count against A. If the background works and the label drifted, restore the label from the original when tooling permits. Tell the user exactly which details still need inspection.

## Intake by starting point

| Starting point | Proceed with | Ask only if it changes the shot |
| --- | --- | --- |
| Photo and “make it look professional” | One neutral three-quarter packshot | “For a store listing or a campaign?” if the crop or styling depends on it |
| Photo and named placement | Match the crop and reading direction to the placement | Exact size when a template must fit |
| Description only | A concept render with clearly stated assumptions | A photo if this must match an existing SKU |
| Existing campaign and a revision | A short keep/change list | Which reference owns the disputed detail |
| Person wearing the item | Separate identity and garment roles | Missing authorized face or garment detail |
| Multiple products in one photo | Preserve the visible set | Which item is for sale when that changes the image |

For a broad brief, offer a short menu such as clean studio, real use, or dramatic campaign. If the user already chose one, move directly to the shot plan. Do not ask for a lens, seed or provider unless the user cares.

## Compose the production brief

Make a single line for each shot with **asset role → placement → action → camera → light → protected details → exclusions**. Derive the generation prompt from that line. These examples illustrate decisions the agent must make before the live quote.

- **Wearable:** “Use the front shirt reference for the collar, button spacing and hem. Use the portrait only for identity. Have the wearer turn slightly toward the window. Keep the forearm clear of the embroidery.” If the back is unseen, avoid a reverse angle.
- **Cosmetics in use:** “Show one fingertip pressing the pump with the wrist behind the bottle. Keep the nozzle visible. Let a single drop land on the palm.” Reject extra pumps and physically impossible hand positions.
- **Restyle:** “Keep the source product, printed type, crop and camera. Replace only the warm tabletop with cool slate. Match the existing shadow direction.” Do not reinterpret a background edit as a new product design.

### Crop and resolution decisions

Start with square for a neutral grid, portrait for a feed post, tall for a story, or wide for a banner when the destination implies it. Verify the actual accepted ratios. Keep the product and its contact shadow away from the crop boundary. If both wide and vertical layouts are required, allow room for the second composition or price two distinct frames.

Judge composition at preview size. Judge fine print and texture at delivery size. A larger image cannot reveal a missing ingredient list. When exact text matters, reserve a pass with the original label artwork.

### Build a set without drift

For a three-frame launch, use the following shot ledger.

| Shot | Fixed | Change | Approval check |
| --- | --- | --- | --- |
| A · hero | Front badge, dark cap, pale limestone | Three-quarter view | Shape and label |
| B · detail | Same color temperature and cap | Tight crop on machining | Texture matches the source |
| C · use | Same product revision and finish | One hand opens the cap | Correct grip and opening direction |

A request for three alternatives means three deliverables. A single collage is one deliverable. Establish which the user wants when unclear. If exploring distinct concepts, vary set and lighting deliberately. If measuring a single variable, keep everything else fixed. Return the image and a short shot label for each. Mention missing or rejected frames explicitly.

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
