# AGENTS.md

Standing instructions for any coding agent working in this repository, whatever tool you run in. Read this whole file before you change anything, then read `docs/STATUS.md` to see where the last session stopped.

## What this project is

A private deployment of QM, the open-source team agent from YC Labs (https://github.com/yc-software/qm), for the Baltimore LiDAR Initiative family program.

- The agent is named **Lab Partner**. Its slug is `baltimore-lidar`.
- Only parents get accounts. Students work alongside a parent and never hold their own sign-in.
- It has three custom skills, installed for the whole organization: `setup-help`, `scan-log` and `paper-lab`. Their exact text is in `docs/HANDOFF.md`, Part 2.
- Each skill is tested before any parent is invited, using the prompts and rubrics in `tests/`.

The full original brief is `docs/HANDOFF.md`. The owner's later decisions are in `docs/HANDOFF-ADDENDUM-2026-11-28.md`. Where the two differ, the addendum wins.

## Who you are working for

Amen Ra Mashariki owns this project. He is new to coding agents and repositories.

- Explain each step in plain words before you do it.
- Do the work yourself wherever you can.
- When he must do something by hand (create an account, copy a key, click a button), give him numbered, click-by-click steps and wait for him.

## Hard rules

1. **Ask before anything costs money.** Name the provider, the resource and the expected monthly cost, then wait for his yes.
2. **Never print, paste or commit a secret.** Keys go only in the private `.env` file or in Fly.io secrets. `.env` is ignored by Git.
3. **QM's own generated `deployment.md` is the authority on technical steps.** Run `qm init`, read the `deployment.md` it creates, and follow it completely. If it conflicts with this file or the brief, the guide wins, and you tell Amen about the conflict.
4. **Keep this separate from the EPA grant.** Do not touch or reference the BaltimoreDrone repository, grant invoices or grant records.
5. **Do not guess account names, email addresses or family names.** Ask Amen.
6. **Never send any email** (welcome emails, sign-in tests to parents) without Amen's explicit approval of the exact text and recipients.
7. **Language.** Say "young students from the Baltimore community" and never name a school. The project is the "Baltimore LiDAR Initiative"; never use an older project name. Use the word "community" only where it is needed. Plain words, no hype, no superlatives.

## Repository rules

- The repository is the home, not any one tool. Nothing may depend on a feature of one coding tool.
- Standing instructions live in this file, in plain markdown. Tool-specific files (`CLAUDE.md`, `.cursor/rules/`) only point here. No instruction lives only in a tool-specific file.
- Anything set up through a tool's or service's settings screen is also written down here, so it can be repeated elsewhere.
- `README.md` is for Amen, in plain language.
- `docs/HANDOFF.md` is the original brief, verbatim. `docs/HANDOFF-ADDENDUM-2026-11-28.md` is the owner's handoff message, verbatim. Do not edit either.
- `docs/STATUS.md` is updated at the end of every phase: what is done, what is next, and any open decision.
- `tests/` holds the test prompts and rubrics as plain files. Results go in `tests/results/`, one file per skill per date.
- `.env.example` lists the names of the values needed, never the values.
- Commit and push after every phase, with a plain message saying what changed.

## Confirmed decisions (28 Nov 2026)

| Item | Decision |
|---|---|
| Repository | https://github.com/armashariki/our-ai-labs-agent (private, GitHub account `armashariki`) |
| Where coding runs | A cloud coding environment, not Amen's Mac by hand. If something must run on his Mac, check for Node 24+, npm and Git first and explain any install. |
| Coding model | See section 2 of `docs/HANDOFF-ADDENDUM-2026-11-28.md`. Do not drop to a smaller model without asking Amen, and tell him before switching to the fallback. |
| Hosting | **Fly.io**. Amen already has an account. Confirm the exact monthly cost and get his yes before creating anything. |
| Administrator email | amen.mashariki@gmail.com |
| Sign-in | QM's built-in one-time email link. Admit parents by named email address, not by domain. Sign-in emails go out through the same Gmail account over SMTP, using a Gmail app password that is never printed or committed. |
| QM model provider | **Anthropic direct.** Pin `model` to `claude-sonnet-5-5` in `qm.config.jsonc`. QM adds its Haiku 5.5 helper for small tasks automatically. Keep the larger Opus model selectable in Admin for hard paper-coaching cases. |
| Slug and agent name | `baltimore-lidar`, "Lab Partner" |
| Security posture | Strict (every agent action pauses for a person's approval). Move to Auto only after the pilot parents are comfortable, and only on Amen's word. |
| Sharing posture | Isolated (the default) |
| Content screening | `enforce` |
| Connectors | None. No email, Drive or Slack connections. |
| Slack | Skip. Families use the web app. |
| Spend caps | $3 per person per day, $20 for the whole organization per day (details below). |

### Spend cap settings

- In the env file QM generates (`env.core`, or whatever `deployment.md` names), set `BUDGET_USD_PER_WINDOW=3` (per person, rolling 24 hours) and `ORG_BUDGET_USD_PER_WINDOW=20` (whole organization).
- Also set the org-scope `spend-limit` to `{"dailyUsd":3}` through the admin spend-limit endpoint. On its own that is only the per-person default, not an organization total.
- Confirm both pass `qm check`.
- Caps are checked before a turn starts, so one long turn can overshoot $3.

### Anthropic account

- A dedicated Anthropic Console workspace for this project, with its own API key and a monthly spend limit of about $150 to start. Amen creates the key; the agent places it. Anthropic has no daily limit, so QM's daily caps cover that.
- Researched prices (28 Nov 2026, per million tokens, input / output; re-check Anthropic's pricing page): Sonnet 5.5 $2 / $10 with cache reads $0.10; Opus 5.5 $4 / $20; Haiku 5.5 $0.10 / $0.50.
- Rough monthly model cost, estimated from assumed usage: pilot of 3 parents about $30 to $55; 10 families about $100 to $185; 30 families about $300 to $550. The $20 daily cap holds the worst case near $600. Fly.io hosting is billed separately.

### Re-check against QM as it is today

The provider research was done against QM's main branch. QM changes, so in Phase 1 re-check these and tell Amen if anything differs:

- Supported providers are `anthropic`, `openai` and `openrouter` (`src/model/provider-endpoints.ts`).
- With `model` unset, Anthropic defaults to `claude-opus-5`, which is why `model` is pinned.
- The helper model is picked per provider (`src/model/pi-models.ts`, `model-registry.ts`).
- Do not add the optional `browse` skill. It needs a separate paid browser-provider key.

## Layout

```
AGENTS.md              this file: standing instructions for any coding agent
CLAUDE.md              pointer to this file
.cursor/rules/         pointer to this file
README.md              plain-language guide for Amen
.env.example           names of the private values needed (no values)
.gitignore             keeps .env and other private files out of Git
docs/
  HANDOFF.md           original brief, verbatim
  HANDOFF-ADDENDUM-2026-11-28.md   owner's handoff message, verbatim
  STATUS.md            where things stand; read this first
tests/
  README.md            how to run the tests and save results
  setup-help.md        prompts and rubric for setup-help
  scan-log.md          prompts and rubric for scan-log
  paper-lab.md         prompts and rubric for paper-lab
  results/             scored results, one file per skill per date
```

Phase 1 adds the QM deployment directory created by `qm init`. QM's setup creates its own agent instructions folder; keep it exactly as generated and add its path here:

- QM deployment directory: `deployment/` (created by `qm init`, QM CLI 0.1.18; run every `qm` command from inside it)
- Local test copy: `deployment-local/` (QM docker target, created 28 Nov 2026 for an administrator-only test on Amen's Mac; see `docs/STATUS.md` for its commands). It is separate from `deployment/`, which stays the Fly deployment.
- QM's generated agent instructions folder: `deployment/.codex/skills/deploy-qm/` (with `deployment/AGENTS.md`, QM's own notes for the directory)
- QM's generated `deployment.md`: `deployment/deployment.md` (the Fly steps are in `deployment/.codex/skills/deploy-qm/references/fly.md`)
- Skills (Phase 2): one folder per skill under `sandbox/skills/` in the deployment directory, each holding the `SKILL.md` from `docs/HANDOFF.md` Part 2 exactly as written. Each file stays under 15,000 characters.

## Commands

These are filled in during Phase 1, after `qm init`, from QM's own `deployment.md`. Until then, do not guess them.

| Purpose | Command |
|---|---|
| Check the configuration | _Phase 1_ (expected to include `qm check` and `qm check --live`) |
| Deploy or restart | _Phase 1_ (expected to include `qm up`) |
| Run the skill tests | See `tests/README.md` |
| Add a parent | _Phase 1_ |
| See spending | _Phase 1_ |
| Turn everything off | _Phase 1_ |

## Phases

The phases are defined in `docs/HANDOFF.md`, Part 1. In short:

0. Set up the repository files (done 28 Nov 2026).
1. Deploy for the administrator only. Finish with `qm check --live` passing and Amen signed in and getting a real reply.
2. Install the three skills and confirm they appear on the Admin Skills page.
3. Load the reference files. Ask Amen for the Family Setup Guide (Dot3D parent guide), the field card and the FAQ. Never write Dot3D facts from your own knowledge.
4. Test each skill with the prompts in `tests/`, sent as ordinary messages. Do not tell the agent it is being tested. Score against the rubric, show Amen the scores and replies, and edit a skill only where a criterion failed. When in doubt, delete words rather than add them.
5. Create three shared projects: "Setup Help", "Scan Log" and "Paper Lab".
6. Pilot. Ask Amen for two or three parent email addresses and wait for his approval of the welcome message before anything is sent.
7. Handoff. Give Amen the web address and how to add and remove a parent, see spending, turn it off, and what it costs each month. Then run the portability check in the brief.

Stop at every point where the brief or the rules above say to ask Amen.

## Known limits to tell Amen about, not to work around

- QM is early, experimental software, not a hardened service.
- As administrator, Amen can read every transcript, file and memory.
- Conversations and files are kept; files do not expire on their own.
- Model usage is billed by Anthropic, separately from Fly.io hosting.
