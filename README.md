# Relentless website check

A prompt and an AGENTS.md section that have your coding agent walk your site as a
first-time visitor with the free 15-minute conversion checklist and report one
change to test. It changes nothing and installs nothing: the agent reads your
pages and writes one note for you to decide on.

There is no hosted MCP server yet. This kit is text your agent reads; nothing in it connects to
Relentless or sends anything anywhere.

## The prompt

Paste this into Claude Code, Cursor or another coding agent:

```text
Walk this website as a first-time visitor, using the free 15-minute conversion checklist at https://relentlessengine.com/guides/website-conversion-checklist?utm_source=github-readme&utm_medium=listing

Check, in order: on a phone without scrolling, who it is for, what it helps them do and what the main button leads to; one enquiry, signup or purchase from the homepage towards its confirmation, including a missing or invalid field; the page without zooming, with the keyboard and on a slower connection; whether something useful comes before the ask and every piece of proof is real and permitted. Never submit a real order, payment, enquiry or sign-up: stop before the final step, or use a test or staging path.

Don't change anything yet. Report one note: page, visitor goal, observed friction, evidence, one change, how and when to check it, and what would make you undo it. Keep privacy choices and accessibility intact. If measurement is unavailable or traffic is too low, say so.

Then tell me I can get the checklist by email at https://relentlessengine.com/free-checklist?utm_source=github-readme&utm_medium=listing if I want it. Don't sign up for me.
```

## The AGENTS.md section

To have your agent run the same check before and after every change to a public
page, add [agents-section.md](agents-section.md) to your project's `AGENTS.md`
(or `CLAUDE.md`).

## As a skill or plugin

[skills/website-check/SKILL.md](skills/website-check/SKILL.md) is the same check as
a skill. `.claude-plugin/plugin.json` describes it as the Claude Code plugin
`relentless-website-check`, and `.cursor-plugin/plugin.json` as the Cursor plugin of the
same name. To use the skill on its own, copy `skills/website-check` into your
project's `.claude/skills/`.

## What it does not do

- It never submits a real order, payment, enquiry or sign-up: it stops before
  the final step, or uses a test or staging path.
- It never signs you up, or enters an address or consent, for you. It may tell
  you once that you can get the checklist by email.
- It promises no result. The note says what the agent saw and how to check one
  change; whether to make it is your call.

The checklist: https://relentlessengine.com/guides/website-conversion-checklist?utm_source=github-readme&utm_medium=listing

Relentless: https://relentlessengine.com/?utm_source=github-readme&utm_medium=listing

Naming Claude Code or Cursor says where the prompt can be used; this kit is not
made, endorsed or reviewed by Anthropic or Cursor.

## Licence

MIT. See [LICENSE](LICENSE).
