# dsh-apple-design

**A reference implementation of one specific problem: how to let an AI coding agent use a proprietary knowledge base you are not allowed to copy.**

This repo is deliberately thin. That is the point — and it is the transferable part.

---

## The problem this pattern solves

You have 120 pages of internal design standards, or a vendor SDK corpus, or an industry spec. You want Claude, Cursor, or your own agent to follow it.

The obvious move — paste the documents into a system prompt, or vendor them into the repo — fails for three reasons:

1. **Licensing.** Apple's HIG text is Apple's. Many vendor docs forbid redistribution. An internal spec may be under NDA.
2. **Staleness.** Vendored copies silently drift from the upstream source. Six months later nobody knows which version the agent is quoting.
3. **Size.** 123 pages do not fit in a context window, and stuffing them in degrades every other task.

So the corpus cannot be bundled, cannot be frozen, and cannot be inlined. It has to be **referenced** — read from wherever the user legitimately installed it, on demand, one page at a time.

That is what this plugin does, and the shape of the solution generalizes to any restricted corpus.

---

## What it actually does

At load time it reads a locally installed `apple-design` skill (`SKILL.md`) and registers it inside DeepSeek Harness. If the skill is absent it registers an install-instruction bootstrap instead of failing.

It then exposes three **read-only** tools over the reference corpus:

| Tool | Purpose |
|---|---|
| `apple_design_pages` | List installed HIG reference pages |
| `apple_design_hig` | Read one page by filename |
| `apple_design_index` | Read `hig-lookup.md` |

The agent routes: index → relevant page → grounded review. It never receives the whole corpus.

**Corpus location** — resolved in this order:

```text
1. $APPLE_DESIGN_SKILL_DIR, if set
2. ~/.dsh/skills/apple-design
```

Nothing is copied into this repository. Nothing is re-licensed.

---

## The five constraints that make it compliant

These are the design decisions worth stealing. Each one closes a specific failure mode:

| Constraint | Failure mode it prevents |
|---|---|
| **Read-only tools** — no write, no delete | An agent "helpfully" rewriting your source-of-truth docs |
| **Filename allow-list** — `^[a-z0-9][a-z0-9-]*\.md$`, not a path | Path traversal (`../../.ssh/id_rsa`) and execution of arbitrary files |
| **200 KB per-page cap** | A single giant file exhausting the context window or the process |
| **No shell, no network** | The knowledge-reader becoming an exfiltration channel |
| **Bootstrap on absence** — no install instructions in a crash | A broken plugin that fails opaquely instead of telling you what to do |

The result is a tool surface with exactly one capability: *read a known-good page of text*. There is no second capability to abuse.

---

## Repointing it at your own corpus

The pattern is not Apple-specific. To adapt it:

1. Put your corpus in a directory, one topic per markdown file, with a lookup index file.
2. Replace `skillRoot()` with your path resolution (`$YOUR_DOCS_DIR` → default location).
3. Keep the filename regex. It is the security boundary — do not relax it to allow subdirectories.
4. Keep the byte cap.
5. Write your index file so the agent can *route before it reads*. Routing is what makes a 123-page corpus usable in a 200K window.
6. Point `registerSkill` at your own `SKILL.md` describing when the skill applies.

That is a few hundred lines, most of it error handling.

---

## Install

```bash
npx skills add dickwu/apple-design-skill
dsh plugin --profile web add github:mycroft-sherlock/apple-design
```

Custom corpus location:

```powershell
$env:APPLE_DESIGN_SKILL_DIR = "C:\path\to\apple-design"
```

## Use

```text
用 apple-design 审查这个页面：
- iOS 风格
- 侧边栏 + 详情
- 暗色模式
- 表单校验
先给 HIG 依据，再给修改建议。
```

---

## Status

```text
Wrapper code:      MIT
Upstream skill:    not bundled (upstream has no LICENSE file)
Apple HIG text:    not bundled, not re-licensed
Tests:             4/4 passing
Node:              >= 18
Registry:          dsh.pub not listed; discovered via GitHub topic
```

Verified in this repo: the tools return page text, reject filenames outside the allow-list, and refuse files above the size cap. The absence path returns the bootstrap text rather than throwing.

---

## Work with me

If you have a restricted corpus — internal standards, vendor docs, an NDA-bound spec — and want an agent to follow it without copying it, this pattern is the starting point. I build the adapted version: corpus routing, index design, tool surface, access controls, and the eval set that proves the agent actually cites the right page.

→ **zqc080224@outlook.com**

---

## Credits

```text
apple-design skill: dickwu
https://github.com/dickwu/apple-design-skill

Apple Human Interface Guidelines: Apple Inc.
https://developer.apple.com/design/human-interface-guidelines/
```

Not affiliated with or endorsed by Apple Inc. or the upstream author.

## License

MIT for this wrapper only. The upstream skill and Apple HIG text remain under their own terms.
