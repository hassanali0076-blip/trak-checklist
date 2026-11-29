# Shared TRAK checklist

Read README.md before updating. The authoritative data is checklist.json on main.
Preserve stable task IDs and other contributors' updates. Never force-push.
Distinguish local implementation, distributed build, live backend, and phone acceptance.
Do not claim a fix is shipped or device-verified without evidence.
Use node scripts/check.mjs --write and node scripts/check.mjs before committing.
Review every public field for private data. Do not copy private TRAK diagnostics.
For data-only updates, push the validated data; the website fetches it without a rebuild.
Verify the published timestamp after pushing. Keep private handoffs synchronized.

Every completion, review, and status report must include concrete next steps:
what remains, who owns the next action, and any separate approval or verification
gate. Do not end with findings or test counts alone. Carry this requirement into
delegated briefs and handoffs. Distinguish local changes, reviewed work,
publication, distributed builds, live behavior, and phone acceptance.

## Paid CI and cloud runs (HARD RULE for every agent and every account; Aadam, 29 Nov 2026)

GitHub Actions minutes, cloud builds and paid evals cost real money. On 29 Nov 2026 agents started 104 Actions
runs in one day and spent $40.69. Every agent (Claude, Codex, Gemini, Cursor or any other), on any account or
machine, follows these rules in this repo:

1. **Only the lead (orchestrator) starts a paid run**: an Actions dispatch or rerun, a cloud build or a paid eval.
   Helpers, lanes and subagents never start one. They run free local checks and report "ready for a paid run".
2. **One run per PR, at its final head, after the review passes.** Do not run on intermediate commits. Do not
   rerun to get a green result (find the cause first). Do not start a run that you will cancel.
3. **Merge one PR at a time**, so that a merge does not make the finished runs of other PRs stale. Skip a suite
   whose inputs did not change (for example, no phone code changed: carry the phone result forward).
4. **Check the spend before every run** with the repo's spend script if it has one (TRAK:
   `~/trak-session-artifacts/gh-budget/spent.sh`, which stops at $40). Report the spend to Aadam with each
   merge batch. Stop and ask Aadam before you go past the budget he set.
5. **A job that never starts** (zero steps, "spending limit" or "payment failed") is a billing block, not a test
   result. Do not retry it. Tell Aadam.
6. **Do not add or change a workflow** so that it runs more often (new triggers, schedules, bigger runners or a
   larger matrix) without Aadam's go.
