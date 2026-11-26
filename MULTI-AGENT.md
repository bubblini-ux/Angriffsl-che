# Multi-Agent Plan: Ideen / Ideas

> **Status: just ideas for now.** Nothing here is scheduled, wired up, or running. Treat it as a scratchpad.

## Agents in play

| Agent | Where | Possible role |
|---|---|---|
| Claude (Termux / Debian PRoot) | local phone | Coordinator: writes lessons, keeps repos tidy, reviews other agents' output |
| Claude in Alpine | `alp` container | Lightweight repo chores: clone, README, commit, push |
| Kali Opus | `kal` container | Network diagnostics on the home LAN |
| Grok | SSH host `192.168.0.196` (Alpine) | Writing: bilingual blog pages |

## Ideen

1. **Lesson pipeline.** One agent drafts a new `lektionen/NN-*.py`, another checks it runs (`python3 -m py_compile`) and checks the German, and the coordinator commits it.
2. **Bilingual blog.** Grok on `.196` turns each lesson, or each `history-of-germany-vault` note, into a German/English HTML page. Possible style: a dramatic "dark lord" narrator voice (original writing, not quotes).
3. **Vault ↔ lessons link.** Vocabulary from the history vault (`Reich`, `Mauer`, `Vertrag`…) feeds Python exercises (dictionaries, quizzes, flashcards).
4. **Process vault.** An Obsidian vault on `.196` where each agent writes a short log of what it did, so runs can be compared.
5. **Hand-off convention.** Each agent writes a `STATUS.md` line (`date | agent | task | done/blocked`) instead of passing messages around.

## Open questions (later)

- Is `.196` reachable from every container (`rtunnel` / reverse SSH)?
- Which agent has push rights to `bubblini-ux/*`?
- Bluetooth project on `.196`: only on hardware you own. Scope it before any agent touches it.
