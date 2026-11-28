# Lab Partner: the Baltimore LiDAR Initiative family agent

This repository holds everything for Lab Partner, a private AI agent for the families in the Baltimore LiDAR Initiative. It runs on QM, an open-source team agent from YC Labs.

Only parents get accounts. Young students from the Baltimore community use it alongside a parent and never have their own sign-in. Lab Partner has three skills:

- **Setup help:** gets a family unstuck with the scanning app, a program laptop or a session, using only the program's own guides.
- **Scan log:** records each scanning session, including the ones that failed, and reports counts.
- **Paper lab:** coaches students on the research paper and checks sources and numbers. It does not write their sections for them.

## Where things stand

See `docs/STATUS.md`. It always says what is done, what is next and what is waiting on you.

Right now (28 Nov 2026) only the repository files exist. Nothing is deployed and no money has been spent.

## What is in here

- `README.md`: this guide, for you.
- `AGENTS.md`: the standing instructions any coding tool reads first. If you switch tools, this is what makes the new one pick up where the old one stopped.
- `docs/STATUS.md`: where things stand.
- `docs/HANDOFF.md` and `docs/HANDOFF-ADDENDUM-2026-11-28.md`: your original brief and your later handoff message, kept word for word.
- `tests/`: the test messages and scoring sheets for each skill, and the saved results.
- `.env.example`: the names of the private values the agent needs. The values themselves never go in this repository.

## How to open this in a coding tool

1. Open the coding tool (for example Claude Code, or Cursor).
2. Point it at this repository: https://github.com/armashariki/our-ai-labs-agent
3. Type: "Read AGENTS.md and docs/STATUS.md, then tell me where things stand."

That one message is enough for any tool to get going.

## Commands you will use

These get filled in once the agent is deployed (Phase 1), from QM's own setup guide.

| What you want | Command |
|---|---|
| Check that everything is set up right | _after Phase 1_ |
| Start or restart the agent | _after Phase 1_ |
| Add a parent | _after Phase 1_ |
| Remove a parent | _after Phase 1_ |
| See spending | _after Phase 1_ |
| Turn everything off | _after Phase 1_ |

## Money

Nothing is created or paid for without your yes. Two separate bills will apply once it is running:

- **Anthropic** for the AI model, with daily caps of $3 per person and $20 for the whole program, and a monthly limit of about $150 set in Anthropic's console.
- **Fly.io** for hosting. The exact monthly figure comes to you for a yes before anything is created.

## Things to know

- QM is early, experimental software, not a hardened service.
- As administrator, you can read every conversation, file and memory.
- Conversations and files are kept; files don't expire on their own.
