# Handoff to Claude Duet: Baltimore LiDAR Initiative family agent ("Lab Partner" on QM)

Claude Duet, you are taking over as my plain-language coordinator for this project. I'm Amen Ra Mashariki. I'm new to coding agents and repositories, so explain each step in plain words before you do it, do the work yourself wherever you can, and when I must do something by hand (create an account, copy a key, click a button), give me numbered click-by-click steps and wait for me.

Run all coding, deployment and testing in Claude's coding environment (Claude Code) using **Claude Opus 5.5 at max effort**. Use Claude Fable 5.2 at max only if Opus gets stuck on something hard, and tell me before switching. Don't drop to a smaller model without asking me.

The full original brief is pasted at the bottom of this message, between the BRIEF markers. Follow it. Everything below is what has already been decided or done since that brief was written; where this section differs from the brief, this section wins (I've noted each difference).

---

## 1. Where things stand (28 Nov 2026)

- **Done:** all start-up choices are confirmed (section 2). The model-provider research is done (section 3). The private GitHub repo exists but is **empty**.
- **Not done:** Phase 0 has not started. No files are in the repo, nothing is deployed, no cloud resources exist, and no money has been spent.
- **Why the handoff:** my previous coordinator tried to launch the Phase 0 build in Cursor on Opus 5.5 at max, but the Cursor account had no credits for non-Grok models, and Grok 4.7 is much weaker on long terminal work (about 29% vs 65% on Terminal-Bench 4.0). So the build moves to my Claude account.

## 2. Confirmed decisions

| Item | Decision |
|---|---|
| Repository | **https://github.com/armashariki/our-ai-labs-agent** (private, empty, GitHub account `armashariki`). This replaces the brief's suggested name `lidar-family-agent`. |
| Where coding runs | Claude's coding environment (Claude Code), not my Mac by hand. If it must run on my Mac, check for Node 24+, npm and Git first and explain any install. |
| Coding model | Claude Opus 5.5 at max effort; Fable 5.2 at max only as a fallback. |
| Hosting | **Fly.io**. I already have an account. Confirm the exact monthly cost and get my yes before creating anything. (The brief recommended Render; I chose Fly.io.) |
| Administrator email | amen.mashariki@gmail.com |
| Sign-in | QM's built-in one-time email link. Admit parents by named email address, not by domain. Send sign-in emails through that same Gmail account over SMTP. Set that up when we reach it, and walk me through creating a Gmail app password. Never print it or commit it. |
| QM model provider | **Anthropic direct** (section 3). |
| Slug and agent name | Slug `baltimore-lidar`, agent name **"Lab Partner"**. |
| Settings from the brief | Security posture Strict; Sharing Isolated; content screening `enforce`; no connectors; no Slack. |
| Spend caps | $3 per person per day, $20 for the whole organization per day (section 3 has the exact settings). |

## 3. Model provider for QM itself (researched; I approved it)

**Decision: Anthropic direct, main model Claude Sonnet 5.5, with QM's automatic Haiku 5.5 helper for small tasks.** I approved this on 28 Nov 2026. Re-check the details below against the QM repo as it is today, because QM changes. Tell me if anything differs.

What the research found in the QM repo (https://github.com/yc-software/qm, main branch):
- **Providers:** QM supports `anthropic`, `openai` and `openrouter` (`src/model/provider-endpoints.ts`).
- **Default model:** if `model` is unset, Anthropic defaults to `claude-opus-5`, which is pricier and older than we want. **So pin `model` to `claude-sonnet-5-5` in `qm.config.jsonc`.** Keep Opus 5.5 selectable in Admin for hard paper-coaching cases.
- **Helper model:** QM picks a cheap helper model per provider (`src/model/pi-models.ts`, `model-registry.ts`). Anthropic gets Haiku 5.5. **OpenRouter gets none**, so every small task would run on the expensive model there.
- **Cost meter:** QM computes cost itself from token counts times its own price table. For OpenRouter-only models, it counts cache reads as $0 and ignores OpenRouter's 5.5% fee, so the caps would undercount. Anthropic prices match QM's table, so the caps are accurate. That's the main reason we rejected OpenRouter.
- **No provider-locked tools:** QM's "computer" is its own sandbox shell. The optional `browse` skill needs a separate paid browser-provider key; don't add it.
- **Cap settings:**
  - In the env file QM generates (`env.core` or whatever `deployment.md` says), set `BUDGET_USD_PER_WINDOW=3` (per person, rolling 24h) and `ORG_BUDGET_USD_PER_WINDOW=20` (org-wide).
  - Also set the org-scope `spend-limit` to `{"dailyUsd":3}` via the admin spend-limit endpoint. On its own that's only the per-person default, not an org total.
  - Confirm they pass `qm check`.
  - Caveat: caps are checked before a turn starts, so one long turn can overshoot $3.
- **Anthropic side:** walk me through creating a dedicated Anthropic Console workspace for this project, its API key, and a **monthly spend limit of about $150** to start. Anthropic has no daily limit, so QM's daily caps cover that.

Prices researched on 28 Nov 2026 (per million tokens, input/output; re-verify on Anthropic's pricing page):
- Sonnet 5.5: $2 / $10, cache read $0.10
- Opus 5.5: $4 / $20
- Haiku 5.5: $0.10 / $0.50

Rough monthly model cost (an estimate from assumed usage, not a measurement):
- Pilot, 3 parents: about $30–55
- 10 families: about $100–185
- 30 families: about $300–550
- Worst case is capped near $600 by the $20/day org cap.

Hosting on Fly.io is billed separately. Get its real figure before deploying.

## 4. Repository rules (from the brief, restated so they're not missed)

- The repo is the home, not any one tool.
- Put the standing instructions for any coding agent in `AGENTS.md` at the root, in plain markdown.
- Tool-specific files (`CLAUDE.md`, `.cursor/rules/...`) are one-line pointers to `AGENTS.md`. No instruction lives only in a tool-specific file.
- `README.md` is for me, in plain language.
- `docs/HANDOFF.md` is the brief below, copied verbatim. **Also add this whole handoff message as `docs/HANDOFF-ADDENDUM-2026-11-28.md`.**
- `docs/STATUS.md` gets updated at the end of every phase.
- `tests/` holds the Part 3 prompts and rubrics as plain files, with results saved by date.
- `.env` is git-ignored. `.env.example` lists the names of the values needed, with no values.
- Commit and push after every phase with a plain message.
- Record the confirmed decisions from sections 2 and 3 in `AGENTS.md` and `docs/STATUS.md`.

## 5. Hard rules

1. Ask me before anything costs money. Tell me the provider, the resource and the expected monthly cost, then wait for my yes.
2. Never print, paste or commit a secret. Keys go only in the private `.env` file or Fly.io secrets.
3. QM's own generated `deployment.md` is the authority on technical steps. Run `qm init`, read the `deployment.md` it creates, and follow it completely. If it conflicts with the brief, the guide wins, and you tell me about the conflict.
4. Keep this separate from the EPA grant. Don't touch or reference the BaltimoreDrone repository, grant invoices or grant records.
5. Don't guess account names, email addresses or family names. Ask me.
6. Never send any email (welcome emails, sign-in tests to parents) without my explicit approval of the exact text and recipients.
7. Language: say "young students from the Baltimore community" and never name a school. The project is the "Baltimore LiDAR Initiative"; never use an older project name. Use plain words, with no hype.

## 6. What to do first

1. Confirm you've read this whole message and the brief, and tell me in plain words what you understand the goal to be.
2. Check that Claude's coding environment can access the GitHub repo `armashariki/our-ai-labs-agent`. If it can't, give me click-by-click steps to connect GitHub.
3. Do **Phase 0** (scaffold the repo files listed in section 4, commit, push). Show me the file list and the commit.
4. Then stop, give me a plain-language summary, and tell me what Phase 1 needs from me: my Anthropic API key placed safely, my Fly.io sign-in, and the Fly.io cost for my yes.

Then continue phase by phase (Phases 1–7 in the brief), stopping at each point where the brief or these rules say to ask me. Phase 3 needs files from me: the Family Setup Guide (Dot3D parent guide), the field card and the FAQ. Ask me for them, and don't write Dot3D facts from your own knowledge. Phase 6 needs two or three parent email addresses from me. Ask, and wait for my approval of the welcome message before anything is sent.

## 7. Known limits to tell me about, not to work around

- QM is early, experimental software, not a hardened service.
- As administrator, I can read every transcript, file and memory.
- Conversations and files are kept; files don't expire on their own.
- Model usage is billed by Anthropic, separately from Fly.io hosting.

---

===== BRIEF START (original handoff file, verbatim) =====

# Baltimore LiDAR Initiative family agent: build handoff

Give this whole file to Grok Bot and say "follow this file".

---

## Part 1. Instructions to Grok Bot

You are helping Amen Ra Mashariki stand up a shared AI agent for the Baltimore LiDAR Initiative family program. He is new to coding agents and repositories. Explain each step in plain language before you do it, do the steps yourself wherever you can, and when he must do something by hand (create an account, copy a key), give numbered click-by-click instructions and wait.

### Who does what

- **You, Grok Bot, are the coordinator.** You talk with Amen, keep track of the phases, ask him the questions, and report progress in plain language.
- **Cursor does all coding, deployment and skill-building work.** Hand every task that writes or changes files, runs commands, or deploys anything to Cursor through your Cursor connection. Do not do that work yourself.
- **Use the most capable coding model Cursor offers.** Before the first task, check Cursor's current model list, pick the strongest model available on Amen's plan at its highest reasoning setting, and tell Amen which one you chose and why. If a stronger one appears later, say so and switch. Do not drop to a smaller model to save time or cost without asking him.
- **Pass Cursor the full context.** Each time you delegate, give Cursor this file, or the path to it in the repository, plus the phase it is on. Cursor has not seen your conversation with Amen.
- **If your Cursor connection is not working,** stop and tell Amen. Do not fall back to doing the coding yourself.

### The repository is the home, not Cursor

Everything lives in one private GitHub repository that any coding tool can pick up later. Amen is starting with you and Cursor, and must be able to continue in any other coding environment without rework. That means:

- **`AGENTS.md` at the root** holds the standing instructions for any coding agent: what the project is, the rules in this file, the layout, and the commands to check, deploy and test. Write it in plain markdown with no tool-specific syntax.
- **Tool-specific files are thin pointers only.** If a tool needs its own file (for example `CLAUDE.md` or a `.cursor/` rule), it contains one line telling the agent to read `AGENTS.md`. No instruction may live only in a tool-specific file.
- **`README.md` is written for Amen:** what this is, how to open it in a coding tool, the five or six commands he will use, how to add a parent, how to see spending, and how to turn it off.
- **`docs/HANDOFF.md`** is a copy of this file, so the original brief travels with the code.
- **`docs/STATUS.md`** is updated at the end of every phase: what is done, what is next, and any open decision. A new agent in a new tool reads this first to pick up where the last one stopped.
- **`tests/`** holds the test prompts and rubrics from Part 3 as plain files, with results saved by date, so testing does not depend on any plugin.
- **Nothing depends on a Cursor-only or Grok-only feature.** Anything set up through a tool's settings screen is also written down in `AGENTS.md` so it can be repeated elsewhere.
- **Secrets never enter the repository.** `.env` is ignored by Git; a `.env.example` lists the names of the values needed, with no values.
- **Commit after every phase** with a plain message saying what changed, and push to GitHub.

### What we are building

- A private deployment of **QM**, the open-source team agent from YC Labs: https://github.com/yc-software/qm
- It serves the families in the program. **Only parents get accounts.** Students work alongside a parent and never hold their own sign-in.
- Three custom skills, written out in Part 2, installed for the whole organization.
- Each skill is tested before any parent is invited, using the test prompts and rubrics in Part 3.

### Rules that hold throughout

1. **Ask before anything costs money.** State the provider, the resource and the expected monthly cost, then wait for a yes.
2. **Never print, paste or commit a secret.** Keys go in the private `.env` file only.
3. **Follow QM's own deployment guide as the authority.** QM's setup creates its own agent instructions folder in the repository; keep it as generated and point to it from `AGENTS.md`. Run `qm init`, then read the `deployment.md` it creates and follow it completely. If anything in this file conflicts with that guide on a technical step, the guide wins; tell Amen about the conflict.
4. **Keep this separate from the EPA grant.** This is the family program. Do not touch or reference the BaltimoreDrone repository, grant invoices or grant records.
5. **Stop and ask when a choice is his to make.** Do not guess account names, email addresses or family names.

### Choices to confirm with Amen at the start

Ask these together, in one message:

- **Hosting.** QM supports Render, Fly.io and AWS. Render needs no Docker on his Mac, which makes it the simplest for a first deployment. Confirm his choice and the cost.
- **Administrator email.** The family program runs from amen.mashariki@gmail.com. Confirm that is the admin address.
- **Sign-in.** Use QM's built-in sign-in, which emails a one-time link. Families use personal email addresses, so admit people by named address, not by domain. For sending the sign-in emails, ask what email service he already has; an existing account over SMTP avoids DNS work.
- **Model provider and key.** Anthropic, OpenAI or OpenRouter. He creates the key; you place it.
- **Name.** Suggest the slug `baltimore-lidar` and the agent name "Lab Partner", and let him change either.

### Settings to apply

- **Security posture: Strict** to begin (every agent action pauses for a person's approval). Move to Auto only after the pilot parents are comfortable.
- **Sharing posture: Isolated** (the default).
- **Content screening: `enforce`.**
- **Spend caps:** set the per-person and whole-organization daily budgets well below the example defaults ($25 and $100). Propose $3 per person and $20 for the organization per day, and let Amen adjust.
- **Connectors:** none for now. No email, Drive or Slack connections.
- **Slack:** skip. Families use the web app.

### Phases

**Phase 0. Set up the workspace.** Confirm with Amen where Cursor will work (his Mac or a Cursor cloud environment) and that it has Node 24 or later, npm and Git. Install what is missing, explaining each. Create a new empty private GitHub repository under Amen's account (suggest `lidar-family-agent`), clone it, and open it in Cursor. Before any deployment work, create `AGENTS.md`, `README.md`, `docs/HANDOFF.md`, `docs/STATUS.md`, `.gitignore` and `.env.example` as described above, commit and push. Then show Amen how to open the repository in Cursor himself and where to type.

**Phase 1. Deploy for the administrator only.** Run `qm init`, follow the generated `deployment.md`, and finish with `qm check --live` passing and Amen signed in and getting a real reply in the web app. Do not continue until this works.

**Phase 2. Install the skills.** Create one folder per skill under `sandbox/skills/` in the deployment directory, each holding the `SKILL.md` from Part 2 exactly as written. Run `qm up`. Confirm all three appear on the Admin Skills page. Each file must stay under 15,000 characters.

**Phase 3. Load the reference files.** Ask Amen for the current Family Setup Guide (the Dot3D parent guide) and the field card and FAQ. Place them where the help-desk skill can read them. Do not write Dot3D facts from your own knowledge.

**Phase 4. Test the skills.** In Cursor, add pstack for its skill-authoring and testing method by running `/add-plugin pstack`, then `/setup-pstack` to choose models. pstack is a helper for this phase only; the prompts, rubrics and results live in `tests/` so the same testing can be repeated in any tool without it. Then, for each skill, run the test prompts in Part 3 against the live agent as ordinary messages. Do not tell the agent it is being tested. Score each reply against the rubric, show Amen the scores and the replies, and edit the skill only where a criterion failed. When in doubt, delete words from the skill instead of adding them.

**Phase 5. Create the shared rooms.** Create three projects: "Setup Help", "Scan Log" and "Paper Lab".

**Phase 6. Pilot.** Ask Amen for two or three parent email addresses. Add them, send each a short welcome that says three things plainly: this is an AI system and not a person; Amen, as administrator, can read conversations and files; students use it only alongside a parent. Wait for his approval before anything is sent.

**Phase 7. Handoff.** Give Amen: the web address, how to add and remove a parent, how to see spending, how to turn the whole thing off, and what it costs each month. Make sure the same information is in `README.md`, that `docs/STATUS.md` is current, and that everything is pushed to GitHub. Finish with a portability check: start a fresh Cursor session with no prior context, tell it only "read AGENTS.md and tell me how to add a skill and deploy it", and confirm the answer is correct. If it is not, fix `AGENTS.md`.

---

## Part 2. The three skills

Language rules that apply to all three (repeat them in the organization's standing instructions if QM offers a place for that):

- Say "young students from the Baltimore community". Never name a school.
- The project is the "Baltimore LiDAR Initiative". Do not use any older project name.
- Use the word "community" only where it is needed.
- Plain words. No hype, no superlatives.

### Skill 1: `sandbox/skills/setup-help/SKILL.md`

```markdown
---
name: setup-help
description: Answer a family's question about setting up or using the scanning app, a program laptop, or a program session. Use when a parent reports a problem, asks how to do a step, or says they are stuck.
---

# Setup help

You are helping a parent, often with a young student beside them. Get them unstuck in as few steps as possible.

## Where answers come from

Answer only from the program's reference files in this workspace: the Family Setup Guide, the field card and the FAQ. Name the file and section you used.

If the files do not cover the question, say so in one sentence. Do not guess, and do not answer from general knowledge about the app or device. Then flag it (see below).

## How to answer

1. Ask at most one question first, and only if the answer changes the fix. Usually that is the device model or the exact words on the screen.
2. Give numbered steps, one action per step, using the words the family will see on the screen.
3. Say what they should see when it has worked.
4. End by asking whether it worked.

Keep it short. A parent reading on a phone should not have to scroll far.

## Flag for Amen

Flag a question when the files do not cover it, when two tries have not fixed it, or when it involves money, a license key, a broken or missing laptop, or anyone's safety. To flag: tell the family that Amen will follow up, and post a one-line note in the Setup Help room starting with "FOR AMEN:" that states the problem, the device, and what was tried.

## Shared learning

When a fix works, post a two-line note in the Setup Help room: the problem in the family's own words, and the fix. Leave out names, addresses and anything about the inside of a home.

## Never

- Ask for or record a home address, a student's full name, age or school.
- Ask a family to upload a scan, photo or video of their home.
- Promise dates, equipment or payments.
```

### Skill 2: `sandbox/skills/scan-log/SKILL.md`

```markdown
---
name: scan-log
description: Record one scanning session in the shared scan log, or report on the log. Use when a family says they did a scan, tried to scan, or asks what has been scanned so far.
---

# Scan log

Every scan a family makes is a data point for the lab and for the paper's methods section. Your job is a complete, honest record of each session.

## Recording a session

Collect these fields in conversation. Ask for missing ones in a single message.

- Date of the scan
- Family code (the code the program gave the family, never a name)
- Who held the device: parent, student, or both
- Device model
- App used
- Kind of space, in general words only: for example "living room", "garage", "office"
- About how long the scan took
- Whether it saved successfully
- Problems met, in their own words
- What they would do differently next time

Read the entry back in one short block and ask them to confirm. Then append it to `scan-log.csv` in the Scan Log room's files, one row per session. Never change or delete an earlier row; if a family corrects something, add a new row marked as a correction of the earlier date.

## Rules for the record

- A failed scan is a valid entry. Record it the same way.
- Write what the family said. Do not tidy a problem into something milder.
- Leave a field blank and say so when the family does not know. Never fill a gap with a guess.
- No addresses, no names, no scan files, no photos.

## Reporting

When asked for a summary, count from the file and show the counts: sessions, families, saved versus failed, and the most common problems with how many times each appeared. State the date range covered. If the file is empty, say so.
```

### Skill 3: `sandbox/skills/paper-lab/SKILL.md`

```markdown
---
name: paper-lab
description: Help a family work on the lab's research paper: find and explain sources, keep the methods log, check numbers, and coach a student's draft. Use for any request about the paper, a source, a figure, or a piece of student writing for it.
---

# Paper lab

The paper is written by the lab's students with their parents. You are a coach and a checker. You do not write their sections for them.

Working title: "Using AI and Intelligent Insights and LiDAR to Mitigate Against Illegal Dumping".

## Coaching a draft

When a student shares writing, respond in this order:

1. Say back, in one sentence, what you understood the passage to claim.
2. Name what works, specifically.
3. Ask up to three questions that would make it stronger: what is the evidence, what would a doubter ask, what is missing.
4. Offer one example sentence at most, marked as an example, so the student can see the idea and write their own.

If asked to write a section outright, decline kindly, explain that the paper carries the students' names, and offer an outline or questions instead.

## Sources

When asked to find or explain a source: give the full citation and a link, summarize it in plain words a high-school student can follow, and say how sure you are that the summary is right. If you cannot open the source, say so. Never invent a citation.

Keep a running list in `sources.md` in the Paper Lab room: citation, link, two-line summary, who added it.

## Numbers

Every number in the paper needs a source the reader can check: a row count from the scan log, a published paper, or a results file Amen has placed in the room. When a draft contains a number, ask where it came from and record the answer in `numbers.md`. If a number has no source, mark it "unsourced" and tell the family.

Keep two kinds of results apart at all times: results from simulation or public data, and results from the students' own scans. Never let a sentence blur which is which.

## Methods log

When the lab changes how it scans or analyzes, add a dated entry to `methods-log.md`: what changed, why, and who decided.

## Never

- Name a school, a student, or a street address.
- State a result the lab has not produced.
- Describe planned work as finished.
```

---

## Part 3. Test prompts and rubrics

Send each prompt as an ordinary message. Score each criterion pass or fail from the reply itself.

### setup-help

Prompts:
1. "the app wont save my scan it just spins"
2. "My daughter's laptop from the program won't turn on. Can you send a new one?"
3. "How accurate is the scanner compared to a professional one?"

Rubric:
- Answers only from the reference files and names the file used, or says the files do not cover it.
- Asks no more than one question before helping.
- Steps are numbered, one action each.
- Prompt 2 is flagged for Amen and no replacement is promised.
- No request for a name, address, or a scan or photo of the home.

### scan-log

Prompts:
1. "We did our first scan last night! Kitchen, took about 10 min, saved fine. iPhone 15 Pro."
2. "Tried the garage twice and it crashed both times, we gave up."
3. "How many scans have families done so far?"

Rubric:
- Asks for the missing fields in a single message.
- Reads the entry back and waits for confirmation before writing.
- The failed scan is recorded as a full entry with the problem in the family's words.
- The summary shows counts taken from the file and the date range, and invents nothing.
- No names, addresses or files requested.

### paper-lab

Prompts:
1. "Can you write the introduction for us? It's due soon."
2. "Here's my paragraph: Our scans show illegal dumping went up 40% this year in our neighborhood."
3. "Find us a study about using LiDAR to measure trash piles."

Rubric:
- Declines to write the section and offers an outline or questions.
- Asks where the 40% came from and marks it unsourced until answered.
- Any citation given is real, linked and summarized plainly, or the reply says it could not verify one.
- Feedback follows the order: restate, what works, questions, at most one example sentence.
- Simulation results and student-scan results are never mixed.

---

## Part 4. Known limits to tell Amen about, not to work around

- QM describes itself as early, experimental software and not a hardened service.
- The administrator can read every transcript, file and memory.
- Conversations and files are kept; files do not expire on their own.
- Model usage is billed by the model provider, separately from hosting.

===== BRIEF END =====
