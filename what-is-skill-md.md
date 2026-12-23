---
layout: default
title: "What Is SKILL.md? The One File That Teaches Claude a Job"
description: "What is SKILL.md: required fields, a complete example, where the file goes, how to write a description that works, and mistakes that stop a skill from opening."
permalink: /what-is-skill-md/
image: https://uskotoivo81-netizen.github.io/assets/covers/what-is-skill-md-cover.jpg
---

# What Is SKILL.md? The One File That Teaches Claude a Job

![Small white robot reads a one-page instruction sheet with a magnifying glass](https://uskotoivo81-netizen.github.io/assets/covers/what-is-skill-md-cover.jpg)

What is SKILL.md? It is a plain text file that teaches Claude one job: when to do it, in what order, and what to give back. It has two required lines at the top, `name` and `description`, and ordinary instructions below them. In this note we take apart a working file that reports which pages are in Google, using [en.speedyindex.com/google-index-checker/](https://en.speedyindex.com/google-index-checker/) as the data source. SpeedyIndex is our service; the format works the same with any other tool or with none.

## What does a SKILL.md file look like?

Here is a complete one. Nothing is missing.

```markdown
---
name: check-index-status
description: Check whether pages are in the Google index and report the result. Use when the user pastes URLs and asks if they are indexed, missing from Google, or not showing up in search.
---

1. Collect the URLs. Remove duplicates and anything that is not a full address.
2. Say how many URLs will be checked and that the check uses the account balance. Wait for a yes.
3. Run the check with the connected index checker and read the report when it is ready.
4. Reply with a table: URL, indexed or not, next step.
5. If no checker is connected, say so. Never guess the status of a page.
```

The part between the two `---` lines is called frontmatter. Claude sees it before anything else. The numbered steps are read only after Claude decides the skill fits the request.

## Which fields can you use?

The format is an open standard, [Agent Skills](https://agentskills.io/specification), so the same fields work outside Claude too.

| Field | Required | What to put there |
|---|---|---|
| `name` | yes | Lowercase letters, numbers and hyphens, up to 64 characters. Must match the folder name |
| `description` | yes | What the skill does and when to use it, up to 1,024 characters |
| `license` | no | A license name or a pointer to a license file |
| `compatibility` | no | What the skill needs to run, up to 500 characters |

Claude Code reads some extra fields of its own. If you want the file to work in other assistants, stay with the ones in the table.

## Why does the description matter more than the steps?

Because Claude reads only the description when it decides whether to open the skill. Perfect steps behind a vague description never run.

- **Weak:** "Helps with SEO." It names a field, not a situation.
- **Better:** "Checks Google indexing." It names the job but not the words people use.
- **Good:** "Check whether pages are in the Google index. Use when the user pastes URLs and asks if they are indexed or missing from Google."

A quick way to write a good one: list five ways a colleague would ask for this job, then fit the shared words into two sentences.

## Where does the file go?

The file always sits in its own folder, and the folder has the same name as the skill:

```text
check-index-status/
  SKILL.md
```

- **For yourself in Claude Code:** `~/.claude/skills/check-index-status/SKILL.md`
- **For one project:** `.claude/skills/check-index-status/SKILL.md` inside the project
- **For the Claude app:** zip the folder itself, not the file inside it, and upload the archive on the Plugins page

A SKILL.md lying loose at the top of the ZIP is not recognized. This is the most common upload mistake.

## What should stay out of SKILL.md?

1. Passwords and API keys. Everyone who gets the skill gets the file.
2. Long reference material. Keep the file under 500 lines and move the rest to a `references/` folder next to it.
3. Rules for every chat. Those belong in your personal or project instructions, because a skill opens only when a task matches.
4. A second job. If your one-sentence summary needs "and also", make two skills.

## Does a skill bring in live data?

No. A skill is instructions. Live data comes from a connector, and the skill tells Claude how to use it. In the example above the steps live in SKILL.md, while the check itself runs through the connection described on the [SpeedyIndex](https://en.speedyindex.com/mcp/) page. Without a connector, step 5 makes Claude say so instead of inventing an answer.

## How do you check the file before using it?

Send three requests in a new chat: one that should open the skill, one that should not, and one with bad input, such as an empty list. If the first one fails, rewrite the description. If the second one opens the skill, the description is too broad. Then read the third answer: a good skill asks for what is missing.

*Checked on 23 December 2026 against the Agent Skills specification and the Claude documentation. Claude is a trademark of Anthropic. SpeedyIndex is an independent service.*
