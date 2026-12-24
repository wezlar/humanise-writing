# humanise-writing

A skill that rewrites drafts (CVs, blog posts, emails, LinkedIn posts, docs) so they read like a person wrote them, not an AI.

It's based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide from WikiProject AI Cleanup. It was last checked against that page on 24 December 2026.

There are two files, both plain markdown, so any AI tool can use them:

- [`SKILL.md`](SKILL.md) has the instructions and the checklist of AI tells.
- [`voice.md`](voice.md) describes how I write, based on the posts on [my blog](https://www.deanpugh.com). If you're not me, replace it with notes on your own writing.

## Use it with Claude (claude.ai)

1. Build the package from the repo folder:
   ```sh
   git archive --prefix=humanise-writing/ -o humanise-writing.zip HEAD SKILL.md voice.md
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

First delete the frontmatter, which is the block between the two `---` lines at the top of `SKILL.md`. Only Claude uses it. Then add the contents of `voice.md` to the end, as most of these tools won't open a second file. After that:

| Tool | Where to put it |
| --- | --- |
| ChatGPT | Paste into a custom GPT's instructions or a Project's instructions |
| Gemini | Paste into a Gem's instructions |
| Cursor | Save as `.cursor/rules/humanise-writing.md` |
| GitHub Copilot | Save as `.github/copilot-instructions.md`, or add to an existing one |
| Anything else | Paste at the start of a chat: "Follow these rules when I ask you to humanise text." |

## Updating

The Wikipedia page changes as new models appear. To refresh the skill:

1. Read the latest version of the page, plus its [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style) and [Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup) subpages, [Signs of AI use in comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments) and the [talk page](https://en.wikipedia.org/wiki/Wikipedia_talk:Signs_of_AI_writing).
2. Compare them with `SKILL.md`. Add new tells, and take out any that Wikipedia has withdrawn. The page history shows what changed since the revision noted in `SKILL.md`.
3. Only use what you can see on the rendered page. In December 2026 it had a made-up sign hidden from human readers, probably as bait for tools like this one.
4. Update the "Last checked" date and revision at the top of `SKILL.md`, and the date in this file.
5. Commit and push, then re-upload the zip to claude.ai.

To refresh `voice.md`, use posts you wrote without AI help. Older ones are safest.
