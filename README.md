# DEEV Skills

Six creative workflows for agents using [DEEV](https://deevapp.com). Start with a brief, check the available models and get a price before generating media.

## Install

Connect [DEEV MCP](https://github.com/vrtmis-ai/deev-mcp) or sign in with the [DEEV CLI](https://github.com/vrtmis-ai/deev-cli). Then install the guides in your agent.

```sh
npx skills add vrtmis-ai/deev-skills
```

In Claude Code you can also install the plugin from its marketplace.

```text
/plugin marketplace add vrtmis-ai/deev-skills
/plugin install deev@deev
```

The guides provide instructions. Your connection provides the tools. Check the available tools or run `deev help` before using optional features such as recommendations, batch quotes and saved characters. Installing guides does not grant account access.

## Pick a workflow

| Guide | Try asking |
| --- | --- |
| [Generate](skills/deev-generate/SKILL.md) | Turn this still into a slow camera move. Quote five seconds first. |
| [Product photoshoot](skills/deev-product-photoshoot/SKILL.md) | Plan a studio shot of this bottle. Keep the label legible. |
| [Marketplace cards](skills/deev-marketplace-cards/SKILL.md) | Plan a listing gallery using only the dimensions I supplied. |
| [UGC video](skills/deev-ugc-video/SKILL.md) | Write a 15-second hands-only demo of this coffee grinder. |
| [YouTube thumbnail](skills/deev-youtube-thumbnail/SKILL.md) | Sketch two covers with the same headline and different framing. |
| [Credit saver](skills/deev-credit-saver/SKILL.md) | Compare the cost of two drafts and a final image against my budget. |

For a dry run, ask for a plan only. Before generating, review the reference files, model, number of outputs and total coin cost. Only use media you have permission to share.

## راهنمای فارسی

اول دیو را از طریق MCP یا CLI وصل کنید. دستور نصب بالا راهنماها را به ایجنت اضافه می‌کند. لازم نیست اسم اسکیل را به خاطر بسپارید. درخواستتان را به فارسی بنویسید.

> از این عطر یک عکس تبلیغاتی برای فروشگاه می‌خوام. نوشته‌های بطری رو حفظ کن. فعلاً فقط طرح و هزینه رو بگو.

برای کنترل هزینه، سقف بودجه را مشخص کنید و قبل از ساخت، قیمت کل را بررسی کنید.

## Adding a guide

Place a guide in `skills/deev-<name>/SKILL.md`. Use a lowercase folder name and the same value for `name`. Put a one-line description in the header and the instructions below it.

```markdown
---
name: deev-cafe
description: Plan a cafe menu photograph from a supplied dish reference.
---

# Cafe menu photography

Preserve the serving size and ingredients. Ask for a price before generating.
```

For automatic matching, include a sibling [route.json](skills/deev-marketplace-cards/route.json). Set `terms` to distinctive phrases a person might use, `kind` to image, video or audio, and `direction` to a short instruction suitable for a media model. Use literal phrases. Avoid generic terms that could capture unrelated requests.

Publish the guide and its matching rule together on `main`. Compatible DEEV connections read the published guides. Independently installed agent plugins follow their own update process. Keep customer data, credentials and private files out of this repository.
