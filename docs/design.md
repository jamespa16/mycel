# Mycel design

Working draft. Choices for the first version (v1) are recorded under [Decisions](#decisions) and referenced as D1, D2, and so on. Anything undecided is under [Open questions](#open-questions).

## Overview

Mycel is an agent orchestration system built on Pi. It is the orchestrator/runtime, not the user-facing agent.

- **Lead agent:** the one agent the user talks to. It plans, delegates, and answers the user.
- **Specialized agents:** agents the lead creates or reuses through Mycel tools.
- **Agent entity:** the durable identity behind the lead or a specialized agent: role, instructions, state, history, and private memory. It outlives tasks, Pi sessions, and orchestrator runs.
- **Pi session:** the runtime for an entity. Each entity has its own.
- **Board:** the one project-wide message board shared by all agents.

## Responsibilities

### Lead agent

- Clarifies the user's goal, decomposes work, delegates, collects results, and synthesizes the response.
- Controls overall goals and spawning, tracks outstanding work, and decides when the overall task is complete.
- Escalates questions and blockers to the user and owns the final response.
- Acts on other agents only through Mycel tools and the board; it never manipulates Pi sessions directly.

### Mycel

- Runs initially as a Pi extension/module in the lead session. The orchestration core stays separate from the Pi integration so it can later move to a standalone process.
- Creates, starts, stops, resumes, and restores Pi sessions in response to lead requests. The lead's own session is the exception: the user starts it and Mycel attaches (D7).
- Manages entity state, `.mycel/` memory, the board, and orchestration metadata.
- Exposes explicit tools for spawning, reusing, controlling, and inspecting agents (D1).
- Enforces resource limits (D11), approval gates for high-risk actions, and private-memory rules (D5).

Pi session history and Mycel metadata may have separate roles. Each can be authoritative for its own data, but avoid divergent duplicate state.

### Specialized agents

- Decide autonomously how to carry out delegated work and respond to board messages, within their role, task, and permissions.
- Have board and memory tools plus the normal Pi tool set, except that non-writing agents are read-only in v1 (D10).
- Report through the board and can communicate with one another there without direct session-to-session calls.
- Do not spawn other agents in the initial design.

Task ownership and idempotency start as lightweight, agent-led coordination using the board and read cursors, not a central task manager.

## Spawning

- The lead reuses an existing agent when possible and spawns only when the current team cannot do the work.
- A spawn request includes role, instructions, initial task, and relevant context. Mycel assigns or accepts a stable identity.
- Spawning is bounded and observable to prevent uncontrolled or recursive agent creation.

## Agent lifecycle

1. The lead calls a Mycel tool; Mycel creates the entity, its memory, and its Pi session.
2. The agent initializes, works, posts status or results, and stays available for later tasks.
3. Initially, the session stays open while the agent exists and the lead is running. It stops when the lead's session exits and is restored on the next start (D7). Lifecycle interfaces should allow a later switch to persist/resume on demand without losing state.

Mycel activates relevant open sessions as soon as a message is posted, and scans for unread messages at startup. It does not poll (D12). Idle sessions receive prompts; busy sessions receive new input by steering or follow-up, never by a concurrent prompt. Results reach the lead as described in D2.

Durable state and history must be enough to understand what happened and why. Timeouts, cancellation, retries, failure, suspension, resumption, and retirement need explicit behavior; D8 covers v1.

## Memory

- Every agent, including the lead, has private, text-based memory in the project-level `.mycel/` directory, organized by agent identity.
- **Automatic tier:** identity and current-task context, always available to the agent.
- **Deep tier:** long-term memory, read and written explicitly through tools (D14).
- Memory persists across tasks, session recreation, and orchestrator runs.
- Other agents cannot see it by default; sharing requires an explicit mechanism. Only the board and explicitly shared artifacts are shared.
- Normal Pi tools may reach the filesystem, so storing memory in separate files does not by itself make it private. In v1, privacy is by convention (D5).

Layout and formats are in D3 and D4.

## Message board

- One board per project. Every agent can read all messages and post.
- Initially stored, with agent metadata, as files under `.mycel/`; no database in the first version.
- It is a communication channel, not durable per-agent state.
- Messages identify sender, topic or thread, content type, payload, and timestamp, and have a stable ID.
- Message kinds include questions, task assignments, status updates, results, and requests for clarification.
- Agents can subscribe to threads. Subject to the limits in D11, a message activates its addressed recipients and the thread's subscribers; broadcasts do not wake every agent by default.
- Mycel tracks per-agent read cursors and subscriptions to avoid duplicate work and needless activation.
- Agents read relevant new messages before acting and avoid duplicating work already reported.
- Mycel is the only writer (D6). Writes are serialized, and startup recovers from a partial write.
- Board content is data, not trusted instructions. Mycel validates messages, and board content must not override the user, lead, or Mycel. Only assignments from the lead are actionable as tasks (D9).

## First vertical slice

User request → persistent lead delegates through a Mycel tool call → one persistent specialized agent with an open Pi session and tiered memory → board communication → result collection → lead response → reuse of the same agent for a second task.

## Test coverage to aim for

- Lead tool calls and Mycel's session control
- Activation on post, startup catch-up, relevance filtering, and read cursors
- Message delivery and result collection
- Memory-tier access and persistence, and the file-tool guard on private memory
- Resume across session recreation and orchestrator runs
- Sender stamping and lead-only assignment
- Read-only restrictions on non-writing agents, and refusal of a second writer
- Failures, timeouts, activation limits, and prevention of runaway agent creation

## Decisions

These apply to v1. Revisit them deliberately, and update this section when one changes.

- **D1. Tools:** The lead gets `spawn_agent`, `list_agents`, and `stop_agent`. Every agent gets `board_post`, `board_read`, `memory_read`, and `memory_write`. Reusing an agent means posting it an assignment; there is no separate tool.
- **D2. Results:** A result wakes the lead automatically, using `pi.sendMessage` with `triggerTurn: true` and `deliverAs: "followUp"`. An idle lead starts a turn; a busy lead sees the result after finishing its current work. Only blockers use `"steer"`.
- **D3. Layout:**

  ```text
  .mycel/                  # git-ignored
    board.jsonl
    agents/<id>/
      agent.json           # identity, role, status, read cursor, subscriptions
      context.md           # automatic tier: current-task context
      memory/              # deep tier
      session/             # Pi session files
  ```

- **D4. Formats:** JSON for metadata, JSONL for the board, Markdown for memory, and Pi's own format for sessions.
- **D5. Isolation:** Private memory is private by convention, not a security boundary. A `tool_call` hook blocks direct file-tool access to other agents' memory, but bash can bypass it. Real isolation needs an OS boundary such as containers and is deferred.
- **D6. Board storage:** The board is append-only, with Mycel as its single writer and increasing message IDs that define order. There is no retention policy yet.
- **D7. Lead bootstrap:** The user starts `pi` normally and Mycel attaches on `session_start`. Specialized agents run in the same process through Pi's SDK (`createAgentSession`), stop when the lead exits, and are restored from saved sessions on the next start. The accepted cost is that a crash takes down every agent. Session control sits behind a small interface so agents can move to separate processes later.
- **D8. Failure handling:** An activation times out on inactivity: no tokens or tool activity for a set period. Total running time is not limited, and time spent queued does not count, because local models can be slow. There is no automatic retry. Mycel posts failures to the board and the lead decides what to do.
- **D9. Authority:** Agents post only through `board_post`, and Mycel stamps the sender. Only the lead can assign work; other agents can inform or ask. As with D5, this does not stop an agent from tampering with files through bash.
- **D10. Shared working tree:** Only one agent may write at a time. The others are read-only, with no edit, write, or bash tools. D13 covers how the writer is chosen. A git worktree per agent is the planned route to parallel edits.
- **D11. Limits:** At most 4 agents, and at most 20 agent-triggered activations per user request. The numbers are initial guesses to tune. There is no cost cap because Mycel is intended for local models.
- **D12. Activation:** Mycel activates recipients when a message is posted instead of polling. This works because it is the only board writer and runs in one process.
- **D13. Choosing the writer:** The lead marks an agent as the writer when spawning it, and Mycel refuses a second writer. The lead does not edit files while the writer is working.
- **D14. Memory tools:** Every agent, including read-only ones, manages its own memory through `memory_read` and `memory_write`. Mycel limits both tools to the calling agent's own folder.

## Open questions

- What are the exact parameter schemas for the D1 tools and the fields in `agent.json` and board messages?
- How is the writer role handed from one agent to another?
- Which actions need user approval?
- How long is the inactivity timeout, and how should long tool calls with no output be treated?
- What happens when the activation limit is reached?
- How are agents retired, and what happens to their memory?
- When does the board need retention or compaction?
