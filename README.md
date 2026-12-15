# humanise-writing

A skill that rewrites drafts (CVs, blog posts, emails, LinkedIn posts, docs) so they read like a person wrote them, not an AI.

It's based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide from WikiProject AI Cleanup. It was last checked against that page in December 2026.

All the instructions live in [`SKILL.md`](SKILL.md). It's plain markdown, so any AI tool can use it.

## Use it with Claude (claude.ai)

1. Build the package from the repo folder:
   ```sh
   zip humanise-writing.zip SKILL.md
   ```
2. In claude.ai, open Settings and find the Skills section (usually under Capabilities).
3. Upload `humanise-writing.zip`.

Ask Claude to "humanise this" or "make this sound less like AI" and it will use the skill.

## Use it with Claude Code

Clone the repo straight into your skills folder so it's available in every project:

```sh
git clone https://github.com/wezlar/humanise-writing.git ~/.claude/skills/humanise-writing
```

To update it later, run `git pull` in that folder.

For a single project, clone it into that repo's `.claude/skills/humanise-writing` folder instead.

## Use it with other AI tools

First delete the frontmatter, which is the block between the two `---` lines at the top of `SKILL.md`. Only Claude uses it. Then:

| Tool | Where to put it |
| --- | --- |
| ChatGPT | Paste into a custom GPT's instructions or a Project's instructions |
| Gemini | Paste into a Gem's instructions |
| Cursor | Save as `.cursor/rules/humanise-writing.md` |
| GitHub Copilot | Save as `.github/copilot-instructions.md`, or add to an existing one |
| Anything else | Paste at the start of a chat: "Follow these rules when I ask you to humanise text." |

## Updating

The Wikipedia page changes as new models appear. To refresh the skill:

1. Read the latest version of the page.
2. Compare it with `SKILL.md` and add any new tells.
3. Update the "Last checked" date at the top of `SKILL.md`.
4. Commit and push, then re-upload the zip to claude.ai.
