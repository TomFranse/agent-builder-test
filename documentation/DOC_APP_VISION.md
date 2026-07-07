# App vision & goals

> **Vision status:** `ACTIVE` — Product and v0 behavioral SSOT for this fork. Agents read this before ambiguous product or UX work. **Technical implementation:** [DOC_SLACK_AGENT.md](./DOC_SLACK_AGENT.md).

---

## Problem statement

Teams live in Slack, but most automations are brittle: one-off bots, Zapier flows, or manual copy-paste between tools. Conversation context is scattered across threads and channels, so nothing reliably “remembers” what was decided or what still needs doing.

A headless agent that responds to @mentions and acts through real tools (via Composio) closes that gap: users stay in Slack while the agent reads the thread, uses connected apps, and replies in-channel—without rebuilding integrations for every new workflow.

---

## User persona

- **Slack user (any workspace member):** @mentions the bot in a channel or thread; expects a useful reply or action without leaving Slack.
- **Operator (builder):** Connects Slackbot and apps in the [Composio dashboard](https://dashboard.composio.dev); edits the system prompt in this repo; monitors `/status` and Worker logs.

**Goals:** Ask in context; get answers and actions across connected apps; add new apps in Composio without redeploying agent code.

**Frustrations:** Context lost across threads; custom glue per integration; bots that cannot see the conversation.

**Constraints:** One Slack workspace in v0; secrets server-side; dashboard-only app connections in v0.

---

## App’s role

**In one sentence:** A headless @mention Slack agent that auto-loads thread and channel context, runs an LLM with Composio tools for apps the operator connected, and replies in-thread—while this repo owns the system prompt and routing only.

- **It is not:** A Slack replacement; passive channel listener; multi-tenant SaaS (v0); in-chat OAuth onboarding (v0).
- **Integrates with / assumes:** Slackbot + Composio (triggers, tools, dashboard connections), Cloudflare Worker, Gemini (test LLM). Supabase auth and persistent memory deferred.

---

## v0 success criterion

> Any workspace member @mentions the bot in a channel where it is invited → the bot fetches Slack context → performs **at least one action** on **whichever app the operator already connected** in Composio → replies **in the same thread**.

That single end-to-end loop is the proof v0 works. The specific app (GitHub, Linear, etc.) is the operator’s choice—not fixed in the spec.

---

## North-star goals

1. @mention → useful reply with thread + recent channel context injected automatically (not left to the LLM to fetch).
2. New Composio dashboard connection → available on the next @mention without code deploy.
3. Minimal moving parts: Worker + prompt file + Composio; optional operator visibility via `/status`.

---

## v0 scope — in

| Area | Decision |
|------|----------|
| **Ingress** | @mention only (Composio Slackbot trigger → Worker webhook) |
| **Channels** | Public or private channels where the bot is a member |
| **Who can invoke** | Any workspace member |
| **Bot-to-bot** | Ignore @mentions from other bots |
| **Context** | Smart router: auto-fetch thread (if `thread_ts`) + last **15** channel messages before LLM |
| **Credentials** | One Composio `user_id` per workspace (`workspace:{team_id}`)—all tool actions use the **operator’s** connected accounts (shared bot) |
| **Connect flow** | Composio dashboard only; unconnected app → reply telling user to connect that app in the dashboard |
| **Tool writes** | No hard confirmation gate; LLM/system prompt guides caution (accepted v0 risk) |
| **Reply placement** | Always in thread (start thread on top-level mention if needed) |
| **While waiting** | Silent until final reply or error (no ack, no typing indicator) |
| **Concurrency** | Parallel @mentions in different threads OK |
| **Failure** | Short error reply in thread + Worker log |
| **LLM** | Gemini 2.0 Flash (free tier); Groq fallback if limits hit |
| **System prompt** | `prompts/system.md` in repo—change requires deploy |
| **React SPA** | **Only** optional `/status`: Worker reachable, Composio `user_id`, connected toolkit count (no secrets) |
| **Deploy** | Ride existing Cloudflare Workers Builds + `develop` / `main` pipeline in this repo |

---

## v0 scope — out (non-goals)

### Will NOT do

| Item | Status |
|------|--------|
| DMs, slash commands, passive channel listening | **Excluded** v0 |
| In-Slack Connect Links (`COMPOSIO_MANAGE_CONNECTIONS` in chat) | **Deferred** v1 |
| Per-Slack-user connected accounts | **Deferred** v1 |
| Hard confirmation gate before write/delete tool calls | **Excluded** v0 |
| Run history UI (what tools ran, why) | **Deferred** v1 |
| Supabase, persistent cross-thread memory | **Deferred** |
| Multi-workspace / multi-tenant signup | **Excluded** v0 |
| Full debug / admin UI | **Deferred** v1 |

### Will NOT touch

| Neighbor | Boundary |
|----------|----------|
| React SPA (beyond `/status`) | **Excluded** v0—no changes to auth, ProfileMenu, tasks UI, etc. |
| Supabase auth flows | **Excluded** v0 |
| Airtable integration | **Excluded** |
| Boilerplate onboarding backlog items | Deferred until agent v0 ships |

---

## Behavioral spec (product)

### Happy path

1. User @mentions bot in an invited channel (optionally inside a thread).
2. Composio delivers signed webhook to Worker.
3. Worker loads context (thread + ~15 recent channel messages), strips the @mention from user text.
4. Worker runs LLM with `prompts/system.md` + context + user message; Composio session uses operator’s connected toolkits.
5. Agent may call Composio tools (including at least one on a connected third-party app for v0 proof).
6. Bot posts final answer in the same thread.

### Edge behaviors

| Situation | v0 behavior |
|-----------|-------------|
| User asks for app not connected | Reply: app not connected; connect it in Composio dashboard |
| LLM or tool fails | Short error in thread; details in Worker logs only |
| Another bot @mentions agent | Ignored |
| Two simultaneous @mentions | Both handled in parallel |
| Teammate asks for GitHub action | Runs as **operator’s** GitHub (shared credentials) |

### System prompt must cover (guidance, not code gates)

- Role: helpful Slack teammate with access to connected tools
- Prefer tools when the request needs external data or action
- Concise Slack markdown; always reply in thread
- Name which app/tool was used when relevant
- Discourage destructive actions unless the user explicitly asked in the mention

---

## Accepted tradeoffs (v0)

- **Shared operator credentials** — teammates trigger actions on the operator’s connected accounts.
- **No write confirmation** — faster to ship; higher blast radius if the LLM misjudges.
- **Silent wait** — no progress indicator while the agent runs.
- **No run audit UI** — operator uses Worker logs and Composio dashboard only.

---

## Neighbor map (ride vs new)

| Existing functionality | Relationship |
|------------------------|--------------|
| Cloudflare Workers Builds deploy | **Ride** — same pipeline |
| React SPA | **Ride minimally** — add `/status` only |
| Composio dashboard | **Ride** — sole app-connection path for v0 |
| Supabase / MUI auth | **No touch** |

---

## Open for v1+ (not blocking v0)

- Per-user Composio `user_id` mapped from Slack user
- In-Slack Connect Links when a tool needs auth
- Run log / debug UI
- Prompt editing without deploy
- DM ingress; channel restrictions; allowlists
- Hard gates on destructive tool calls

---

## References

- [DOC_SLACK_AGENT.md](./DOC_SLACK_AGENT.md) — Worker layout, Composio tool names, env secrets, sequence diagram
- [DOC_INDEX.md](./DOC_INDEX.md) — documentation map
