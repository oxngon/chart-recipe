# Chart Recipe

A portable [Agent Skill](https://agentskills.io/) that turns a recipe into a printable, left-to-right chart: ingredients on the left, cooking steps in boxes that merge where ingredients come together.

![Stuffing muffins recipe chart with ingredients on the left and merged cooking steps leading to baking on the right](format.jpeg)

## Install

```bash
npx skills add oxngon/chart-recipe --skill chart-recipe
```

The [Skills CLI](https://github.com/vercel-labs/skills) lets you choose which agents to install it for. Run it from your project, or add `-g` to install for your user across projects. The installer requires Node.js 22.20 or later; the skill itself does not require Node.js.

You can also ask your agent:

> Install the `chart-recipe` skill from https://github.com/oxngon/chart-recipe for this project. Use my agent’s documented skill directory.

### Manual installation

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

## Recipe resources

- [RecipeTables](https://recipetables.com/recipes) — browse recipes already formatted as tables.
- [rcpbx](https://github.com/dnilgis/rcpbx) — a curated recipe collection with a [structured JSON API](https://rcpbx.com/api/). Recipe data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Open Recipe Corpus](https://github.com/rippy1911/open-recipe-corpus) — structured Polish and English recipes with per-recipe source credits. Recipe data is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); see the corpus’s [attribution guide](https://github.com/rippy1911/open-recipe-corpus/blob/main/ATTRIBUTION.md).

The tabular recipe format was devised by [Michael Chu at Cooking for Engineers](https://www.cookingforengineers.com/article/29/Recipe-Summaries-Standards-and-Microsoft).

## License

The skill and README are available under the [MIT License](LICENSE). The reference image is provided as a visual example. Linked recipes and datasets are governed by their own terms.
