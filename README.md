# boost

A one-file Claude Code slash command that runs a **second model as an
adversarial reviewer** of the first one's work — because a single model can't
see its own blind spots, and it's confidently wrong often enough to matter.

After Claude finishes a substantive turn, `boost` hands that output to Codex
(and, at the top tier, an Opus validator) to review against the *actual repo*,
not just the chat. Real bug → Claude has to reconcile before the turn ends.
Weak nitpick → Claude pushes back. A second opinion you argue with, not obey.

## Modes

| Command | What it does |
|---|---|
| `/boost` or `/boost thread` | Persistent: every substantive turn, one continuous Codex review session (resumes the prior thread). |
| `/boost fresh` | Every turn, a fresh stateless Codex review — maximally adversarial, no memory. |
| `/boost once` | One on-demand review of the last response, then stop. No state change. |
| `/boost ultra` | One-shot multi-model pipeline: **Codex finds → Opus validates each finding → main model synthesizes** only the confirmed ones. |
| `/boost off` | Stop reviewing (keeps the thread; `/boost thread` resumes it). |
| `/boost reset` | Start a brand-new Codex session next time. |

Off by default, per-directory, persists across sessions via a `.claude/BOOST_ON`
marker.

## The design choices that make it useful

- **Read-only sandbox.** The reviewer runs `codex exec -s read-only` — it can
  read the whole repo to check claims but can't touch anything.
- **It reviews against the repo, not the transcript.** The point is to catch
  claims that *look* right in chat but don't hold against the actual code.
- **It's allowed to say nothing.** "If the draft is sound, reply exactly:
  LGTM." A reviewer that cries wolf is one you stop reading — staying quiet on
  correct code is a feature.
- **`ultra` caps cost honestly.** One Codex find + one Opus validator per run.
  The validator only rules CONFIRMED / REFUTED / UNVERIFIABLE per finding and
  cites `file:line`; the main model merges only the confirmed ones. Cross-model
  validation beats either model alone, but it costs minutes — so it's
  deliberate, never auto-attached to every turn.

## Install

Drop [`boost.md`](boost.md) into `~/.claude/commands/` (global) or
`.claude/commands/` (one project). Requires the [Codex
CLI](https://github.com/openai/codex) on your PATH and, for `ultra`, a
Claude Code environment with the Agent tool. Then `/boost` in any repo.

## Does it actually catch anything?

Companion benchmark: **[minibench](https://github.com/Neclode/minibench)** — a
set of synthetic bugs in code that *looks* correct, used to test whether this
kind of review earns its keep (and to keep the honest negative results, too).

MIT.
