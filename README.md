# Agent Skills

A personal collection of reusable workflows for coding agents. Each skill is a standalone directory in the [Agent Skills format](https://agentskills.io/specification).

## Install

With Node.js and Git installed, use the [Skills CLI](https://github.com/vercel-labs/skills) to preview the collection and install the skills you need.

```sh
npx skills add steelfeel-poly/agent-skills --list
npx skills add steelfeel-poly/agent-skills --skill review-changes
npx skills add steelfeel-poly/agent-skills --skill draft-pull-request
```

Run the install command from the project that should use the skill. Add `--global` to make it available across projects, or `--agent codex` to target Codex.

For an offline install from a local checkout, copy the entire skill directory into your agent's skill directory. For a Codex project, copy it into `.agents/skills/` at the project root.

## Included skills

| Skill | When to use it | Example prompt |
| --- | --- | --- |
| [review-changes](skills/review-changes/SKILL.md) | Review a diff, branch, or pull request for actionable defects. | Review my working tree for bugs and regressions. |
| [draft-pull-request](skills/draft-pull-request/SKILL.md) | Turn a branch diff and verification results into a review-ready PR title and body. | Draft a PR for this branch against main. |

In Codex, type `$review-changes` or `$draft-pull-request` to invoke a skill directly.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with YAML frontmatter containing `name` and `description`. Match the folder name to the skill name and describe when an agent should select it. Keep referenced scripts or examples inside the same folder. Use portable paths and public examples so the skill works from a fresh checkout.

From the repository root, run `npx skills add . --list` to check discovery.
