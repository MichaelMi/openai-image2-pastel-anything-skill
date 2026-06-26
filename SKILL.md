---
name: openai-image2-pastel-anything
description: Use when the user asks to draw, make an image, poster, infographic, roadmap, to-do board, business update, whiteboard/photo reconstruction, or “就按这种风格画”; preserves the successful Tencent-cost OpenAI Image 2 pastel Chinese hand-drawn style while adapting the content to whatever the user asks.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [macos, linux]
metadata:
  hermes:
    tags: [image-generation, infographic, chinese, pastel, hand-drawn, openai-image2-style, og, image2-high]
    related_skills: [baoyu-infographic, tencent-cost-og-image2-infographic]
---

# OpenAI Image2 Pastel Anything

## Overview

This skill captures the visual style that worked best in the Tencent Cloud cost images and generalizes it to arbitrary user requests. When the user says “画一个”, “用这种风格”, “按昨天那个费用图风格”, “以后我让你画啥你就画啥”, or provides any content that should become a Chinese visual artifact, use this workflow.

The style is **not** a code-drawn pastel dashboard. The successful workflow is model-native image generation: give OG / `image2_high` or an equivalent strong text/layout image model a complete final brief, attach successful style references when available, and let the model produce the entire composition in one pass.

## When to Use

Use this skill for:

- Chinese infographics, posters, roadmaps, capability matrices, to-do boards, update bulletins, cost reports, business explainers, and meeting/whiteboard/photo reconstructions.
- Requests like “用这个风格画”, “就按费用图那个风格”, “画成好看的图”, “做一张信息图”, “以后我让你画啥你就画啥”.
- Exact-data visuals where organic style matters more than a rigid BI/dashboard look.
- Any future user draw request unless the user explicitly asks for a different style.

Do **not** use this skill when:

- The user asks for photorealistic, cyberpunk, hard-tech dashboard, corporate PPT, or minimalist black/white style.
- The task requires pixel-perfect typesetting or legal/financial exact tables with no model text variation.
- The image must include secrets, raw IDs, private tokens, or credential-looking strings.

## Visual Style DNA

Always preserve these traits:

- Cream / warm off-white paper background with subtle paper grain.
- Soft pastel palette: sky blue, mint green, coral pink, warm yellow, lavender; low saturation, warm, friendly.
- Hand-drawn / watercolor / colored-pencil / crayon / marker texture.
- Rounded cards, sticky notes, washi tape, cloud bubbles, dashed borders, brush-stroke underlines.
- Clear Chinese title in thick rounded handwritten style.
- Large highlighted numbers / keywords.
- Cute but professional business doodles: small robots, clouds, coins, bills, stores, POS terminals, warehouses, trucks, VIP cards, coupons, dashboards, video icons, gears, plants, animals.
- Strong whitespace and clear information hierarchy. Decoration must be restrained and never bury information.

Avoid:

- Dark cyber / neon / black BI big screen.
- Generic PPT template.
- Spreadsheet-like dense tables.
- Photorealistic or oily business poster.
- Cold SaaS dashboard.
- Clutter, excessive stickers, unreadable microtext.

## Workflow

### 1. Convert the user request into a content brief

Extract:

- Title: a short Chinese headline.
- Subtitle/date/context if useful.
- 3-6 main sections/cards maximum.
- Key facts, numbers, names, deadlines, or steps.
- Desired output orientation: default 16:9 horizontal unless the user asks for poster/mobile.
- Any explicit must-include / must-not-include items.

If the user gives messy notes, do light structuring before prompting the image model. Keep text concise; the image model handles fewer, clearer words better.

### 2. Choose a layout

Pick one based on content:

| Content type | Layout |
|---|---|
| Plan / roadmap | 3-stage left-to-right cards with arrows + bottom principle strip |
| To-do / checklist | Title cloud + 4-6 sticky-note cards + progress badges |
| Capability matrix | 2×3 or 2×4 rounded module grid with icons |
| Cost / data report | Total hero card + product cards + chart/table card + caveat strip |
| Process / SOP | Numbered vertical or horizontal flow with arrows |
| Announcement / update | Bulletin poster with dashed sections and “try this next” footer |
| Whiteboard/photo reconstruction | Preserve original information, redraw as clean pastel infographic |

### 3. Generate one-shot model-native image

Use OG / `image2_high` when available. Attach 1-3 successful reference images when possible. Ask for a finished image, not a blank template.

Core prompt template:

