# Slack agent architecture (v0)

> **Status:** `ACTIVE` — Technical implementation SSOT for the headless Slack + Composio agent. **Product and v0 behavioral SSOT:** [DOC_APP_VISION.md](./DOC_APP_VISION.md).

## One-liner

A **headless Cloudflare Worker** receives **@mentions** from Slack (via Composio triggers), **auto-injects thread + recent channel context**, runs an **LLM agent** with **Composio meta tools** (whatever apps the operator connected in the Composio dashboard), and replies in-thread. This repo mainly owns the **system prompt** and **routing** — not hundreds of integrations.

## v0 decisions (locked)

| Topic | Decision |
|-------|----------|
| **Shape** | Headless agent; optional React `/status` page only (see [DOC_APP_VISION.md](./DOC_APP_VISION.md)) |
| **Ingress** | **@mention only** (no passive channel listen, no DMs in v0) |
| **Audience** | One **connected Slack workspace** (team tool, not multi-tenant SaaS yet) |
| **Context** | **Smart router (B):** code fetches context before LLM; agent does not need to remember to call Slack history tools |
| **Connect flow** | **Composio dashboard only** — operator connects apps at [Composio Connect](https://dashboard.composio.dev); no in-Slack Connect Links yet |
| **LLM (test)** | **Google Gemini 2.0 Flash** via `@composio/google` — free tier, native Composio provider, solid tool calling. Fallback: Groq (Llama) if Gemini limits hit |
| **Storage** | None in v0 — no Supabase, no run log DB |
| **React SPA** | Agent logic in Worker; optional `/status` in SPA per app vision |

## What we build vs what Composio owns

| Layer | Owner | Responsibility |
|-------|--------|----------------|
| Slack OAuth + Events | **Composio** (Slackbot toolkit + triggers) | App install, mention events, reply tools |
| App connectors (GitHub, etc.) | **Composio** (dashboard) | OAuth, token refresh, tool catalog |
| Tool discovery + execution | **Composio session** | Meta tools (`COMPOSIO_SEARCH_TOOLS`, `COMPOSIO_MANAGE_CONNECTIONS`, execute) |
| Context fetch (thread + channel) | **Our Worker** | Deterministic pre-LLM calls to Composio Slack tools |
| System prompt | **Our repo** | `prompts/system.md` or env var — persona, safety, reply style |
| User identity | **Our Worker** | Single workspace → fixed Composio `user_id` (e.g. `workspace:<team_id>`) |
| LLM loop | **Our Worker** | Gemini + Composio provider; run until text reply or max steps |
| Hosting | **Cloudflare Worker** | Public webhook URL for Composio triggers |

## Request flow

```mermaid
sequenceDiagram
    participant U as Slack user
    participant S as Slack
    participant C as Composio trigger
    participant W as CF Worker
    participant L as Gemini
    participant T as Composio tools

    U->>S: @agent do X
    S->>C: app_mention event
    C->>W: POST webhook (signed)
    W->>W: Verify signature, parse payload
    W->>T: Fetch thread (if thread_ts) + last N channel msgs
    T-->>W: Context JSON
    W->>L: system prompt + context + user message
    L->>T: meta/app tool calls (search, execute)
    T-->>L: tool results
    L-->>W: final reply text
    W->>T: Slackbot post message (same thread)
    T->>S: reply
    S->>U: agent response
```

## Smart router — context rules

**Input from trigger:** `channel`, `ts`, `thread_ts` (if reply), `text` (mention stripped), `user`, `team_id`.

**Before every LLM call:**

1. **If `thread_ts` is set** — call `SLACK_FETCH_MESSAGE_THREAD_FROM_A_CONVERSATION` with `channel` + parent `thread_ts` (= `thread_ts` for replies, or `ts` if mention is on thread parent).
2. **Always** — call `SLACK_FETCH_CONVERSATION_HISTORY` for last **N** messages in `channel` (default **N = 15**, env-tunable). Deduplicate against thread fetch.
3. **Format** — inject a single `## Slack context` block: channel id, thread flag, chronological messages (user, text, ts). Strip bot's own @mention from `text` for the user turn.
4. **Do not** rely on the LLM to call history tools for v0 — keeps behavior predictable and saves tokens.

**Composio toolkits for context fetch:** use **Slack** or **Slackbot** read tools with the workspace's connected Slack account (same connected account as triggers).

## Ingress: @mention only

- Use **Slackbot** toolkit (not user-level Slack) for bot identity, replies, and mention triggers.
- Composio trigger: app mention / bot mention event on Slackbot (configure when creating trigger in Composio dashboard or API).
- **Do not** subscribe to all channel messages — avoids noise and cost.
- **v0 excludes:** DMs, slash commands, passive listening.

## Identity & connected apps

**Single workspace model:**

```text
composio_user_id = "workspace:" + team_id
```

All apps connected in the Composio dashboard under this `user_id` are available to the agent. When moving beyond v0, map per Slack user instead.

**Dashboard connect flow (v0):**

1. Operator creates auth configs / connects Slackbot + Slack + desired apps in Composio dashboard.
2. Operator uses the **same** `user_id` string the Worker uses (`workspace:T123…`).
3. New app connected in dashboard → available on next @mention with **no deploy**.

## LLM choice (free testing)

**Primary: Gemini 2.0 Flash**

- Free tier via [Google AI Studio](https://aistudio.google.com/apikey)
- Composio: `@composio/google` + `@google/generative-ai`
- Worker runs a manual tool loop (Gemini returns function calls → Composio executes → feed back)

**Fallback: Groq** (Llama 3.x) — fast, free tier; use OpenAI-compatible API + `@composio/openai` if Gemini limits are an issue.

**Not v0:** OpenAI paid API, Anthropic, Cloudflare Workers AI (weaker tool loops for multi-step Composio runs).

## Worker layout (planned)

This boilerplate's `wrangler.jsonc` today is **SPA assets only**. v0 adds a **separate Worker entry** (or `main` + routes split):

```text
workers/
  slack-agent/
    index.ts          # webhook + agent loop
    context.ts        # smart router (thread + channel fetch)
    composio.ts       # session create, tool execute helpers
    prompts/
      system.md       # editable system prompt SSOT
```

Env secrets (Worker, not `.env` for production):

| Secret | Purpose |
|--------|---------|
| `COMPOSIO_API_KEY` | Composio project |
| `COMPOSIO_WEBHOOK_SECRET` | Verify trigger payloads |
| `GEMINI_API_KEY` | LLM |
| `COMPOSIO_USER_ID` | Optional override; default `workspace:{team_id}` from event |
| `CHANNEL_CONTEXT_LIMIT` | Optional; default `15` |

## System prompt (our only “product surface” for v0)

The Worker loads a static prompt that defines:

- Role: helpful Slack teammate with access to connected tools
- When to use tools vs answer from context
- Reply format: concise, Slack markdown, reply in thread
- Safety: no destructive actions without explicit user confirmation in the mention
- Boundaries: only act on @mentions; cite which tool/app was used when relevant

Stored in repo as `prompts/system.md` (path TBD when implementing).

## Explicit non-goals (v0)

- Multi-workspace / multi-tenant signup
- In-Slack “connect GitHub” OAuth flows
- Persistent memory across unrelated threads
- Debug React UI
- Supabase
- Airtable
- Listening to channels without @mention

## Implementation order

1. **Composio setup** — Slackbot connected, trigger → webhook URL, test apps connected under `workspace:<team_id>`
2. **Worker skeleton** — verify webhook, parse mention payload
3. **Smart router** — thread + channel context fetch
4. **Agent loop** — Gemini + Composio session (all toolkits, meta tools on)
5. **Reply in thread** — Slackbot post message
6. **Deploy Worker** — public URL, register in Composio
7. **End-to-end test** — @mention in Slack → tool action (e.g. GitHub list repos)

## Open for v1 (not blocking v0)

- Debug UI (prompt editor, run log)
- Per-user `user_id` instead of workspace-wide
- In-Slack Connect Links via `COMPOSIO_MANAGE_CONNECTIONS`
- Supabase for prompt versioning + audit log
- DM ingress

## References

- [Composio sessions](https://docs.composio.dev/docs/how-composio-works)
- [Composio Slack toolkit](https://docs.composio.dev/toolkits/slack)
- [Composio Slackbot toolkit](https://docs.composio.dev/toolkits/slackbot)
- [Composio triggers / webhooks](https://docs.composio.dev/docs/triggers)
- [Composio Google provider](https://docs.composio.dev/docs/providers/google)
- [DOC_APP_VISION.md](./DOC_APP_VISION.md) — problem, persona, north star
