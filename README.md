# today-short-drama-develop

```yaml
skill: short-drama-develop
repo: https://github.com/AlibabaDamo888/today-short-drama-develop
for: Today (todayai.cn) local skill
category: writing
what: "把短剧点子、梗概、拆好的原著或多集剧本整理成改编方案：立项简报、导演阐述、核心冲突设定、分集大纲。"
use_when:
  - "从点子/梗概立项"
  - "要导演阐述和分集规划"
  - "从现成多集剧本反推分集大纲"
not_for:
  - "写单集剧本（用 short-drama-write）"
  - "拆原著（用 short-drama-novel-analyze）"
triggers:
  - "开发这个短剧"
  - "做个立项简报"
  - "写导演阐述"
  - "排分集大纲"
skill_path: ~/.today/skills/user/short-drama-develop/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-short-drama-develop.git ~/.today/skills/user/short-drama-develop
commands:
  - "python3 scripts/duration_estimate.py --help"
input: "点子、梗概、原著拆解或多集剧本"
output: "立项简报 + 人设 + 分集大纲 + 导演阐述"
runtime: "纯提示词 + 可选 Python3 脚本"
upstream: https://github.com/zenstory-ai/drama-skills
upstream_stars: "6380"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)（2026-12-28：6380 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-short-drama-develop.git ~/.today/skills/user/short-drama-develop
```

「按这个梗概做立项和 20 集大纲」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
assets/adaptation-map.example.jsonl
assets/creative-brief.md
assets/episode-map.jsonl
assets/story-engine.md
references/adaptation-craft.md
references/director-brief-craft.md
references/episode-architecture.md
references/genre-and-hook-playbook.md
references/genre-cards.md
references/multi-episode-intake.md
references/stage-contract.md
references/story-and-character-craft.md
references/upstream-skill.md
references/genre-cards/亲子隐秘.md
references/genre-cards/仙侠修真.md
references/genre-cards/动作任务.md
references/genre-cards/古装权谋.md
references/genre-cards/复仇打脸.md
references/genre-cards/家庭关系.md
references/genre-cards/悬疑规则.md
references/genre-cards/生活流.md
references/genre-cards/破镜重圆.md
references/genre-cards/系统流.md
references/genre-cards/职场喜剧.md
references/genre-cards/豪门婚恋.md
references/genre-cards/身份错位.md
references/genre-cards/逆袭.md
references/genre-cards/重生穿越.md
scripts/episode_intake.py
```

## 致谢

- 上游：[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)

## 许可证

MIT，见 `LICENSE`。