```text
请根据下面内容，生成一张[横版16:9/竖版海报/方图]中文粉彩手绘信息图。

主题：[TITLE]
副标题/上下文：[SUBTITLE]

必须包含的信息：
[CONTENT BULLETS]

推荐版式：[LAYOUT]

视觉风格必须保持：OpenAI Image 2 默认示例感，奶油/米白纸感背景，粉彩蓝绿粉黄珊瑚粉，手绘/水彩/彩铅轻涂鸦质感，圆角卡片、便签、胶带、虚线框、云朵气泡，粗圆手写中文标题，大数字/关键词强调，少量可爱业务图标和机器人/动物/人物点缀。强留白，层级清楚，装饰克制，信息优先。

这是最终成图，请一次性完成完整构图、卡片、插画、标题和正文排版。不要做代码画的图，不要网页 dashboard，不要廉价 PPT 模板。

文字要求：中文清晰可读，不能乱码，不能错别字，不能随机字母；关键信息和数字必须准确；不要添加无关旧内容。
```

Negative prompt:

```text
cold BI dashboard, dark cyberpunk dashboard, black big screen, neon, generic PPT template, spreadsheet, dense table, code-generated chart, HTML dashboard, photorealistic, oily business poster, metallic 3D, cluttered layout, too many decorations, tiny unreadable text, garbled Chinese, random letters, random numbers, wrong old content, watermark, QR code, logo, raw secret, API key, token string, private identifier
```

### 4. Verify visually before delivery

Check:

- Main title matches the requested topic.
- Key facts/numbers/names are present and not invented.
- Chinese is readable enough.
- No obvious garbled text, random English, old Tencent-cost content, Hermes/LiteLLM leftovers, or unrelated logos.
- Style is truly organic pastel hand-drawn, not just a pastel dashboard.
- Decoration is not cluttered and does not cover text.

If facts are wrong but composition is beautiful, regenerate once with a shorter prompt and stronger “must exactly write” constraints. If exactness remains bad, use minimal deterministic overlays only for the wrong text; reject if the overlay ruins the organic style.

## Tencent VOD OG/Image2 High Call Shape

When using Tencent VOD AIGC:

```json
{
  "SubAppId": 1307516906,
  "ModelName": "OG",
  "ModelVersion": "image2_high",
  "FileInfos": [
    {"Type": "Base64", "Base64": "...optional style reference..."}
  ],
  "Prompt": "...",
  "NegativePrompt": "...",
  "EnhancePrompt": "Disabled",
  "OutputConfig": {
    "StorageMode": "Temporary",
    "Resolution": "2K",
    "AspectRatio": "16:9",
    "OutputImageCount": 1,
    "OutputFormat": "png",
    "LogoAdd": "Disabled"
  },
  "SessionId": "pastel-anything-YYYYMMDD-HHMMSS",
  "SessionContext": "OpenAI Image2 pastel Chinese hand-drawn infographic for arbitrary user content"
}
```

Poll `DescribeTaskDetail` until `AigcImageTask.Status == FINISH` and `ErrCode == 0`, then download the first `FileUrl` and verify it as a PNG.

## Reference Images

Good references are previous successful cost images or any image the user says “就是这个风格”. Use them for style only, not for content. Do not let the model copy old numbers, old Tencent labels, or old titles unless they are relevant.

Reference-image rules:

- Downscale to JPEG before base64.
- Use 1-3 references; too many can confuse content.
- Do not attach images with secrets or private identifiers.
- In the prompt explicitly say: “参考图只用于风格，不要复制其中的旧文字、金额或主题”.

## Quality Bar

A deliverable image should feel like a designer-made pastel business notebook page:

- Strong title and visual hierarchy.
- Few, clear sections.
- Natural watercolor/colored-pencil card styling.
- Cute but restrained doodles.
- Readable Chinese and accurate key data.
- No cluttered sticker dump.

If the image looks like “粉彩 + 圆角卡片 + PPT/dashboard”, it is not good enough. Regenerate with a more organic prompt and stronger anti-dashboard negative prompt.

## Common Pitfalls

1. **Using PIL/HTML as the default.** This loses the organic style. Use one-shot model-native generation first.

2. **Copying old cost-image content into new topics.** Style references are style only. Explicitly forbid old amounts, Tencent labels, or old titles unless the user asks for them.

3. **Overloading the prompt with too much text.** Condense the content before generation. Prefer 4-6 cards over dense paragraphs.

4. **Too many cute decorations.** The user dislikes messy decoration piles. Keep whitespace and hierarchy.

5. **Not verifying.** Always visually check title, data, legibility, style, and unwanted leftovers before sending.

6. **Heavy deterministic overlays.** Overlays can fix exact text, but heavy overlays make the image look like a pasted report. Use only as a fallback.

## Verification Checklist

- [ ] User content was distilled into a concise title + sections.
- [ ] Prompt says reference images are style-only.
- [ ] Prompt preserves cream paper + pastel + hand-drawn + rounded cards + cute restrained doodles.
- [ ] Negative prompt blocks dashboard/PPT/code-drawn/clutter/garbled text.
- [ ] Image task completed successfully and PNG verifies.
- [ ] Vision/manual QA confirms title, key facts, legibility, and no old irrelevant content.
- [ ] Final response includes `MEDIA:/absolute/path.png`.
