# Agent Skills

A personal collection of reusable workflows for coding agents. Each skill is a standalone directory in the [Agent Skills format](https://agentskills.io/specification).

## Skills

- [write-natural-prose](skills/write-natural-prose/SKILL.md) drafts and revises prose for a specific reader and voice. Its editing checks draw on [Wikipedia's guide to signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## Install

Use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js and Git to list available skills and install by name.

```sh
npx skills add steelfeel-poly/agent-skills --list
npx skills add steelfeel-poly/agent-skills --skill write-natural-prose
```

Run the install command from the project that should use the skill. Add `--global` to make it available across projects, or `--agent codex` to target Codex.

In Codex, try `$write-natural-prose Draft a short team update from these notes. Keep the dates and the request for feedback.`

For an offline install from a local checkout, copy the entire skill directory into your agent's skill directory. For a Codex project, copy it into `.agents/skills/` at the project root.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with YAML frontmatter containing `name` and `description`. Match the folder name to the skill name and describe when an agent should select it. Keep referenced scripts or examples inside the same folder. Use portable paths and public examples so the skill works from a fresh checkout.

From the repository root, run `npx skills add . --list` to check discovery.
