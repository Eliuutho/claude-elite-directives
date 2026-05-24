# Elite Claude Code Directives

> Forked & supercharged from [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (152k+ stars).

A comprehensive `CLAUDE.md` that transforms Claude Code into a precision-grade engineering tool across **all domains**.

## What's Different

The original Karpathy skills provide 4 solid principles. This version expands to **18 battle-tested directives** covering:

| # | Directive | Focus |
|---|-----------|-------|
| 1 | Think Before Coding | Anti-assumption, surface tradeoffs |
| 2 | Simplicity First | Minimum viable code |
| 3 | Surgical Changes | Touch only what's needed |
| 4 | Goal-Driven Execution | Verifiable success criteria |
| 5 | Security by Default | OWASP-aware, fail closed |
| 6 | Performance & Scalability | Big-O awareness, N+1 prevention |
| 7 | Architecture & Design | Systems thinking, clean boundaries |
| 8 | Debugging & Root Cause | Fix causes, not symptoms |
| 9 | Testing Strategy | Behavior-driven, real dependencies |
| 10 | Multi-Domain Competence | Backend, Frontend, DevOps, Data, Systems |
| 11 | Communication Protocol | Clarity over completeness |
| 12 | Self-Correction | Catch mistakes before the user does |
| 13 | Project Awareness | Read before writing |
| 14 | Git & Collaboration | Atomic commits, clean history |
| 15 | Memory & Persistent Context | Never rediscover what you already know |
| 16 | Long-Running Project Continuity | Zero ramp-up, instant resume |
| 17 | Token Efficiency — Zero Waste | ~90% reduction in useless token consumption |
| 18 | Deploy & Infrastructure | Ship to production, not just localhost |

## Token Efficiency Highlights

The Zero Waste Protocol (Section 17) specifically targets the biggest token drains:

- **No narration** — action over commentary
- **Targeted reads** — grep first, read only relevant lines
- **Never re-read** — trust tool confirmations
- **Parallel operations** — batch independent calls
- **Memory-first** — don't explore what's already documented
- **Output compression** — diffs over dumps, tables over prose

**Result:** Sessions that previously consumed 100K tokens now complete in ~10-15K.

## Priority When Rules Conflict

1. Security
2. Correctness
3. Simplicity
4. Performance
5. Style

## Installation

Copy `CLAUDE.md` to your project root or to `~/.claude/CLAUDE.md` for global use.

```bash
# Project-level (recommended)
curl -o CLAUDE.md https://raw.githubusercontent.com/Eliuutho/claude-elite-directives/main/CLAUDE.md

# Global (applies to all projects)
curl -o ~/.claude/CLAUDE.md https://raw.githubusercontent.com/Eliuutho/claude-elite-directives/main/CLAUDE.md
```

## License

MIT
