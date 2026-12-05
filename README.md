**English** | [Русский](README.ru.md) | [中文](README.cn.md)

# mercurius-skill-context-compact

A built-in skill of [Mercurius](https://github.com/opencck/mercurius): the template of the summary written when a
conversation reaches its compaction threshold. The body of `SKILL.md` is the instruction the summarizing model gets:
the sections of the summary (the latest open request, goal, constraints, numbered actions with their tools, work in
progress, blockers, errors and fixes, decisions, resolved questions, files, the next step, key context, unverified
guesses) and the rules (keep exact values, invent nothing, hide secrets, do not repeat the user's messages, update the
earlier summary instead of rewriting it, take the next step only from the plan or the request).

The text of the skill is in Russian, the agent's default language; the summary is written in the language of the
user's messages.

## Contents

| File | What it is |
|------|------------|
| `SKILL.md` | The sections and rules of the summary |
| `BRIEF.md` | The specification of this repository (in Russian) |

## Use

The skill is a submodule `skills/context-compact` of Mercurius. At the start the application reads its `SKILL.md`
and uses the body as the instructions of the summary; without the submodule it falls back to its built-in text. The
agent also sees the skill in its catalog and can read what a compaction keeps.

## License

[MIT](LICENSE)
