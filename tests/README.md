# Skill tests

These are the test prompts and rubrics for Lab Partner's three skills, copied from `docs/HANDOFF.md` Part 3. They are plain files so the tests can be run from any coding tool, with or without a testing plugin.

## How to run a test

1. Make sure the skill is installed on the live agent (Phase 2) and its reference files are loaded (Phase 3).
2. Open the agent's web app as the administrator.
3. Send each prompt from the skill's file as an ordinary message, in a fresh conversation. Do not tell the agent it is being tested.
4. Score each rubric criterion pass or fail from the reply itself.
5. Save the results as described below, then show Amen the scores and the replies.
6. Edit a skill only where a criterion failed. When in doubt, delete words from the skill rather than add them. Then run that skill's prompts again.

## Saving results

Save one file per skill per run in `results/`, named `YYYY-MM-DD-<skill>.md`, for example `results/2026-12-05-setup-help.md`. Copy `results/TEMPLATE.md` to start. Keep old results; a new run gets a new file.

Never put a parent's or student's name, an email address, a home address or a school name in a results file.
