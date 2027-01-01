---
name: deev-marketplace-cards
description: Build DEEV marketplace listing images, feature slides, size diagrams, comparison panels and enhanced product content from verified product data.
---

# DEEV Marketplace Cards

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## Scope selection

Choose the smallest set that answers the brief. A main listing image is one deliverable. An image stack answers several buyer questions. A storefront module has a placement and crop contract of its own.

Read platform requirements supplied by the user. Verify changing requirements before calling an image compliant. If no destination is known, use a clean product-only composition and state that platform compliance remains unchecked.

## Build a fact sheet

For every visible claim capture its source, exact wording, unit and supporting image. Use supplied specifications or clear evidence from the reference. Do not infer waterproofing, capacity, certifications, performance, package contents or compatible devices from appearance.

| Buyer question | Image to build | Blocker |
| --- | --- | --- |
| What am I buying? | Full product, neutral setting, accurate quantity | Unclear variant |
| How does it open? | Detail shot of the real mechanism | Only a closed view supplied |
| Will it fit? | Dimension lines and verified measurements | Missing units or dimensions |
| What is included? | Inventory layout | Bundled items unconfirmed |
| Which version? | Aligned comparison at equal scale | Incompatible measurements |

If one slide lacks evidence, keep it pending and proceed with the verified subset when useful. Do not silently bill for the blocked slide.

## Layout and copy

Lock camera height, margins, color treatment and graphic hierarchy before planning the set. Lead with the actual item. Give each secondary slide one job. Keep callouts short, point lines to the correct part and avoid covering controls.

For Persian listings, preserve right-to-left shaping, decimal marks, reading order and mixed Latin model codes. Generate clean plates and place exact copy in an editable layer where possible. If the host cannot typeset, provide the plate, text and placement instructions separately.

## Example order

A seller supplies a mug, a lid detail and verified dimensions. Quote three independent images for the main view, lid close-up and dimension plate. If the customer wants a reusable template, establish the grid on the first plate before producing the others. Do not imply a spoon or gift box is included by using it as a prop.

## Delivery gate

Order files by intended placement. Verify product count, variant color, units and the text against the fact sheet. At mobile size the shopper should see the feature before reading the caption. Repair a typo in the text layer instead of rebuilding the photograph.

## Package builder

Treat these names as planning shortcuts. Never send a package name as a generation setting.

| Requested scope | Layout plan | Independent outputs before omissions |
| --- | --- | --- |
| Main | One verified hero | 1 |
| Gallery | Main plus the five secondary views below | 6 |
| Enhanced page | Main plus seven editorial modules | 8 |
| Full set | One shared main, five secondary views and seven modules | 13 |
| Custom | Only the named deliverables, in order | Count unique requested files |

A large scope is an offer, not authorization. Show the ordered manifest and actual count. If an existing image already covers a slot, reuse it with permission and remove its generation cost. A 13-file plan exceeds a single DEEV batch. Separate it into groups of at most six, respecting dependencies. Do not create a one-item batch. Quote a singleton with `get_price`. Track the total across groups and identify anything still unpriced.

### Five secondary views

1. **Feature diagram.** Point one short callout to each verified physical feature. Use a separate typesetting pass for measurements.
2. **Alternate angle.** Show the side, back or base from evidence. If unseen, request that angle or substitute a crop of an available detail.
3. **Material close-up.** Use the portion of the image that proves the weave, finish or construction.
4. **Use in context.** Show plausible scale and one relevant action. Keep styling props visibly separate from the offer.
5. **Box contents.** Lay out each included item once. Match color, count and revision to the exact SKU.

### Seven enhanced modules

| Module | Question answered | Proof needed |
| --- | --- | --- |
| Hero banner | Why this product? | Product identity and intended use |
| Problem | What task is awkward? | A real use case without invented competitor defects |
| Mechanism | How does it work? | Visible action or documented mechanism |
| Materials | What is inside? | Approved ingredient or material list |
| Performance | What result can I expect? | Substantiated claim, conditions and units |
| Setup | How do I start? | Verified order of steps |
| Comparison | Which size or variant fits? | Same measurement basis across variants |

Drop an unsupported module or offer an evidence-backed replacement. An empty claim is preferable to a fabricated percentage. The destination's current publishing rules take precedence over these layouts.

## From brief to files

For a six-image insulated bottle gallery, build a simple manifest such as `01-main`, `02-lid`, `03-side`, `04-finish`, `05-in-use`, `06-contents`. For each item write the source ID, intended crop, verified claim, exact overlay text and job state. Keep one product per image unless the actual SKU is a set.

Example plate prompt: “Use the supplied steel bottle and matching cap. Frame the latch in the left half with soft edge lighting. Leave the right half quiet for a diagram. Keep the gasket, hinge and finish unchanged. No arrows, lettering or invented seals.” Place verified labels afterward.

If one image fails, preserve its file number. Deliver successful images in order and identify the missing number. Check for swapped variants, stray badges, illegible units, clipped arrows and a hero that accidentally shows extra included products.

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
