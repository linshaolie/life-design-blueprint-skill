# 人生设计蓝图 Skill

[English](README.md) | 中文

一个用于多轮人生设计访谈的 Codex / agent skill。

这个 skill 融合了斯坦福 d.school 的人生设计方法、《斯坦福大学人生设计课》里的 Odyssey Plan 思路、心流理论和积极心理学。它会陪用户把当下人生当成一个可以重新定义、低成本试错、持续迭代的设计项目。

## 它能帮助什么

- 评估健康、工作、娱乐、爱四个人生仪表盘
- 区分无法直接解决的重力问题和可以动手设计的真问题
- 澄清工作观、人生观、心流时刻和能量模式
- 识别锚问题、卡住的前提和回避反馈的循环
- 生成三个平等有效的五年奥德赛计划
- 把人生方向落到低成本原型行动
- 最终产出一份温暖、犀利、可执行的《个人人生设计蓝图》

## 安装

使用 Skills CLI 安装：

```bash
npx skills add linshaolie/life-design-blueprint-skill --skill life-design-blueprint -g
```

只安装到 Codex：

```bash
npx skills add linshaolie/life-design-blueprint-skill --skill life-design-blueprint -g -a codex
```

## 使用

安装后可以显式调用：

```text
使用 $life-design-blueprint 帮我做一次人生设计访谈，并最后产出《个人人生设计蓝图》。
```

也可以用英文调用：

```text
Use $life-design-blueprint to guide me through a life design conversation.
```

这个 skill 是刻意设计成多轮对话的。它会一次只问一个聚焦问题，简短回应用户的答案，然后继续追问。素材不足时，它不会急着输出最终报告。

## Skill 信息

- Skill 名称：`life-design-blueprint`
- Skill 路径：`skills/life-design-blueprint/SKILL.md`
- 默认语言：用户用中文时默认中文回答
- 输出：多轮访谈后的《个人人生设计蓝图》

## 仓库结构

```text
skills.sh.json
skills/life-design-blueprint/SKILL.md
skills/life-design-blueprint/agents/openai.yaml
```

这个结构用于兼容 skills.sh 索引和 Skills CLI 安装。

## 发布说明

`skills.sh.json` 只控制仓库在 skills.sh 上的展示方式，不影响 CLI 安装，也不改变 skill 本身内容。

GitHub 仓库发布后，用户可以这样安装：

```bash
npx skills add linshaolie/life-design-blueprint-skill --skill life-design-blueprint -g
```

## 许可证

公开发布前建议选择一个许可证。MIT 是开源 skill 常见的默认选择。
