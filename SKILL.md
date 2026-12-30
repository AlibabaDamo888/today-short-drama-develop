---
name: short-drama-develop
description: "把短剧点子、梗概、拆好的原著或多集剧本整理成改编方案：立项简报、导演阐述、核心冲突设定、分集大纲。用户说「开发这个短剧」时用。"
metadata:
  version: "today.1"
  today:
    category: writing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# short-drama-develop（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：从点子/梗概立项
- **用**：要导演阐述和分集规划
- **用**：从现成多集剧本反推分集大纲
- **不用**：写单集剧本（用 short-drama-write）
- **不用**：拆原著（用 short-drama-novel-analyze）

## 怎么做

1. 收口题材、受众、平台、成本限制。
2. 提炼一句话卖点与核心冲突、主角目标/障碍/成长。
3. 写导演阐述：气质、视觉方向、参考。
4. 排分集大纲：每集冲突、转折、结尾钩子（可跑 scripts/duration_estimate.py 估时长）。

## 规则

- 每集都要有推进与钩子，不写水集。
- 限制在可拍成本内，需要大场面的地方标出来。
