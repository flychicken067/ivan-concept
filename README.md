**English** | [中文](README.zh-CN.md)

# ivan-concept

Conceptual surgery — dissolve any vague business statement into the precise question it was actually asking. Built on Wittgenstein's language games, Zhuangzi's perspectivism, and the Tao Te Ching's inversion logic.

**Philosophy:** Every bad decision has a vague concept upstream. Operate on the concept before you operate on the decision.

## What You Get

For any fuzzy statement, the skill produces:

- **Language game test** — in what specific situation does this word/phrase actually mean something?
- **Precision test** — is this statement falsifiable? If not, what does it actually say?
- **Three-angle scan** — from which perspective is this true? From which is it false?
- **Inversion check** — does the opposite of this statement contain a deeper truth?
- **Surgical output** — one precise question that replaces the original vague statement

See [`examples/sample-surgery.md`](examples/sample-surgery.md) for a complete real output.

## The Four Tools

| Tool | Source | Function |
|------|--------|----------|
| Language game knife | Wittgenstein, *Philosophical Investigations* | In what concrete context does this have meaning? |
| Precision knife | Wittgenstein, *Tractatus Logico-Philosophicus* | Can this be falsified? If not, what is it saying? |
| Perspective knife | Zhuangzi | From which angle is this true / false? |
| Inversion knife | Tao Te Ching | What does the opposite reveal? |

## Quick Start

```bash
git clone https://github.com/flychicken067/ivan-concept.git ~/.claude/skills/ivan-concept
```

In Claude Code:
```
/ivan-concept

"[any vague statement — AI transformation / digital empowerment / strategic AI]"
```

## Trigger Words

Run this skill whenever you encounter:
- 战略 / 赋能 / 转型 / 颠覆 / 生态 / 数字化
- "AI will change everything"
- Any sentence where you can't immediately name the measurable indicator

## Pipeline Position

```
ivan-concept → ivan-antifragile → ivan-judge
  [run first]
```

ivan-concept runs before all other frameworks. If the input is vague, everything downstream is built on sand.

Part of the **ivan-\*** skill family. See also: [ivan-article](https://github.com/flychicken067/ivan-article), [ivan-enterprise](https://github.com/flychicken067/ivan-enterprise), [ivan-finance](https://github.com/flychicken067/ivan-finance), [ivan-antifragile](https://github.com/flychicken067/ivan-antifragile), [ivan-judge](https://github.com/flychicken067/ivan-judge)

## License

MIT
