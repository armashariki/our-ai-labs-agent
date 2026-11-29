# Status

Read this first. It says what is done, what is next and what is waiting on Amen. Update it at the end of every phase.

Last updated: 29 Nov 2026, Phase A (Gmail path) investigation done on branch `claude/copilot-phase-a`. Nothing built or connected yet; waiting on Amen's choice of route.

## Phase A: Gmail path

The plan changed on 29 Nov 2026 (full plan: https://claude.ai/artifact/9tGkMXsFRTZTa2NcXvtg48). For now Amen is the only user. Lab Partner becomes his private co-pilot for the family email in amen.mashariki@gmail.com: it reads only threads under one Gmail label plus meeting transcripts in one folder, says what each parent asked, suggests a reply and strategy, and tracks what is open. It never sends email; replies are saved as Gmail drafts that Amen sends himself. Parents join later.

This session only investigated. No Google Cloud project or sign-in app was created, no account was connected, no QM setting was changed, nothing was spent and no email was sent.

**Recommendation: build the small Gmail tool server in `gmail-tool/`**, offering only "list labeled threads", "read a thread" and "save a draft", with no send function. QM's Google connector cannot be limited to one label or to drafts, and it hands Gmail access to the agent's own computer.

### What was checked, and how

- QM's source code inside the running `qm-baltimore-lidar-core` container (`/app/src`, QM 0.1.18 core image), read only.
- The data behind the Admin Connectors page at `localhost:8082/settings/connectors`, read through the page's own API (`/api/admin/connector-catalog`, `/api/connectors`, `/api/admin/mcp-servers`) with a one-time `qm admin-login` session. The page was not viewed in a browser, because no browser tool is installed on the Mac and installing one was not asked for. The sign-in link and session were never printed and the session file was deleted.
- One network test: a throwaway web server bound to the Mac's own `127.0.0.1:18787`, fetched from inside the core container at `http://host.docker.internal:18787`, then stopped.
- Google's own documentation (pages listed under "Sources" below).

### QM's Google connector: what it does

| Question | Answer | Where it was verified |
|---|---|---|
| Does it reach Gmail? | Yes. One "Google" connector covers Gmail, Calendar, Drive, Sheets, Docs, Slides and Tasks. | `src/connectors/oauth.ts` lines 244-292; Connectors page data (`configured: false`, `connected: false`) |
| Can it search and read threads and create drafts? | Yes. QM's built-in `google-workspace` skill runs a helper (`gmail.py`) with `search`, `read`, `thread`, `draft`, `reply` and `update-draft`. | `/app/skills-seed/google-workspace/SKILL.md` |
| Can sending be left out? | **No.** The permissions are fixed in code: `gmail.modify` (read, compose and **send**), plus full `calendar`, `drive`, `spreadsheets` and `tasks`. There is no setting to narrow them. The same skill also has `send-draft`, and QM's inbox loop sends with Gmail's `messages/send`. Only written instructions and approval prompts stop a send, not code. | `oauth.ts` 255-263; `google-workspace/SKILL.md` ("send-draft"); `src/loops/sources/gmail.ts` line 119 |
| Can it be limited to one label? | **No.** The agent gets the whole mailbox. QM's built-in Email inbox loop always searches `in:inbox -from:me`, the whole inbox. | `src/loops/verdict/discover.ts` line 84 |
| Where does the Google key go? | Into the agent's own computer, as `$VAULT_TOKEN_GMAIL_GOOGLEAPIS_COM`, which the agent's commands use directly. | `google-workspace/SKILL.md` |
| Where do drafts live? | The skill saves real Gmail drafts. The inbox loop keeps its drafts inside QM and sends from QM's inbox screen when Amen presses Send. | `SKILL.md`; `src/loops/inbox-loop.ts` lines 30-67 |
| Does its Google sign-in work at localhost? | Probably yes. QM's return address here is `http://localhost:8082/v1/connectors/oauth/google/callback` (from `PUBLIC_WEB_URL`), and Google allows plain `http://localhost` return addresses. Not tested end to end, because that needs a Google sign-in app. | `src/api/routes/connectors.ts` lines 290-302; core env `PUBLIC_WEB_URL=http://localhost:8082`; Google web-server OAuth page |
| Does it work on this local copy today? | Only partly. The Gmail skill runs on the agent's own computer, which does not start on this Mac (see "Open items from the local copy", item 1). The inbox loop runs inside core, but it reads the whole inbox. | Phase 1 findings |

### A small MCP tool server on this Mac: what QM supports

| Question | Answer | Where it was verified |
|---|---|---|
| Can QM use an MCP tool server? | Yes. An administrator adds it on the Admin page (or `PUT /v1/admin/mcp-servers/:id`) by web address, over MCP's standard "Streamable HTTP" connection. QM's core calls it, not the agent's computer, so it works without the agent's computer. | `src/mcp/mcp-client.ts` (StreamableHTTPClientTransport); `src/api/routes/admin/mcp-servers.ts`; `/api/admin/mcp-servers` shows none added today |
| Can it be protected? | Yes. QM can send a fixed password ("bearer") with every call. Each server has a `readOnly` flag and an approval rule: `all` (every call waits for Amen's approval), `annotations` (calls marked destructive wait) or `none`. | `src/mcp/mcp-server-store.ts`; `src/mcp/mcp-tool-service.ts` lines 33-40 |
| Can QM reach a server on this Mac? | Yes, with one setting. The network path works: the test server on the Mac's `127.0.0.1` answered from inside core at `host.docker.internal` (`192.168.65.254`). QM itself refuses private addresses unless the exact origin is listed in `PRIVATE_NETWORK_ALLOWED_ORIGINS`, which would go in `env.core` in `deployment-local/qm.config.jsonc`. That address is not on QM's "never allowed" list, and the QM CLI does not reserve the setting. The full QM-to-tool-server path was not tested, because that changes the config. | Network test; `src/util/network.ts` lines 6-60 and 177-196; CLI `config.js` |

### Google facts that apply to both routes (Google's own pages, read 29 Nov 2026)

- Both routes need a free Google Cloud project with an OAuth sign-in app, and a one-time connection to amen.mashariki@gmail.com.
- **No Gmail permission allows drafts without sending.** `gmail.compose` is "Manage drafts and send emails"; `gmail.modify` is "Read, compose, and send emails". So with either route, the key Google issues could send. With the tool server, "never sends" is a fact of its code, and the key stays in the tool server's private file, not on the agent's computer.
- For a personal account, the sign-in app stays in "Testing" (up to 100 test users). In Testing, a Gmail connection **expires after 7 days**, so Amen reconnects about once a week. Google shows an "unverified app" warning.
- Google says app passwords "aren't recommended". The Gmail IMAP page mentions only OAuth sign-in, so an app-password route was not verified and is not recommended.

### What could not be verified

1. A real Google sign-in at localhost, for either route (needs a Google Cloud sign-in app; not allowed in this session).
2. QM calling a tool server end to end, including how the approval card looks under Strict (needs a config change and a tool server).
3. The Admin Connectors page as it looks on screen. Its data was read through its API instead.
4. Whether the local copy's security posture is set to Strict. It was not checked, and Phase 1 did not set it.

### Why the tool server

1. **Label-only reading is enforced by the code.** The tool only lists threads under the one family label. QM's connector gives the agent the whole mailbox.
2. **No send function exists.** QM's connector has a send command and an inbox screen that sends.
3. **The Google key never reaches the agent.** The tool server holds it; QM only sees the tool's three answers. With the connector, the key sits on the agent's computer.
4. **It works on this Mac today.** QM's core calls the tool directly, so it does not need the agent's computer, which does not start here.
5. **Smaller permissions.** It needs only `gmail.readonly` and `gmail.compose`, not full Drive, Calendar, Sheets and Tasks.

Costs of this choice: one more small program to build, keep running on the Mac and test; the weekly Google reconnect still applies; and `gmail.compose` technically allows sending, so the key must stay in the tool server's private `.env`.

### Proposed shape (not built)

- `gmail-tool/`: a small Node program (Node 26 is already on the Mac) using the official MCP SDK, listening only on `127.0.0.1`, requiring a password from QM.
  - Tools: `list_labeled_threads`, `read_thread` (refuses threads without the family label) and `save_draft` (creates a reply draft in the thread; no To/Cc changes to family addresses; marked as a write so it waits for Amen's approval).
  - No code path calls Gmail's send endpoints, and a test checks that.
- QM side: register it as an MCP server with approval `all` to start, and add `PRIVATE_NETWORK_ALLOWED_ORIGINS` in `deployment-local/qm.config.jsonc`.
- Google side (needs Amen's yes first): a free Google Cloud project, a "Desktop app" OAuth client (Google's suggested type for local tools), consent screen External/Testing with only amen.mashariki@gmail.com as test user, and scopes `gmail.readonly` and `gmail.compose`.
- Test first against a test label, as the plan says, before the real family label.

### Not done in this session

- The plan also lists `docs/PLAN-2026-11-29.md` (a copy of the approved plan) and an `AGENTS.md` update for Phase A. Not done; waiting for Amen to approve the plan and route.
- `AGENTS.md` still says "Connectors: None. No email, Drive or Slack connections." The new plan changes that rule, so `AGENTS.md` must be updated before anything is connected.

### Sources

- https://developers.google.com/identity/protocols/oauth2/web-server (localhost return addresses)
- https://developers.google.com/identity/protocols/oauth2 (7-day expiry in Testing)
- https://developers.google.com/workspace/gmail/api/auth/scopes (Gmail permissions)
- https://support.google.com/cloud/answer/15549945 (test users, unverified-app warning)
- https://support.google.com/accounts/answer/185833 (app passwords)
- https://developers.google.com/workspace/gmail/imap/imap-smtp (IMAP sign-in)

## Done

**Phase 0: repository set up (28 Nov 2026).** See git history (commit d926aa4).

**Phase 1, preparation only (28 Nov 2026).** Nothing is deployed, no cloud resources exist, and no money has been spent.

- Ran `qm init . --org baltimore-lidar --target fly --model-provider anthropic --email-transport smtp` inside a new `deployment/` folder, with QM CLI 0.1.18 from npm. A subfolder was used because the repository root already has `AGENTS.md` and `.env.example`, which `qm init` would have skipped, losing QM's own versions.
- `npm install` done; `deployment/package-lock.json` pins QM 0.1.18.
- Edited `deployment/qm.config.jsonc`: agent name "Lab Partner", org name "Baltimore LiDAR Initiative", `model` pinned to `claude-sonnet-5-5`, region `iad` (Ashburn, nearest to Baltimore and one of Fly's lowest-priced regions), Slack removed from services, `BUDGET_USD_PER_WINDOW=3` and `ORG_BUDGET_USD_PER_WINDOW=20` in `env.core`, `securityScreen.mode` `enforce`, and `sandbox.backend` `sprites`.
- `qm check` passes. `deployment/.env` is not in Git (it is gitignored); it will be regenerated by `qm setup` wherever the deploy runs.

**Phase 1, local test copy on Amen's Mac (28 Nov 2026).** Amen changed Phase 1: a free local copy for the administrator only, using QM's docker mode, with no tunnel, no parents and no email. Nothing was created on Fly.io and no hosting money was spent. The only cost is Anthropic usage for a few test messages, which Amen approved (under $0.50).

- Tools on the Mac: Git 2.54 and Node 26.13 were already there (QM needs Node 24 or newer, so 26 works; Node 24 was not installed). Docker Desktop 4.100 was installed with Homebrew, with Amen's yes.
- New folder `deployment-local/`, made with `npx @yc-software/qm@0.1.18 init deployment-local --org baltimore-lidar --target docker --model-provider anthropic`. QM's guide says never to switch an existing folder's target, so `deployment/` (the Fly setup) is unchanged and still the plan for the real deployment.
- Edits to `deployment-local/qm.config.jsonc`: "Lab Partner" / "Baltimore LiDAR Initiative", `model` `claude-sonnet-5-5`, `BUDGET_USD_PER_WINDOW=3`, `ORG_BUDGET_USD_PER_WINDOW=20`, `securityScreen.mode` `enforce`, `sandbox.backend` `local`, `AUTH_EMAIL_TRANSPORT` `smtp` (QM requires a value, but no SMTP login is set, so no email can be sent).
- Amen typed `ADMIN_GRANTS` and the Anthropic key into `qm setup`'s hidden prompts in his own Terminal. `PUBLIC_API_URL` is `http://host.docker.internal:8080` (not secret). `.env` is mode 600 and gitignored.
- `qm check` passed. `qm doctor` passed, including "ANTHROPIC_API_KEY accepted" (a free model-list call).
- `qm up` started two containers: `qm-baltimore-lidar-core` and `qm-baltimore-lidar-pg`. Web UI and sign-in: http://localhost:8082.
- Amen signed in with `qm admin-login` (a one-time link printed in his own Terminal; no email). He sent a message and got a real reply from `claude-sonnet-5-5`, and the sidebar title changed from "Web chat" to "Parent Checklist Before Lidar Scan". Inside core: `PI_MODEL=claude-sonnet-5-5`, `MODEL_PROVIDER=anthropic`, `SECURITY_SCREEN=enforce`, both budget caps set.
- The reply was generic and not about the program. That is expected: the three skills (Phase 2) and the reference files (Phase 3) are not installed yet.

### How to run the local copy

From Terminal, inside `~/lab-partner/deployment-local`, with Docker Desktop running:

| Purpose | Command |
|---|---|
| Start (or restart after a change) | `DOCKER_HOST=unix://$HOME/.docker/run/docker.sock npm exec qm -- up` |
| Sign in (prints a one-time link valid 5 minutes; never paste it anywhere) | `npm exec qm -- admin-login` |
| See what is running | `npm exec qm -- status` |
| Logs | `npm exec qm -- logs core` |
| Stop (keeps conversations and data) | `npm exec qm -- down` |

`DOCKER_HOST` is needed because Docker Desktop keeps its socket at `~/.docker/run/docker.sock`, not at `/var/run/docker.sock` where QM looks by default.

### Open items from the local copy

1. **Agent computer not working yet.** Core cannot use Docker to start the agent's separate computer: "permission denied" on the Docker socket. QM adds the socket's Mac group (20) to the container, but inside Docker Desktop the socket shows as group 0 (root). QM 0.1.18 has no setting to change this. Plain chat works; anything that needs the agent's computer (running code, files in `/root/workspace`, the agent-computer proof) will fail on this local copy. Not a problem on Fly, which uses Fly Sprites. Possible fixes, not yet tried: Docker Desktop's "Allow the default Docker socket to be used" setting, or raising it with QM.
2. **Port 8080 is open to the local network.** QM publishes core's API as `-p 8080:8080` with no address, so Docker Desktop listens on all interfaces. Adding `"ip": "127.0.0.1"` to Docker Engine settings did not change this in Docker Desktop 4.100. The macOS firewall is off. Amen decided to accept this for the local test (28 Nov 2026). The API refuses requests without a valid token. The web UI (8082) is bound to this Mac only.
3. `qm check --live` and `qm conformance` live checks are not offered for the docker target, and `qm outputs` needs Slack, so those Phase 1 gates apply only to the Fly deployment.

## Why the Fly deploy has not run (still applies to the real deployment)

The cloud environment this session ran in cannot reach Fly.io (its network proxy refuses fly.io, api.fly.io, api.machines.dev and registry.fly.io). The deploy has to run somewhere that can reach Fly.io. Options, waiting on Amen's pick:

1. **His Mac, with a coding agent running the commands** (recommended). Needs Node 24+, Docker Desktop and flyctl. `qm setup` asks for each key with hidden typing in his own Terminal, so no key passes through chat, and `deployment/.env` (which holds signing keys the live deployment depends on) stays on his Mac.
2. **A cloud coding session in an environment with full network access.** No installs on his Mac, but `deployment/.env` would live in a container that is later deleted, and the Anthropic key would have to be entered on the deployed Admin page instead of through `qm setup`.

## Checked against QM today (28 Nov 2026, QM main and CLI 0.1.18)

- Providers: `anthropic`, `openai`, `openrouter`. Matches the handoff.
- Default Anthropic model with `model` unset: `claude-opus-5`. Matches; `model` is pinned.
- Helper model for Anthropic: Haiku 5.5 (`claude-haiku-5-5`, marked auxiliary). Matches. QM's price table charges Haiku 5.5 more above 100,000 input tokens ($0.50 / $2.50 per million).
- QM's price table: Sonnet 5.5 $2 / $10, cache read $0.10; Opus 5.5 $4 / $20. Matches the handoff.
- Cap settings: `BUDGET_USD_PER_WINDOW` and `ORG_BUDGET_USD_PER_WINDOW` exist; the org spend-limit takes `{ "dailyUsd", "monthlyUsd" }`. Matches.

## Differences from the handoff, and QM's guide wins

- **Fly needs Fly Sprites for the agent's computers**, a usage-billed Fly.io product with its own `SPRITES_TOKEN`. The handoff did not mention it.
- **Gmail is not needed for Phase 1.** For an administrator-only deploy, QM's `qm admin-login` prints a one-time sign-in link (valid five minutes). Gmail SMTP is set up later, before parents are invited.
- **QM's own docs disagree in places.** `references/fly.md` still asks for a Fly "sandbox app", but QM's Fly README says that Fly Machines sandbox is retired, and the generated config has no sandbox app. Follow the current config (`sandbox.backend` `sprites`) and check this again at deploy time.
- Security posture Strict and Sharing Isolated are set on the Admin page after deploy; there is no config field for them.

## Expected Fly.io monthly cost (read 28 Nov 2026 on Fly's own pages)

| Item | Monthly |
|---|---|
| Core app, performance-2x with 4 GB, always on (QM's default) | $66.00 |
| Managed Postgres, Basic plan (QM creates this plan) | $38.00, plus storage at $0.28 per GB (about $2.80 for 10 GB) |
| Fly Sprites, agent computers, billed only while awake | about $1 to $5 for a pilot (estimate) |
| Tigris file storage | $0 under 5 GB |
| Shared IPv4 and IPv6 | $0 |
| **Total** | **about $108 to $112** |

Sources: https://docs.fly.io/about/pricing, https://fly.io/pricing-update/ (effective 1 Oct 2026), https://docs.fly.io/postgres, https://fly.io/sprites, https://www.tigrisdata.com/pricing.md. Model usage is billed separately by Anthropic (pilot estimate $30 to $55). Optional: QM's egress proxy, a small always-on machine at $3.69 a month, is not included.

## Waiting on Amen

0. **Phase A:** pick the Gmail route (recommended: the `gmail-tool/` server), then a yes before a Google Cloud project and sign-in app are created and before amen.mashariki@gmail.com is connected.
1. (Older, from the first plan.) Whether to start Phase 2 (the three skills) on the local copy now, or first deploy to Fly. Where to run the Fly deploy (options above) is still open.
2. His yes on the Fly.io cost above, before anything is created.
3. The Anthropic Console workspace, API key and $150 monthly spend limit (steps to follow).

Later: Gmail app password (before parents are invited); Family Setup Guide, field card and FAQ (Phase 3); two or three parent email addresses (Phase 6).

## Next steps once unblocked

From inside `deployment/`, following `deployment/deployment.md` and `references/fly.md`: `npm ci`, `fly auth whoami`, `sprite login`, `npm exec qm -- setup .` (set `ADMIN_GRANTS=amen.mashariki@gmail.com:org_admin`), `npm exec qm -- check`, `npm exec qm -- secrets push`, `plan`, `up`, `doctor`, `check --live`, `conformance`, `outputs --json`. Then `qm admin-login`, set Strict and Isolated on the Admin page, set the org spend-limit `{"dailyUsd":3}`, sign in, send a real message, confirm the sidebar title, and do the agent-computer proof.
