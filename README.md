# OpenAI Image2 Pastel Anything Skill

Hermes skill for drawing arbitrary user-requested content in the successful Tencent-cost image style: OpenAI Image 2 / OG `image2_high`, cream paper, pastel hand-drawn Chinese infographic, rounded cards, washi tape, cloud bubbles, cute restrained business doodles, and strong whitespace.

Use when the user says things like:

- “用这个风格画”
- “按费用图那个风格”
- “以后我让你画啥你就画啥”
- “做一张中文信息图/路线图/待办图/能力矩阵/更新速报”

## Contents

- `SKILL.md` — style DNA, prompt template, OG call shape, QA checklist.

## Core Principle

Do **one-shot model-native generation first**. Do not default to PIL/HTML dashboards. Reference images are style-only; the model must not copy old cost numbers, Tencent labels, or irrelevant text into new topics.

## Safety

Never include secrets, raw API keys, tokens, or private identifiers in generated images or style references.
