---
description: Codex fusion review for THIS project. /boost or /boost thread = persistent review, /boost fresh = stateless, /boost off = off (keeps thread), /boost reset = new thread, /boost once = one-shot manual review (no hook, no state change), /boost ultra = one-shot multi-model pipeline (Codex finds → Opus validates → main loop synthesizes). Off by default, per-directory, persists across sessions.
argument-hint: [off|fresh|thread|reset|once|ultra]
allowed-tools: Bash(mkdir:*), Bash(printf:*), Bash(rm:*), Bash(codex:*)
---
!`case "$ARGUMENTS" in off) rm -f .claude/BOOST_ON && echo "Boost OFF for $(pwd) — Codex only when deliberately invoked. Thread kept; /boost thread later resumes it.";; fresh|stateless) mkdir -p .claude && printf fresh > .claude/BOOST_ON && echo "Boost FRESH for $(pwd) — every substantive turn, fresh Codex each turn (max adversarial, no memory).";; reset|new) rm -f .claude/.boost_sid && echo "Boost thread RESET for $(pwd) — next thread review starts a brand-new Codex session (mode unchanged).";; once) echo "BOOST_ONCE";; ultra) echo "BOOST_ULTRA";; *) mkdir -p .claude && printf thread > .claude/BOOST_ON && echo "Boost THREAD for $(pwd) — every substantive turn, one persistent Codex session; resumes the prior thread if there is one.";; esac`

If the line above is exactly `BOOST_ONCE`, run ONE on-demand Codex review now, then stop (do not enable boost or start a thread):

1. Take my most recent substantive response (the work just before this command).
2. Run a fresh, stateless review, passing that response on stdin as the draft:
   `codex exec -s read-only --skip-git-repo-check -o <tmpfile>` with this prompt —
   "You are a second model reviewing a draft from Claude working in THIS repo (read files to check claims). Be terse. Flag ONLY real correctness bugs, wrong assumptions, broken commands, or missing edge cases that would bite. Skip style. If the draft is sound, reply with exactly: LGTM\n\n=== DRAFT ===\n<my latest response>"
3. Read the verdict from the tmpfile, show it to me, then reconcile: fix what Codex got right, push back in one line on what it got wrong. If LGTM, just say so.

If the line above is exactly `BOOST_ULTRA`, run ONE multi-model review of my most recent substantive response, then stop (no boost state change). This formalizes the hand-run "run-1/run-2 Opus validator" ritual:

1. **Draft** = my most recent substantive response (the work just before this command).
2. **FIND (Codex, fresh + stateless):** same command shape as the `once` flow (`codex exec -s read-only --skip-git-repo-check -o <tmpfile>`), but the prompt asks for a NUMBERED findings list: real correctness bugs, wrong assumptions, stale source-of-truth claims, broken commands, missing proof. "If genuinely clean, reply exactly: LGTM."
3. **VALIDATE (one Opus subagent via the Agent tool, model "opus"):** pass it the draft plus the numbered CODEX_REVIEW findings. Instructions verbatim: "Do NOT perform a fresh general review. For each numbered finding, verdict CONFIRMED / REFUTED / UNVERIFIABLE against the actual repo — read the files, cite file:line, one line of reasoning each. State explicit agreement or disagreement; never split the difference."
4. **SYNTHESIZE (yourself, in the main loop — never delegate synthesis):** verdict first. Merge only CONFIRMED findings and fix or answer them; push back in one line each on REFUTED items; name UNVERIFIABLE ones as open blind spots with the check that would close them. If nothing survives, say exactly that.

One Codex call + one Opus subagent per invocation (fits model-routing's ≤1-Opus-verifier cap). Want a second independent round? Run /boost ultra again — each invocation is fresh.

Otherwise, the change above is already applied to this project only. Relay that one-line result to me and do nothing else.
