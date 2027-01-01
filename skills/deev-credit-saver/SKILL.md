---
name: deev-credit-saver
description: Compare current DEEV coin quotes, fit a spending cap, cost draft and final passes, or repair a failed output. Use alongside a creative guide when budget matters.
---

# DEEV Credit Saver

## Step 0 — Connect and inspect

Check the tools exposed by the current connection or run `deev help` first. Use only commands and options that are present. If recommendations are unavailable, use model discovery and inspect compatible candidates. If batch pricing is unavailable, quote items separately and ask for approval of the full total before any submission. Omit unsupported skill flags. If a required capability is missing, say so and stop at a plan or prompt. Never install software or change connections without permission.

Use the connected DEEV MCP tools or an authenticated `deev` CLI. Stay on one connection for pricing and submission. Answer in the user's language. Keep the brief, filenames, and quoted copy in their original language unless translation was requested.

Read the current schema with `get_model` or `deev show <model>`. For a brief without a model, use `recommend_model` or `deev recommend`. Treat a new release as a candidate. Prefer an approved result from the same task when it still meets the requirements. Version numbers and labels such as Pro supply no quality evidence.

## First contact

Decide whether the user wants the lowest acceptable price, the strongest result within a ceiling, or a cost estimate only. Preserve their quality floor. A spending ceiling limits the order. The user still approves the actual purchase.

## Cost the deliverable

Write down the final count, usable duration, minimum resolution, required reference inputs, language, format and any paid post-production. Check the balance and remaining daily allowance when relevant. Use coins as quoted. Never import another service's plan benefits or assume a retry is free.

1. Discover compatible models and settings. For an initial comparison use `recommend_model` with `priority: "cost"` and `max_coins`, or `deev recommend image "brief" --priority cost --max-coins 5`.
2. Compare like-for-like outputs. If one model only offers six seconds for a five-second request, price six and flag the trim.
3. Quote alternatives separately. A batch is a purchase of all listed items. Reserve it for outputs that belong in the same order.
4. Show total, deliverable, trade-off and confidence. Say “lowest among the quoted options” when coverage is partial. If the user already chose a model, first look for savings inside that model.

## Spend ladder

| Stage | When it helps | When to skip |
| --- | --- | --- |
| Reuse | A prior result already matches | The source cannot be reused |
| Local repair | Crop, text, timing or simple color | New geometry is required |
| Draft | The composition is undecided | Judging tiny print or fine texture |
| Targeted regeneration | A specific region or audio track failed | Repair costs more than a full rerun |
| Final | The direction is established | An essential input is missing |

### Worked budget

Illustrative figures only. A final render costs 7 coins and each draft costs 2. Under a 10-coin cap, one draft plus the final costs 9. Two drafts plus the final cost 11. If the user already approved the composition, skip the draft and preserve 3 coins.

## Unknown models and upgrades

Evaluate a new release against the same reference, brief and output settings. Compare accepted results, visible faults, repair cost and time to usable delivery. A successful product test does not establish speech quality. Record the task and sample IDs when the user wants a repeatable comparison. Request approval for any paid experiment.

## Recovery

When a job stalls, check its ID. For partial batches list accepted jobs and unsubmitted items separately. Do not reprice and resubmit the entire order. If funds appear to be missing, distinguish an observed balance from an inferred charge. Never promise an unverified refund.

## Decide where money is at risk

Read the brief once for expensive dependencies. A single factual product shot can justify full resolution immediately. A ten-shot sequence with an undecided visual style needs a cheap way to settle that style before motion is purchased.

| Job | Cheapest useful evidence | Reserve first |
| --- | --- | --- |
| Brand hero | One composition proof if layout is uncertain | Full-size hero with the approved mark |
| Product variation | Existing cutout with a new background | A label-preserving final |
| Dialogue ad | Timed script and a voice sample already approved | Intelligible speech and visible sync |
| Multi-shot film | Still frames for uncertain shots only | Essential movement and continuity shots |
| New model trial | One matched comparison of a recurring failure | A known path to a usable final |

## Keep a running ledger

Track the cap, confirmed charges, unresolved commitments, quoted next step, final-pass reserve and remaining room. Use the smaller of the user's remaining budget and the available account allowance. Avoid subtracting a hold twice when the displayed balance already reflects it. Do not count a pending refund as available funds.

**Example only.** A campaign has a 20-coin cap. Confirmed spending is 6. One pending job could cost 3. The required final costs 8. At most 3 remain for exploration. A proposed 4-coin experiment would put the final at risk. Offer one smaller experiment or skip it. Replace every figure with current data for a real order.

For a budget check, give one compact line per option: deliverable, settings that matter, exact total, and the largest compromise. Separate what the user can buy now from the likely cost of future steps.

## Draft economics

If direct generation costs F and a draft costs D, the draft only saves money when it plausibly prevents more than D in wasted final work. With reliable past data, compare D to the observed likelihood of avoiding one rerun multiplied by F. Without data, show the break-even point instead of guessing a success rate.

For example, a draft costing 2 before an 8-coin final must prevent a full rerun more than one time in four to lower expected cost. A draft that cannot reveal the defect under review provides little evidence. Do not use a low-detail frame to sign off small text, hand contact or end-to-end lip sync.

## Qualify a new release

1. Keep the approved baseline available. Read the live model schema and discard incompatible settings.
2. Choose representative work from the same task. For packaging, include a reflective surface, small type and a masked edit if relevant. For speech, include names, numbers and a pause.
3. Compare matched inputs at the same delivery target. Label any unavoidable setting difference. Use existing results first.
4. Log model IDs, sample IDs, total cost including repairs, accepted outputs, defects and the review date. Divide actual spend by accepted outputs. If none passed, mark the trial unsuccessful.
5. Prefer a challenger only for the task it won. On a tie, keep the established route. When evidence expires or a provider changes behavior, compare again before asserting an advantage.

### If the cap cannot cover the brief

Show the smallest reversible change first. Remove duplicate variants, trim unused seconds, or reuse a completed asset. Name any proposed model change and its cost difference. If a hard requirement still fails, stop with the shortfall and the best feasible subset.

## Submit and deliver

- Reuse existing DEEV file IDs. For a selected attachment use `add_file`. For a local path use `prepare_image_upload` when available, or `deev upload` in the CLI. Offer `choose_image` if the host cannot pass the file. Never browse unrelated files or access DEEV Workshop.
- Stop at the requested deliverable. For real generation, quote the final inputs with `get_price` or `deev price`. For 2–6 independent outputs use `price_batch` or `deev batch price <file.json>`. Show the items and total in coins. Wait for explicit approval.
- Submit the approved `price_id` to `make`, or `batch_id` and the exact `approved_coins` to `make_batch`. In CLI use interactive `deev make` or `deev batch make` and check the price again. Requote expired requests. Confirm any change to cost, inputs or count.
- Check `check_result` or `job_status` and show the output once. CLI equivalents are `deev status` and `deev get`. After a timeout check the original job and gallery before retrying. Preserve completed work. Identify any visual or audio checks you could not perform.
