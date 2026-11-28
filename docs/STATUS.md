# Status

Read this first. It says what is done, what is next and what is waiting on Amen. Update it at the end of every phase.

Last updated: 28 Nov 2026, end of Phase 0.

## Done

**Phase 0: repository set up (28 Nov 2026).**

- Created `AGENTS.md` (standing instructions), `CLAUDE.md` and `.cursor/rules/agents.mdc` (pointers to `AGENTS.md`), `README.md`, `docs/HANDOFF.md`, `docs/HANDOFF-ADDENDUM-2026-11-28.md`, this file, `tests/` with the prompts, rubrics and a results template, `.gitignore` and `.env.example`.
- The repository was not empty as the handoff said: `main` had one starting commit (81e49f4) with a one-line `README.md`. That commit is kept; the README was expanded.
- Nothing is deployed, no cloud resources exist, no secrets are anywhere, and no money has been spent.

## Confirmed decisions

All start-up decisions are confirmed and recorded in `AGENTS.md` under "Confirmed decisions": Fly.io hosting, Anthropic direct with `claude-sonnet-5-5` pinned, $3 per person and $20 organization daily caps, admin amen.mashariki@gmail.com, sign-in by emailed link through Gmail SMTP, Strict, Isolated, `enforce`, no connectors, no Slack, slug `baltimore-lidar`, agent name "Lab Partner".

## Next: Phase 1, deploy for the administrator only

Run `qm init`, read the `deployment.md` it creates and follow it completely, ending with `qm check --live` passing and Amen signed in and getting a real reply. Fill in the layout and commands placeholders in `AGENTS.md` and `README.md`, and reconcile `.env.example` with QM's real value names.

## Waiting on Amen before Phase 1

1. **Anthropic API key.** Create a dedicated Anthropic Console workspace for this project, its API key and a monthly spend limit of about $150 (we walk him through it). The key goes only into `.env` or Fly.io secrets, never into chat or this repository.
2. **Fly.io sign-in.** He already has an account; the coding environment needs to be signed in to it.
3. **Fly.io monthly cost.** Get the exact figure for what QM's guide asks for, and his yes, before creating anything.

Later, not yet: a Gmail app password for sign-in emails (when we reach that step); the Family Setup Guide, field card and FAQ (Phase 3); two or three parent email addresses (Phase 6).

## Open questions

- None beyond the items above.
