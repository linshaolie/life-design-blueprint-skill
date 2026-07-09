# Life Design Blueprint Skill

一个用于多轮人生设计访谈的 Codex / agent skill。

它将斯坦福 d.school 的人生设计方法、《斯坦福大学人生设计课》中的 Odyssey Plan 思路、心流理论和积极心理学结合起来，帮助用户：

- 看清当前健康、工作、娱乐、爱四个仪表盘的状态
- 区分无法直接解决的重力问题和可动手设计的真问题
- 提炼工作观、人生观、心流与能量地图
- 生成三个平等的五年人生版本
- 落到低成本原型行动和《个人人生设计蓝图》

## Install

安装到支持 Skills CLI 的 agent：

```bash
npx skills add YOUR_GITHUB_USERNAME/life-design-blueprint-skill --skill life-design-blueprint -g
```

只安装到 Codex：

```bash
npx skills add YOUR_GITHUB_USERNAME/life-design-blueprint-skill --skill life-design-blueprint -g -a codex
```

安装后可以这样调用：

```text
Use $life-design-blueprint to guide me through a life design conversation.
```

中文使用示例：

```text
使用 $life-design-blueprint 帮我做一次人生设计访谈，并最后产出《个人人生设计蓝图》。
```

## Skill

- Skill name: `life-design-blueprint`
- Path: `skills/life-design-blueprint/SKILL.md`
- Language: Chinese by default when the user writes in Chinese

## Publishing Notes

This repository is structured for skills.sh indexing:

```text
skills.sh.json
skills/life-design-blueprint/SKILL.md
skills/life-design-blueprint/agents/openai.yaml
```

According to skills.sh docs, `skills.sh.json` controls the repository page display only. It does not affect CLI installation or the content of `SKILL.md`.

## License

Choose a license before public release. MIT is a common default for open skills.
