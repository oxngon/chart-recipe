# Chart Recipe

A portable [Agent Skill](https://agentskills.io/) that turns a recipe into a printable, left-to-right chart: ingredients on the left, cooking steps in boxes that merge where ingredients come together.

## Install

Copy the [`chart-recipe` folder](chart-recipe/) into your agent’s personal skills directory, keeping the folder name:

| Agent | Resulting path | Invoke |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/chart-recipe/SKILL.md` | `/chart-recipe` |
| [Codex](https://developers.openai.com/codex/build-skills) | `~/.agents/skills/chart-recipe/SKILL.md` | `$chart-recipe` |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | `~/.hermes/skills/chart-recipe/SKILL.md` | `/chart-recipe` |

If your assistant has no skill loader, paste the contents of [`SKILL.md`](chart-recipe/SKILL.md) into the conversation and ask it to follow them. The skill requires no scripts, packages, or separate API key. Reading URLs, inspecting photos, and saving files depend on the tools your agent has.

## Try it

> Use chart-recipe to turn the recipe below into a printable HTML chart. Keep my quantities and units exactly as written.

Paste your ingredient list and directions after the prompt. If your agent returns HTML inline, copy it into a `.html` file, open it in a browser, and use **Print** to print or save as PDF.

The tabular recipe format was devised by [Michael Chu at Cooking for Engineers](https://www.cookingforengineers.com/article/29/Recipe-Summaries-Standards-and-Microsoft).
