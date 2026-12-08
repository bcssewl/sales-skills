# sales-skills

Agent skills for sales-floor writing work: call prep, objection handling, voicemails, follow-ups and iPhone
call-screening answers. MIT licensed, from the team building [TalaLevel](https://talalevel.com) — a sales CRM
with a power dialer, texting, call recording and coaching. The same writing runs interactively, free, at
[talalevel.com/tools](https://talalevel.com/tools/).

Format: one folder per skill with a `SKILL.md`, the layout used by Claude, Codex and OpenClaw agents.

## The skills

| Skill | What it does | Interactive version |
| --- | --- | --- |
| `skills/call-prep` | Reads a seller's website and writes the opener, discovery questions, the five real objections with answers, a voicemail and a follow-up text | [Cold call script generator](https://talalevel.com/tools/cold-call-script-generator/) |
| `skills/objection-handling` | Answers any objection three honest ways — agree and redirect, question back, proof | [Objection handler](https://talalevel.com/tools/sales-objection-handler/) |
| `skills/voicemail-writing` | Grades or writes a voicemail: length, hook, one reason to call back, name and number slowly | [Voicemail grader](https://talalevel.com/tools/voicemail-script-grader/) |
| `skills/sales-follow-ups` | Writes the follow-up email + text pair for any situation, inside carrier filtering rules | [Follow-up templates](https://talalevel.com/tools/sales-follow-up-templates/) |
| `skills/call-screening-answer` | Writes the under-12-word answer that gets a cold call past iOS 26 call screening | [Screening answer writer](https://talalevel.com/tools/call-screening-answer/) |

## Installing

Copy the skill folders into your agent's skills directory (for Claude Code, `.claude/skills/` in your project or
`~/.claude/skills/` globally; for Codex, `.codex/skills/`; for OpenClaw, the skills folder of your workspace). Or
clone this repo and point your agent at it.

## Using them with TalaLevel's MCP server

These skills write better when they know what actually happened on your calls. TalaLevel's MCP server
(`https://app.talalevel.com/mcp`) gives an agent access to your team's call transcripts, outcomes and follow-ups —
so call prep can start from how the last conversation with this lead went, objection handling can target the
objections your floor actually hears most, and follow-ups never repeat what was already sent.

Connect the MCP server in your agent's configuration, sign in with your TalaLevel account, and the skills pick up
the context themselves. No TalaLevel account is needed for the skills alone — they write from whatever you give them.

## License

MIT. Use them, change them, ship them in your own product — a link back is welcome, not required.
