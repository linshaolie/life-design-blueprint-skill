# Life Design Blueprint Skill

A Codex / agent skill for multi-turn life-design conversations.

This skill applies Stanford d.school-style life design, Odyssey Planning from *Designing Your Life*, flow theory, and positive psychology. It helps users treat their current life as a design project: something that can be reframed, prototyped, tested cheaply, and iterated over time.

## What It Helps With

- Assessing four life dashboards: health, work, play, and love
- Separating gravity problems from designable problems
- Clarifying workview, lifeview, flow moments, and energy patterns
- Identifying anchors, stuck assumptions, and avoidance loops
- Generating three equally valid five-year Odyssey Plans
- Turning life direction into low-cost prototype actions
- Producing a warm, incisive Personal Life Design Blueprint

## Install

Install with the Skills CLI:

```bash
npx skills add YOUR_GITHUB_USERNAME/life-design-blueprint-skill --skill life-design-blueprint -g
```

Install for Codex only:

```bash
npx skills add YOUR_GITHUB_USERNAME/life-design-blueprint-skill --skill life-design-blueprint -g -a codex
```

## Usage

After installation, invoke the skill explicitly:

```text
Use $life-design-blueprint to guide me through a life design conversation.
```

Example for a Chinese-language session:

```text
Use $life-design-blueprint in Chinese to guide me through a life design interview and produce my personal blueprint.
```

The skill is intentionally conversational. It asks one focused question at a time, reflects briefly on the user's answer, then continues. It should not rush into a final report until enough material has been gathered.

## Skill Details

- Skill name: `life-design-blueprint`
- Skill path: `skills/life-design-blueprint/SKILL.md`
- Default language behavior: respond in Chinese when the user writes in Chinese
- Output: a Personal Life Design Blueprint after a multi-turn interview

## Repository Structure

```text
skills.sh.json
skills/life-design-blueprint/SKILL.md
skills/life-design-blueprint/agents/openai.yaml
```

This layout is intended for compatibility with skills.sh indexing and the Skills CLI.

## Publishing Notes

`skills.sh.json` controls how the repository is displayed on skills.sh. It does not affect CLI installation or the content of the skill itself.

After publishing this repository to GitHub, users can install it with:

```bash
npx skills add OWNER/REPO --skill life-design-blueprint -g
```

Replace `OWNER/REPO` with the actual GitHub repository path.

## License

Choose a license before public release. MIT is a common default for open skills.
