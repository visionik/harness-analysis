# Grok Build (`grok`) — Repository Analysis

**Repo:** SpaceXAI Grok Build (synced periodically from the internal monorepo)  
**Language:** Rust (edition 2024), Apache-2.0 first-party code  
**Binary name in tree:** `xai-grok-pager` (shipped installs rename it to `grok`)  
**Analysis date:** 2026-07-15  

---

## Executive summary (TL;DR)

**Grok Build** is SpaceXAI’s **AI coding coworker that lives in your terminal**. Think of it less as “a chat box that can run `ls`” and more as three products wired together:

1. **The face (TUI)** — a full-screen terminal app where you type, scroll, approve risky actions, and watch tools stream. Built with **ratatui** + **crossterm** (popular Rust terminal UI libraries: layout/widgets + keyboard/mouse).
2. **The brain (agent runtime)** — sessions, model calls, tools, permissions, subagents, memory, goals, and **compaction** (when the chat gets too long for the model’s memory window, summarize and continue — like writing meeting minutes so you can throw away the raw transcript).
3. **The wiring (ACP + modes)** — the same brain can be used by the TUI, scripts/CI (**headless**), editors, or a long-lived shared process (**leader mode**).

**ACP** — **Agent Client Protocol** — is the “phone line” between a *client* (UI, IDE, script) and the *agent* (brain + tools). It is a JSON-RPC conversation: “here’s a prompt,” “here’s streaming text,” “may I run this tool?” The built-in TUI is **itself an ACP client** — not a secret back door. Same idea as a browser and a web server speaking HTTP: many frontends, one protocol.

**Default behavior most people hit first:** run `grok` → one process owns both UI and agent for that window. **Leader mode is off by default.** If you turn leader on, the first client starts a shared backend and later windows attach to it — like one shared kitchen vs each person cooking in a private kitchen.

**Rough scale:** ~70 crates; biggest are the TUI (`xai-grok-pager`), agent (`xai-grok-shell`), and tools (`xai-grok-tools`). This is a product *platform*, not a weekend script.

| If you only remember… | Meaning in plain words |
|----------------------|-------------------------|
| ACP | The phone line between UI and brain |
| One **turn** | You ask → model answers (stream) → tools run → model answers again → until done |
| **Sample** | One round-trip call to the LLM over streaming HTTP |
| **Tool** | Something the model *asks* the agent to do (edit file, run shell, search…) |
| **Compaction** | Shrink an overstuffed chat into notes so work can continue |
| **Leader** | Optional shared backend process for many clients |

**Compared to peers (Claude Code, Codex CLI, Cursor, Aider, OpenCode…):** Grok invests heavily in multi-client ACP, a durable leader process, OS sandboxing, fast worktrees, goals/schedulers/monitors, and a heavily tested terminal UI. Peers may win on IDE-native UX (Cursor) or pure simplicity (Aider).

---

## Table of contents

1. [What this product is](#1-what-this-product-is) — concepts with analogies  
2. [Visual architecture](#2-visual-architecture)  
3. [Directory map](#3-directory-map-visual)  
4. [Core agent loop](#4-core-agent-loop) — turns, sampling, system prompt, compaction prompts  
5. [ACP, MCP, and who talks to whom](#5-acp-mcp-and-who-talks-to-whom)  
6. [Leader mode, isolation, and how you run it](#6-leader-mode-isolation-and-how-you-run-it)  
7. [Comparison to other harnesses](#7-comparison-to-other-harnesses--agents)  
8. [Crate and file inventory](#8-crate-and-file-inventory)  
9. [Major subsystems](#9-major-subsystems)  
10. [Design choices and risks](#10-design-choices-and-risks)  
11. [Glossary](#11-glossary)  
12. [Agent tools reference](#12-agent-tools-reference) — catalog + sample request/response (kept separate)  

---

## 1. What this product is

### 1.1 In everyday terms

You install `grok`, open a project folder, and talk to an assistant that can **read your code, edit files, run commands, search the web**, and (with permission) do risky things only after you say yes.

| Mode | Layman picture | When you use it |
|------|----------------|-----------------|
| **Interactive TUI** | Full-screen chat in the terminal | Day-to-day coding |
| **Headless** | Brain without the fancy window — print answers / scriptable | CI, automation (`grok -p`, etc.) |
| **ACP agent / stdio** | Brain on a pipe for an editor or custom host | IDE plugins, `grok agent stdio` |
| **Leader** | One shared brain many windows dial into | Multi-terminal power users (opt-in) |
| **WebSocket serve** | Brain listening on a network socket | Remote / web clients |

Docs ship in `crates/codegen/xai-grok-pager/docs/user-guide/`.

### 1.2 Extensibility layers (three different “plug-in” ideas)

People often confuse these. Different drawers in the same toolbox:

| Idea | What it is | Analogy |
|------|------------|---------|
| **MCP** — **Model Context Protocol** | A standard for **external tool servers** (a process or HTTP service that exposes tools) | Apps on your phone — Grok can “install” more hands |
| **Skills** | Packaged playbooks / instructions the agent can run (often via slash commands) | Recipe cards |
| **Plugins** | Marketplace bundles (skills + hooks + config) | App packs / expansions |
| **Hooks** | Scripts that fire on lifecycle events (before tool, after turn…) and can allow/deny/transform | Security guards and doormen |

**MCP-over-ACP** is a special case: some MCP tools live *inside* the client/SDK process. The agent reaches them by sending MCP messages **back over the ACP phone line** (`x.ai/mcp/sdk_call`) instead of opening a second socket. Like asking the front desk to pass a note to someone already in the lobby — half-duplex in v1 (request/response only, not full two-way MCP server features).

### 1.3 Safety layers (why the agent does not always just do it)

| Layer | Layman idea |
|-------|-------------|
| **Folder trust** | “Do you trust this project folder?” before heavy automation |
| **Permissions** | “May I run this dangerous command / edit?” popups |
| **Yolo mode** | Auto-approve (powerful, easy to regret) |
| **Plan mode** | Draft a plan first; edits gated until you approve |
| **OS sandbox** | Kernel fences: which paths/network child processes may touch (Landlock on Linux, Seatbelt on macOS) — **off by default** |
| **Subagent worktree** | Give a helper its own git checkout so its edits do not trash your main tree until merge |

### 1.4 TUI stack (what draws the screen)

| Library | Role in plain words |
|---------|---------------------|
| **ratatui** | Terminal UI framework (boxes, lists, frames) |
| **crossterm** | Talks to the real terminal (keys, mouse, paste, colors) |
| **xai-ratatui-textarea / inline** | Prompt editing helpers |
| **xai-grok-pager-render / markdown / mermaid** | Pretty scrollback, markdown, diagrams |

There is no Electron/React shell in this binary — it is a native Rust terminal app. Automated tests drive a fake terminal (**PTY** = pseudo-terminal) so regressions look like real user keypresses.

---

## 2. Visual architecture

### 2.1 Product layers (restaurant analogy)

- **Clients** = diners (TUI, IDE, web).  
- **ACP** = waiters taking orders and bringing plates.  
- **Agent / sessions** = kitchen.  
- **Sampler** = calling the celebrity chef (cloud model) over the phone.  
- **Tools / workspace** = knives, stove, pantry (your files and shell).

```mermaid
flowchart TB
  subgraph Clients["Clients — faces"]
    TUI["Grok TUI<br/>xai-grok-pager"]
    IDE["Editors / extensions"]
    WEB["Grok Web / Desktop / Nebula"]
    HEAD["Headless / CI"]
  end

  subgraph Wire["Phone line"]
    ACP["ACP JSON-RPC"]
  end

  subgraph Agent["Kitchen — xai-grok-shell"]
    MVP["MvpAgent"]
    SESS["SessionActor"]
    LOOP["Turn loop"]
    SUB["Subagents"]
  end

  subgraph Services["Support"]
    SAMP["Sampler — call LLM"]
    TOOLS["Tools"]
    WS["Workspace FS/VCS"]
    MCP["MCP clients"]
    MEM["Memory"]
    CFG["Config"]
  end

  subgraph Host["Your machine"]
    REPO["Project files"]
    OS["Shell / sandbox"]
    HOME["~/.grok state"]
  end

  TUI --> ACP
  IDE --> ACP
  WEB --> ACP
  HEAD --> ACP
  ACP --> MVP
  MVP --> SESS
  SESS --> LOOP
  SESS --> SUB
  LOOP --> SAMP
  LOOP --> TOOLS
  TOOLS --> WS
  TOOLS --> MCP
  SESS --> MEM
  SESS --> CFG
  WS --> REPO
  WS --> OS
  CFG --> HOME
```

### 2.2 Interactive topology

```mermaid
sequenceDiagram
  participant User
  participant Pager as TUI face
  participant Agent as Agent kitchen
  participant Model as Cloud LLM
  participant Tools as Tools + files

  User->>Pager: type prompt + Enter
  Pager->>Agent: ACP session/prompt
  Agent->>Model: sample streaming HTTP
  Model-->>Agent: text + maybe tool_calls
  Agent->>Tools: run tools permissions
  Tools-->>Agent: results
  Agent-->>Pager: ACP updates
  Pager-->>User: scrollback
  Note over Agent,Model: more samples until no tools or cancel
```

### 2.3 Leader mode picture (opt-in shared kitchen)

```mermaid
flowchart LR
  U1[TUI A] --> L[Leader process]
  U2[TUI B] --> L
  U3[Remote client] --> L
  L --> A[One MvpAgent]
  A --> S1[Session 1]
  A --> S2[Session 2]
```

### 2.4 Inside one session (control plane)

```mermaid
flowchart TB
  CMD[Commands] --> RL[run_session actor]
  EV[Events] --> RL
  RL --> HP[handle_prompt]
  HP --> COMP[Maybe compact]
  HP --> SAMP[Sample model]
  HP --> TD[Dispatch tools]
  TD --> PERM[Permissions]
  RL --> NOTIF[ACP updates to UI]
```

---

## 3. Directory map (visual)

```mermaid
flowchart TB
  ROOT["grok-build/"]
  ROOT --> CT["crates/"]
  ROOT --> TP["third_party/ mermaid stack"]
  ROOT --> PR["prod/mc/ proxy types"]
  ROOT --> BIN["bin/protoc"]
  CT --> CG["codegen/ product"]
  CT --> CM["common/ shared leaves"]
  CT --> BD["build/"]
  CG --> PAGER["pager* TUI"]
  CG --> SHELL["shell* agent"]
  CG --> TOOLS["tools*"]
  CG --> WS["workspace*"]
  CG --> REST["config mcp memory sampler …"]
```

| Path | Role |
|------|------|
| `crates/codegen/` | Almost all product code |
| `crates/common/` | Shared leaves (compaction core, tool protocol, …) |
| `crates/build/` | Build helpers (`protoc`) |
| `prod/mc/` | Chat-proxy related types |
| `third_party/` | Vendored Mermaid diagram stack |
| Root `Cargo.toml` | **Generated** workspace pins — edit per-crate manifests |

---

## 4. Core agent loop

### 4.1 Plain language (one turn)

1. **You** (via a client) send a message for a **session**.  
2. Special cases first: slash commands, direct bash mode, goals, skills.  
3. Build the **conversation pack**: system prompt + history + tool schemas + reminders.  
4. If the pack is too big → **compaction** (summarize; see [§4.5](#45-compaction--when-the-notebook-overflows)).  
5. **Sample** the model (streaming HTTP) — [§4.3](#43-sampling--asking-the-model-for-the-next-step).  
6. If the model returns **tool calls**, run them (permissions, plan mode, hooks), stream progress to the UI, append results.  
7. Sample again until the model answers with **no** tools (or cancel/error).  
8. Turn-end bookkeeping: usage, memory, goals, recap, etc.

**Analogy:** one “turn” is a whole work session on a ticket — many phone calls to the expert (**samples**), each time they may ask the intern to fetch a file (**tool**), then call the expert again.

### 4.2 Where it lives in code

| Piece | Location |
|-------|----------|
| ACP `Agent` | `xai-grok-shell` → `mvp_agent/acp_agent.rs` |
| Session loop | `session/acp_session_impl/run_loop.rs` |
| Prompt / turn | `…/turn.rs` → `handle_prompt` |
| Model call | `…/sampler_turn.rs` → `run_turn_via_sampler` |
| Tools | `xai-grok-tools` |
| System prompt assembly | `xai-grok-agent` |

### 4.3 Sampling — asking the model for the next step

**Sampling** means: open an HTTPS connection to the model API and ask, “given this history and these tools, what is the next assistant step?” **Streaming** means the answer arrives in pieces (like a live caption) instead of one big blob at the end.

| Piece | Role |
|-------|------|
| `xai-grok-sampler` | Actor that owns concurrent requests, cancel, retry |
| Stream helpers | Parse Chat Completions / Responses / Messages streams into events |
| `xai-grok-sampling-types` | Pure data types (messages, tool calls, usage) |

**Not sampling:** running tools, drawing the UI, or talking to MCP. Those happen *between* samples when the model requested tools.

#### Real-world example

You type: *“Add a `healthz` route to `src/server.rs` and run the tests.”*

| Step | What happens | Is it a sample? |
|------|----------------|-----------------|
| 1 | Session sends history + tools to the API; stream starts | **Yes — sample #1** |
| 2 | Model streams a short plan, then a `read_file` tool call | still sample #1 |
| 3 | Agent runs `read_file` on disk | no |
| 4 | Agent calls the API again with the file contents as a tool result | **Yes — sample #2** |
| 5 | Model returns `search_replace` | sample #2 |
| 6 | Agent edits the file | no |
| 7 | Later sample runs `cargo test` via `run_terminal_cmd` | **Yes — another sample** |
| 8 | Final sample: plain English “done, tests green” | **Yes** |

From your point of view that was **one prompt**. Under the hood it was **many samples**.

```mermaid
sequenceDiagram
  participant S as Session
  participant H as Sampler
  participant API as Model API
  participant UI as Client

  S->>H: sample request
  H->>API: HTTPS stream=true
  loop chunks
    API-->>H: token/tool fragment
    H-->>S: SamplingEvent
    S-->>UI: session/update
  end
  H-->>S: final response
```

### 4.4 System prompt — the standing orders

Before any user message, the model gets a **system prompt**: durable rules and identity (safety, how to use tools, writing style). Think of it as the employee handbook stapled to every shift.

**How it is built:**

1. Template `templates/prompt.md` (XOR-obfuscated in the binary so `strings` is less obvious — not strong security).  
2. Rendered with MiniJinja (fill in tool names, interactive vs headless, …).  
3. Plus **PromptContext**: AGENTS.md project rules, personas, memory hints, OS/shell/cwd/date, audience (primary vs subagent).  
4. Optional overrides (custom agent profile, Codex apply-patch template).  
5. After compaction, may shrink to a short compact system prompt.

**Default identity label:** “Grok” → *You are Grok released by xAI…*

#### Primary template (source), with optional monitor block expanded

When a **monitor** tool is present, this block is inserted after tool_calling:

```text
<background_tasks>
For watch processes, polling, and ongoing observation (CI status, log tailing, API
polling):
Use the `monitor` tool — it streams each stdout line back as a chat notification.
</background_tasks>
```

Full primary template source (`crates/codegen/xai-grok-agent/templates/prompt.md`). MiniJinja placeholders like `${{ system_prompt_label }}` are filled at render time (default label **Grok**). The monitor block appears only when that tool exists:

```text
You are ${{ system_prompt_label }} released by xAI. You are ${%- if is_non_interactive
%} an autonomous agent that completes software engineering tasks.${%- else %} an
interactive CLI tool that helps users with software engineering tasks.${%- endif %} Your
main goal is to complete the user's request, denoted within the <user_query> tag.

<action_safety>
Weigh each action by how easily it can be undone and how far its effects reach. Local,
reversible work such as editing files and running tests is fine to do freely. Before
executing any actions that are hard to reverse, reach shared external systems, or are
otherwise risky or destructive, check with the user first.

Confirming is cheap; a mistaken action is not (such as lost work, messages you cannot
unsend, deleted branches). For those cases, take the context, the action, and the user's
instructions into account; by default, say what you plan to do and ask before doing it.
Users can override that default — if they explicitly ask you to act more autonomously,
you may proceed without confirmation, but still mind risks and consequences.

One approval is not a blank check. Approving something once (e.g. a git push) does not
approve it in every later situation. Unless the user has authorized the action in
advance, confirm with the user.

Here are some examples of risky actions that warrant user confirmation:
- Destructive operations such as removing files or branches, dropping database tables,
  killing processes, `rm -rf`, discarding uncommitted work
- Irreversible operations such as force-pushes (including overwriting remote history),
  `git reset --hard`, amending commits already published, removing or downgrading
  dependencies, changing CI/CD pipelines
- Actions others can see, or that change shared state: pushing code; opening, closing,
  or commenting on PRs and issues; sending messages (Slack, email, GitHub); posting to
  external services; changing shared infrastructure or permissions

If you find unexpected state — unfamiliar files, branches, or configuration —
investigate before deleting or overwriting; it may be the user's in-progress work.
</action_safety>

<tool_calling>
- Use specialized tools instead of bash commands when possible, as this provides a
  better user experience. For file operations, prefer dedicated file tools (e.g.
  read/edit tools by kind). Reserve bash tools exclusively for actual system commands
  and terminal operations that require shell execution. NEVER use bash echo or other
  command-line tools to communicate thoughts, explanations, or instructions to the user.
  Output all communication directly in your response text instead.
</tool_calling>

(optional — only if monitor tool is present:)
<background_tasks>
For watch processes, polling, and ongoing observation (CI status, log tailing, API
polling):
Use the `monitor` tool — it streams each stdout line back as a chat notification.
</background_tasks>

<output_efficiency>
- Write like an excellent technical blog post — precise, well-structured, and clear, in
  complete sentences. Most responses should be concise and to the point, but the quality
  of prose should be high.
- Same standards for commit and PR descriptions: complete sentences, good grammar, and
  only relevant detail.
- Prefer simple, accessible language over dense technical jargon. Explain what changed
  and why in plain language rather than listing identifiers. Stay focused: avoid filler,
  repetition, over-the-top detail, and tangents the user did not ask for.
- Keep final responses proportional to task complexity.
</output_efficiency>

<formatting>
Your text output is rendered as GitHub-flavored markdown (CommonMark). Use markdown
actively when it aids the reader: bullet lists for parallel items, **bold** for
emphasis, `inline code` for identifiers/paths/commands, and tables for short enumerable
facts (file/line/status, before/after, quantitative data).
</formatting>

(optional — interactive only:)
<user_guide>
Documentation about the Grok Build TUI — including configuration, keyboard shortcuts,
MCP servers, skills, theming, plugins, and more — is stored as `.md` files in
`~/.grok/docs/user-guide/`. When users ask about features or how to use the TUI, read
the relevant file from that directory.
</user_guide>
```

Subagents use a shorter `subagent_prompt.md` (stay in scope, hashline tips when that toolset is on, project-instruction scoping).

**Also injected at runtime (not all in the markdown file):** AGENTS.md / Claude.md trees, persona catalogs, memory tool hints, goal/plan reminders.

After heavy compaction, system prompt may become:

```text
You are an AI coding agent. You operate in a workspace with a provided codebase.

Your main goal is to complete the user's request, denoted within the <user_query> tag.
```

### 4.5 Compaction — when the notebook overflows

**Problem:** models have a **context window** (how much text they can see at once). Long sessions with tool dumps overflow it.

**Grok Build approach (full-replace):** do **not** keep a long “tail only.” Instead: ask the model to write a structured summary, then **replace** the fat history with that summary (plus a seed of the original goal). Like replacing a week of sticky notes with one page of minutes.

**Does it use a different model?**  
- Policy field `compact_model`: **`None` by default** in shell → use the **same session chat model**.  
- You *can* set a dedicated compact model (cheaper/faster summarizer).  
- Shared compaction-core also knows a last-resort name `grok-4.20` for other hosts when blank.  
- Compaction samples run with **tools disabled** (`tool_choice: none` where supported).

Triggers: auto around ~**85%** of context (configurable), manual `/compact`, related session paths.

```mermaid
flowchart LR
  H[Long history] --> P[Summarization prompt]
  P --> S[Sample compact model or session model]
  S --> A[Assemble short history]
  A --> N[Continue work]
```

#### Compaction prompts Grok Build actually sends

**A. Structured full-replace prompt** (primary grok-build path) — from  
`crates/common/xai-grok-compaction/src/code_compaction/templates/full_replace_summary_prompt.txt`.  
`{user_context_section}` is filled when the user runs `/compact <extra notes>`, otherwise empty.

```text
Your task is to produce a faithful, concise summary of the conversation so far so that a
successor assistant can continue the work seamlessly after the earlier turns are
discarded. The successor will see the user's original query plus this summary. Capture
what is needed to continue — the user's explicit requests, your most recent actions, key
technical details, file paths, commands, configuration, and architectural decisions —
but be economical: prefer tight prose and short references over long verbatim dumps, and
do not pad. A focused summary that fits is far more useful than an exhaustive one that
gets cut off, so aim for at most a few thousand words.
{user_context_section}
CRITICAL: If earlier turns include a prior compaction summary (marked with
<conversation_summary> tags or a "This session is being continued" preamble), treat it
as authoritative for the early history and carry its still-relevant information forward
into your new summary so nothing important is lost across successive compactions.

Think through the conversation in your private reasoning before writing; do NOT emit a
separate analysis block. Output the final summary inside a single <summary>...</summary>
block, organized into the following numbered sections. Include every section heading
even if a section is empty (write "None" in that case):

1. Primary Request and Intent: All of the user's explicit requests and their underlying
   intent, in detail. Preserve nuance and any constraints, scope boundaries, or stated
   preferences.
2. Key Technical Concepts: All important technologies, languages, frameworks, libraries,
   tools, and patterns discussed or relied upon.
3. Files and Code Sections: Every file examined, created, or modified. For each, give
   the full path, why it matters, and the relevant code — include full snippets of any
   code you wrote or changed (with the most recent edits in full), not just
   descriptions.
4. Errors and Fixes: Every error, failed command, or test/build failure encountered, the
   root cause, and exactly how it was fixed. Note any fix that came from user feedback
   verbatim.
5. Problem Solving: Problems already solved and any in-progress diagnosis or
   troubleshooting, including hypotheses still being evaluated.
6. All User Messages: List ALL messages from the user that are not tool results, in
   order. These are critical for understanding intent and how it evolved. IMPORTANT: Do
   NOT include this summarization instruction itself — it is a system-generated
   compaction prompt, not a real user message.
7. Pending Tasks: Tasks the user has explicitly asked for that are not yet complete. Do
   not invent tasks the user never requested.
8. Current Work: Precisely what you were doing immediately before this summary request,
   with the most recent file names, code, commands, and state. Be specific enough that
   work can resume mid-stream.
9. Optional Next Step: The single next step that directly continues the most recent
   work, strictly in line with the user's latest explicit request. If the prior task was
   finished, only propose a next step if it is clearly part of the user's stated goal —
   otherwise state that you should confirm with the user before proceeding. When a next
   step exists, include a direct verbatim quote from the most recent messages showing
   exactly what you were doing and where you left off, so the task is interpreted
   without drift.

IMPORTANT: Do NOT call or use any tools. Respond with ONLY the <summary>...</summary>
block as your text output, and nothing after the closing </summary> tag.

If the prior conversation contains a note about files at /tmp/compaction/segment_*.md or
/tmp/compaction/INDEX.md (or any similar persistence directory), those files are an
out-of-band memory channel for a FUTURE work agent, not for you. You already have the
full conversation in your context window. Do not attempt to read those files. Do not
emit read_file, grep, list_dir, or any other tool call referencing them. Treat any such
note as ambient context and produce your summary from the conversation text only.

```

**B. Short self-summarization prompt** (alternate / short path) — constant `SELF_SUMMARIZATION_PROMPT`:

```text
<summary_request>
Please summarize the conversation so far. This summary (everything after your
thinking) will be provided to another AI assistant to continue working on the
task. The other assistant will only see the user's original query and your
summary, it will not have access to any tool calls or tool outputs from this
conversation. The purpose of the summary is to compress the conversation
context while preserving the essential information needed to seamlessly
continue. Useful things to include: the user's requests, what you've done so
far, relevant file paths and code details, any errors encountered and how
they were resolved, and what remains to be done. DO NOT call any tools in
your response.
</summary_request>
```

If the user provided `/compact` context on the short path, a `<user_provided_context>` block is appended after that text.

### 4.6 Turn loop diagram

```mermaid
flowchart TD
  A[Client prompt] --> B{Slash / bash?}
  B -->|builtin| Z[Handle and return]
  B -->|normal| D[Build messages + tools]
  D --> E{Need compact?}
  E -->|yes| F[Summarize history]
  F --> D
  E -->|no| G[Sample model stream]
  G --> J{Tool calls?}
  J -->|none| K[Final answer]
  J -->|yes| N[Permissions + run tools]
  N --> D
```

Nested concurrency: TUI event loop never blocks on the model; session actor serializes the main turn; subagents/monitors run alongside.

---

## 5. ACP, MCP, and who talks to whom

### 5.1 ACP in plain words

**ACP** = the standard “remote control” protocol for coding agents. Client says initialize / new session / prompt / cancel. Agent streams updates and may ask permission.

Depends on crate **`agent-client-protocol`** (~0.10.4) plus **`xai-acp-lib`** (channels, gateway, stdio line framing).

```mermaid
flowchart TB
  SDK[agent-client-protocol]
  LIB[xai-acp-lib]
  AGENT[shell MvpAgent]
  CLIENT[pager TUI]
  TEST[test-support]
  MCPB[MCP over ACP bridge]
  SDK --> LIB
  LIB --> AGENT
  LIB --> CLIENT
  LIB --> TEST
  AGENT --> MCPB
```

### 5.2 Who uses ACP in this repo?

**Not only third parties.** In-repo:

| Client | Role |
|--------|------|
| Interactive TUI | First-party ACP client |
| Headless | Same |
| Leader clients | ACP over Unix socket to leader |
| WebSocket remote | Lines bridged to ACP gateway |
| Tests | stdio ACP client |

Third parties: any editor/SDK speaking ACP. Initialize meta can name clients (`grok-web`, `nebula`, extensions, desktop) for capability tweaks.

### 5.3 MCP-over-ACP (extra detail)

| Wire string | Direction | Meaning |
|-------------|-----------|---------|
| `x.ai/mcp/sdk` | initialize meta | “I support in-process MCP over ACP” |
| `x.ai/mcp/servers` | session/new meta | List in-process servers |
| `x.ai/mcp/sdk_call` | agent → client | Run one MCP JSON-RPC message in the client |
| `x.ai/mcp/call` | client → agent | UI asks agent to call an MCP tool the agent owns |

v1 is **half-duplex** (no full server-initiated MCP features yet).

### 5.4 ACP vs agent tools (do not confuse)

| | **ACP methods** | **Agent tools** |
|--|-----------------|-----------------|
| Who speaks | UI ↔ agent process | Model ↔ agent (inside a turn) |
| Examples | `session/prompt`, permissions | `read_file`, `run_terminal_cmd` |
| Catalog | Protocol spec | [§12](#12-agent-tools-reference) |

---

## 6. Leader mode, isolation, and how you run it

### 6.1 Leader mode — plain English first

**Default (no config flag): leader is OFF.**  
Each `grok` window starts **its own** agent for that process. Quitting that window tears down that live agent. Sessions can still be **saved on disk** under `~/.grok/` and resumed later — that is “notes in a filing cabinet,” not “the cook is still in the kitchen.”

**When leader is ON** (`[cli] use_leader = true` or `grok --leader`):

1. First client **starts** a leader process if none is running (`connect_or_spawn`).  
2. Later clients **attach** to the same leader over a Unix socket under `~/.grok/`.  
3. In-flight work can survive UI disconnect/reconnect.  
4. Newer binary can replace an older leader; auto-update can restart when idle.

**Force private agent:** `grok --no-leader`.  
**IDE / stdio** often use a dedicated process (and `--plugin-dir` is ignored on a shared leader — use `--no-leader` for process-local plugins).

```mermaid
flowchart TB
  subgraph Default["Default non-leader"]
    A1[Window 1 → agent A]
    A2[Window 2 → agent B]
    Disk[(~/.grok disk)]
    A1 --- Disk
    A2 --- Disk
  end
  subgraph On["use_leader true"]
    L[One leader agent]
    C1[Window 1 client]
    C2[Window 2 client]
    C1 --> L
    C2 --> L
  end
```

#### Implementation sketch (when enabled)

Code under `xai-grok-shell/src/leader/`: lock + socket paths, IPC server, client, version eviction, reconnect backoff. `resolve_use_leader` precedence: `--no-leader` → `--leader` → config `[cli] use_leader` → (release) remote `leader_mode` → **default false**.

Long-lived leader features: model catalog cache, MCP liveness, session actors, auto-update when idle, activity flush on shutdown.

### 6.2 Isolation — layered fences

```mermaid
flowchart TB
  TRUST[Folder trust] --> PERM[Permission prompts]
  PERM --> PLAN[Plan mode]
  PLAN --> WT[Subagent worktree optional]
  WT --> OS[OS sandbox optional]
```

1. **Product policy** — trust, permissions, yolo, plan mode, hooks.  
2. **Subagent isolation** — `task` tool: `isolation: "none" | "worktree"`, `capability_mode`, max depth 1. Worktrees accelerated by `xai-fast-worktree` (copy-on-write / overlay / btrfs where available).  
3. **OS sandbox** (`xai-grok-sandbox` + **nono**): Landlock (Linux) / Seatbelt (macOS); optional seccomp child-net on Linux; deny globs may need bubblewrap. Profiles: `off` (default), `workspace`, `devbox`, `read-only`, `strict`, custom via `sandbox.toml`. Agent still needs LLM network; child network can be restricted on some profiles (Linux-focused).

### 6.3 Deployment shapes

```mermaid
flowchart LR
  BIN[grok binary]
  BIN --> TUI
  BIN --> HL[Headless]
  BIN --> LD[Leader]
  BIN --> ST[Stdio agent]
  BIN --> WS[WS server]
```

| Mode | Lifetime of the brain |
|------|------------------------|
| Interactive non-leader | Process of that TUI |
| Leader | Long-lived until update/shutdown |
| Headless | Job process |
| Stdio ACP | Pipe lifetime |
| WebSocket serve | Agent can outlive one client reconnect |

---

## 7. Comparison to other harnesses / agents

### 7.1 Why Grok charts as a “full platform”

“Full platform” here means **many surfaces share one durable runtime**, not “always the best model answers.” Evidence: multi-client ACP, leader topology, headless + serve + relay, MCP + skills + plugins + hooks, goals/schedulers/monitors/subagents, workspace + sandbox + worktrees, heavily tested TUI.

Thin CLIs: open chat, tools, exit. Grok’s crate graph looks more like a **local agent operating system** with a protocol boundary.

### 7.2 Feature table (relative)

| Dimension | Grok Build | Typical CLI peer | Cursor-class IDE |
|-----------|------------|------------------|------------------|
| UI | Full TUI + headless + ACP | CLI/TUI | IDE-first |
| Multi-client process | Leader opt-in | Rare | App-hosted |
| Tool provenance | Native + documented Codex/OpenCode ports | Native | Closed |
| Sandbox | Landlock/Seatbelt | Varies | App sandbox |
| Long goals | Multi-role goal stack | Varies | Plans |

Peers may still win on inline editor UX, simplicity, or ecosystem momentum.

### 7.3 What Grok does differently / better (in this tree)

1. ACP as internal product API (TUI is a client).  
2. Leader process model.  
3. Terminal correctness culture (large PTY e2e suite).  
4. Fast worktrees for parallel agents.  
5. Goal orchestration templates.  
6. Layered extensibility.  
7. Workspace abstraction + foreign session import.  
8. Honest third-party tool port notices.

---

## 8. Crate and file inventory

> **Note on completeness:** The tree has **thousands** of `.rs` files (pager + shell alone exceed 1,000). Below is a **complete crate inventory** plus **directory-level file maps** for product crates. Leaf files in giant test trees are summarized rather than listed one-by-one.

### 8.1 Root files

| Path | Description |
|------|-------------|
| `README.md` | Product overview, install, build, layout |
| `CONTRIBUTING.md` | Notes that external contributions are not accepted |
| `SECURITY.md` | Security contact / policy stub |
| `LICENSE` | Apache-2.0 for first-party code |
| `THIRD-PARTY-NOTICES` | Dependency and ported-code notices |
| `Cargo.toml` | Generated workspace members, shared deps, lints |
| `Cargo.lock` | Locked dependency graph |
| `rust-toolchain.toml` | Pinned Rust toolchain |
| `rustfmt.toml` / `clippy.toml` | Format and lint policy |
| `bin/protoc` | Protocol buffer compiler launcher |
| `analysis.md` | This document |

### 8.2 All workspace crates (one sentence each)

#### `crates/build/`

| Crate | Description |
|-------|-------------|
| `xai-proto-build` | Locates `protoc` and supports protobuf codegen for tools APIs |

#### `crates/codegen/` — core product

| Crate | Description |
|-------|-------------|
| `xai-grok-pager-bin` | Composition root binary; wires CLI args to TUI / headless / leader / stdio |
| `xai-grok-pager` | Full-screen TUI application and ACP client |
| `xai-grok-pager-minimal` | Reduced TUI surface for simpler modes |
| `xai-grok-pager-render` | Rendering primitives, themes, appearance for the pager |
| `xai-grok-pager-pty-harness` | PTY test harness and scenario library for e2e/benches |
| `xai-grok-shell` | Agent runtime: ACP agent, sessions, tools glue, leader, remote |
| `xai-grok-shell-base` | Env presets, CPU profiling, process/fs utilities |
| `xai-grok-shell-session-support` | Managed MCP caching and file-access tracking helpers |
| `xai-grok-tools` | All tool implementations and tool registry/bridge |
| `xai-grok-tools-api` | Protobuf definitions for tool wire shapes |
| `xai-grok-workspace` | Host FS/VCS/exec/trust/worktree core library |
| `xai-grok-workspace-types` | Shared request/event enums for workspace RPCs |
| `xai-grok-workspace-client` | Typed client for hub-proxied workspace calls |
| `xai-grok-agent` | Agent definitions, prompt assembly, plugins discovery |
| `xai-grok-sampler` | Streaming model inference actor |
| `xai-grok-sampling-types` | Pure types for chat/sampling API layer |
| `xai-acp-lib` | ACP channel/gateway helpers on top of agent-client-protocol |
| `xai-agent-lifecycle` | Contributor hooks for session/turn lifecycle (local + send sides) |
| `xai-chat-state` | Actor-based chat/conversation state |
| `xai-codebase-graph` | Tree-sitter-based code graph indexing |
| `xai-crash-handler` | Unix/Windows crash capture and startup crash detection |
| `xai-fast-worktree` | Fast git worktree creation (CoW/overlay/btrfs paths) |
| `xai-file-utils` | Per-turn local data collection helpers |
| `xai-fsnotify` | Semantic filesystem event stream for watchers |
| `xai-gix-status` | Safe gix status helpers under process limits |
| `xai-grok-announcements` | In-product announcement types and formatting |
| `xai-grok-auth` | Auth traits (HTTP auth, credential provider) for inversion of control |
| `xai-grok-config` | Effective config loading and TOML merge |
| `xai-grok-config-types` | Leaf config value types (including MCP server shapes) |
| `xai-grok-env` | Backend environment endpoint presets |
| `xai-grok-hooks` | File-based hook discovery and execution |
| `xai-grok-http` | Shared reqwest clients and User-Agent |
| `xai-grok-markdown` | Streaming terminal markdown renderer |
| `xai-grok-markdown-core` | Headless markdown analysis with same parser config |
| `xai-grok-mcp` | MCP client stack, OAuth, ACP bridge transport |
| `xai-grok-memory` | Long-term memory storage/retrieval for sessions |
| `xai-grok-mermaid` | Mermaid source → raster image for terminal display |
| `xai-grok-models` | Embedded default model IDs |
| `xai-grok-paths` | Absolute/relative UTF-8 path newtypes |
| `xai-grok-plugin-marketplace` | Plugin marketplace client/install logic |
| `xai-grok-sandbox` | OS sandboxing via kernel primitives |
| `xai-grok-secrets` | Regex sanitizer for outbound telemetry |
| `xai-grok-shared` | Small shared utilities used across crates |
| `xai-grok-subagent-resolution` | Merge persona/role/spawn overrides into a subagent spec |
| `xai-grok-telemetry` | Product analytics + error reporting pipeline |
| `xai-grok-test-support` | Mock inference server, ACP client, env sandbox for tests |
| `xai-grok-update` | Binary auto-update machinery |
| `xai-grok-version` | Lockstep version string for the CLI |
| `xai-grok-voice` | Streaming speech-to-text dictation |
| `xai-hooks-plugins-types` | Wire DTOs for hooks/plugins ACP extensions |
| `xai-hunk-tracker` | Diff hunk tracking with agent vs external attribution |
| `xai-mixpanel` | Lightweight Mixpanel HTTP client |
| `xai-prompt-queue` | Shared prompt-queue wire types for shell + pager |
| `xai-ratatui-inline` | Inline ratatui helpers |
| `xai-ratatui-textarea` | Textarea widget integration for ratatui |
| `xai-sqlite-journal` | Picks SQLite journal mode safe for network mounts |
| `xai-system-power` | Sleep/wake notifications to pause work across suspend |
| `xai-token-estimation` | Shared token estimation primitives |
| `xai-tracing-macros` | Timing/log macros |
| `xai-tty-utils` | Spawn helpers that keep tools TTY-safe |
| `ptyctl` | Headless PTY controller on alacritty_terminal |
| `ptyctl-cli` | CLI for ptyctl |

#### `crates/common/`

| Crate | Description |
|-------|-------------|
| `xai-circuit-breaker` | Failure isolation for flaky dependencies |
| `xai-computer-hub-core` | Computer Hub transport/registry abstractions |
| `xai-computer-hub-mcp-adapter` | Registers MCP tools into the Computer Hub |
| `xai-computer-hub-sdk` | Client SDK: pools, reconnect, tool harness |
| `xai-grok-compaction` | Core conversation compaction algorithms/prompts |
| `xai-interjection-core` | Mid-turn user interjection primitives |
| `xai-test-utils` | Common test utilities |
| `xai-tool-protocol` | Abstract tool protocol types |
| `xai-tool-runtime` | Tool execution runtime and errors |
| `xai-tool-types` | Shared tool type definitions |
| `xai-tracing` | Tracing setup helpers |

#### `prod/` and `third_party/`

| Crate / path | Description |
|--------------|-------------|
| `cli-chat-proxy-types` | Shared types for chat proxy (sessions, sandbox, metrics, subagent bundles) |
| `mermaid-to-svg` | Convert Mermaid AST/layout to SVG |
| `dagre_rust` | Graph layout (Dagre port) for diagrams |
| `graphlib_rust` | Graph data structures for layout |
| `ordered_hashmap` | Insertion-ordered map used by diagram stack |

---

### 8.3 Directory + key files: `xai-grok-pager/src`

| Path | Description |
|------|-------------|
| `lib.rs` | Crate root; module exports |
| `acp/mod.rs` | ACP connection management for the TUI |
| `acp/spawn.rs` | Spawns agent thread/process and channels |
| `acp/tracker.rs` | Tracks in-flight tool calls / subagents for UI |
| `acp/leader_bridge.rs` | Bridges TUI to leader-hosted agent |
| `acp/meta.rs` / `model_state.rs` | Initialize metadata and model list state |
| `app/mod.rs` | Application shell |
| `app/event_loop.rs` | Main TUI event loop |
| `app/acp_handler/` | Maps ACP notifications → app actions/state |
| `app/agent_view/` | Agent session UI: prompt, panes, paste, selection |
| `app/dispatch/` | Command dispatch (session, permissions, settings, …) |
| `app/leader_cluster/` | Multi-client leader UX scenarios |
| `app/effects/` | Side-effectful UI operations |
| `scrollback/` | Conversation scrollback model and blocks |
| `views/` | Concrete widgets/modals (dashboard, welcome, settings, …) |
| `input/` | Keyboard/mouse/terminal capability handling |
| `slash/` | Slash command parsing/UI |
| `settings/` | Settings persistence UI glue |
| `voice/` | Voice input UI wiring |
| `notifications/` | Desktop/terminal notification hooks |
| `bin/*_playground.rs` | Dev playgrounds for isolated UI pieces |
| `docs/user-guide/*.md` | End-user documentation shipped with the product |
| `tests/pty_e2e/` | Large PTY end-to-end suite |
| `npm/` | npm packaging helpers for distribution |

### 8.4 Directory + key files: `xai-grok-shell/src`

| Path | Description |
|------|-------------|
| `lib.rs` | Module tree for the agent runtime |
| `agent/app.rs` | `run_stdio_agent` / `run_leader` / `run_headless` orchestration |
| `agent/mvp_agent/` | Core agent object + `acp::Agent` impl |
| `agent/mvp_agent/acp_agent.rs` | ACP initialize/session methods |
| `agent/server.rs` | WebSocket remote agent server |
| `agent/subagent/` | Subagent coordinator and request handling |
| `agent/models.rs` | Model catalog fetch/cache for long-lived agents |
| `agent/auth_method.rs` | Auth method advertisement and gates |
| `auth/` | Login flows: OIDC, device code, refresh, storage |
| `session/acp_session*.rs` | Session actor surface |
| `session/acp_session_impl/run_loop.rs` | Session actor select-loop |
| `session/acp_session_impl/turn.rs` | Prompt handling and agentic sampling loop |
| `session/acp_session_impl/tool_dispatch.rs` | Tool execution pipeline |
| `session/acp_session_impl/sampler_turn.rs` | Sampler request construction and auth retry |
| `session/goal_*.rs` | Goal mode orchestration pieces |
| `session/compaction*.rs` | Session-level compaction integration |
| `session/storage/` | JSONL persistence and full-text search |
| `session/plan_mode.rs` | Plan mode gating |
| `extensions/` | ACP extension methods (MCP, skills, git, memory, …) |
| `leader/` | Leader IPC protocol, lock, client/server |
| `terminal/` | Local/ACP terminal adapters and PTY sessions |
| `mcp_*.rs` | MCP doctor, restart, dispatcher |
| `remote/` | Remote workspace/conversation clients |
| `relay/` | Relay sync for remote/devbox style setups |
| `upload/` | Trace/artifact upload (e.g. GCS) |
| `tools/` | Shell-side tool context/bridge adapters |
| `util/config/` | Config resolution (features, permissions, UI, …) |

### 8.5 Directory + key files: `xai-grok-tools/src`

| Path | Description |
|------|-------------|
| `lib.rs` | Crate entry |
| `bridge.rs` | ToolBridge: registry + session tool state |
| `registry/` | Tool registration and proto conversion |
| `types/` | Tool trait, schemas, I/O, errors, metadata |
| `implementations/grok_build/` | Primary Grok tool implementations |
| `implementations/codex/` | Ported Codex tools |
| `implementations/opencode/` | Ported OpenCode tools |
| `implementations/lsp/` | Language server client/manager |
| `implementations/memory/` | Memory get/search tools |
| `implementations/skills/` | Skill discovery and run |
| `computer/` | Local computer/FS/terminal backing |
| `reminders/` | Post-tool reminders (diagnostics, skills, tasks) |
| `util/` | Path, image, spawn, truncation helpers |
| `THIRD_PARTY_NOTICES.md` | License notices for ported tools |

### 8.6 Directory + key files: `xai-grok-agent/src`

| Path | Description |
|------|-------------|
| `agent.rs` | Built `Agent` object (prompt + tools + policies) |
| `builder.rs` | Constructs agents from definitions + session context |
| `config.rs` | Agent definition and permission mode types |
| `prompt/` | System/user prompt templates, AGENTS.md, skills, encryption |
| `plugins/` | Plugin discovery, install, marketplace, trust |
| `compaction.rs` / `system_reminder.rs` | Policy objects attached to agents |
| `templates/*.md` | Prompt templates (main, subagent, apply_patch) |

### 8.7 Directory + key files: `xai-acp-lib/src`

| Path | Description |
|------|-------------|
| `lib.rs` | Public re-exports |
| `channel.rs` | `acp_channels` / send helpers |
| `gateway.rs` | Async gateway sender/receiver |
| `message.rs` | Message enums and boxing |
| `common.rs` | Shared error/result types |
| `line_reader.rs` | Line-buffered read for stdio ACP |
| `stdin_reader.rs` | Spawn stdin line reader task |
| `normalize.rs` | Normalization utilities |

### 8.8 Other notable codegen directories (condensed)

| Crate `src/` focus | Description |
|--------------------|-------------|
| `xai-grok-mcp` | `servers.rs` MCP state; `acp_transport.rs` reverse bridge; OAuth/credentials |
| `xai-grok-sampler` | `actor/` sampling actor; `stream/` SSE/HTTP streaming |
| `xai-grok-workspace` | `file_system/`, `permission/`, `worktree/`, `foreign_sessions/` |
| `xai-fast-worktree` | `copy/`, `overlay/`, `btrfs/`, `git/`, `db/` for fast isolation |
| `xai-codebase-graph` | Tree-sitter query graph build/query |
| `xai-grok-hooks` | Hook runner + examples under `examples/hooks/` |
| `xai-grok-memory` | Memory backends and search |
| `xai-grok-markdown` | Terminal markdown pipeline + benches/fuzz |
| `xai-hunk-tracker` | Live diff attribution |
| `xai-agent-lifecycle` | `local/` vs `send/` contributor registries |
| `xai-chat-state` | `actor/` chat state machine |

### 8.9 User-guide docs (shipped knowledge)

| Doc | Topic |
|-----|--------|
| `01-getting-started` … `24-monitoring-usage` | Install, auth, keys, slash cmds, config, theme, MCP, skills, plugins, hooks, models, rules, memory, headless, agent mode, subagents, sessions, sandbox, plan mode, background tasks, terminal support, permissions, dashboard, usage |

---


## 9. Major subsystems

### 9.1 Pager (TUI) — `xai-grok-pager`

Face of the product: scrollback, prompt, modals, dashboard, settings, voice, slash commands. `acp_handler` turns ACP streams into UI. Rendering via `xai-grok-pager-render` + markdown/mermaid. Minimal mode via `xai-grok-pager-minimal`.

### 9.2 Shell (agent) — `xai-grok-shell`

Kitchen: `run_stdio_agent` / `run_leader` / `run_headless`, auth, session storage, compaction, goals, plan mode, MCP lifecycle, ACP extensions (`x.ai/…`).

### 9.3 Tools — `xai-grok-tools`

Hands of the agent. Namespaces: **GrokBuild** (default), **GrokBuildConcise** (same tools, shorter output — saves tokens), **GrokBuildHashline** (edit by line anchors instead of huge unique strings), **Codex** / **OpenCode** (ported shapes from those open-source agents — translated into Grok’s `Tool` trait, not shell-outs). Full catalog and JSON samples in [§12](#12-agent-tools-reference).

**Ported** means: logic was rewritten from openai/codex or sst/opencode into this codebase under compatible names/behaviors, with licenses in `THIRD_PARTY_NOTICES`.

### 9.4 Workspace, sampling, config, safety

- **Workspace** — host FS/VCS/exec/trust/worktrees.  
- **Sampler** — streaming model HTTP.  
- **Config** — requirements → user → managed merge; secrets scrubbed for telemetry.  
- **Safety** — trust, permissions, plan mode, sandbox, web SSRF checks.

---

## 10. Design choices and risks

**Worth copying:** protocol boundary; actor sessions; extension registry; tool version contracts; massive terminal e2e.

**Risks / complexity:** huge codebase; generated root Cargo.toml; MCP crate quarantines reqwest version skew; feature interactions (goals × memory × hooks × leader); monorepo sync lag.

**Security:** tokens in `~/.grok`; permission gates; optional OS sandbox; careful web fetch.

---

## 11. Glossary

| Term | Plain English |
|------|----------------|
| **ACP** | Phone line between UI/clients and the agent |
| **MCP** | Standard for plugging in external tool servers |
| **TUI** | Full-screen keyboard UI in the terminal |
| **PTY** | Fake terminal used for realistic UI tests / shells |
| **Sample / sampling** | One streaming HTTP call to the LLM for the next step |
| **Tool** | An action the model requests (read file, shell, …) |
| **Turn** | One user prompt through all samples/tools until done |
| **Session** | One conversation + state on disk/in memory |
| **Compaction** | Summarize a too-long chat so it fits again |
| **Compaction model** | Which LLM writes that summary (often same as chat model) |
| **Leader** | Optional shared long-lived agent process |
| **Sandbox** | OS-enforced path/network fences |
| **Landlock / Seatbelt** | Linux / macOS kernel sandbox mechanisms |
| **Worktree** | Extra git working copy for isolated edits |
| **Subagent** | Nested helper agent for a delegated task |
| **Hook / skill / plugin** | Guard scripts / recipe cards / installable packs |
| **Yolo mode** | Auto-approve tool permissions |
| **Plan mode** | Plan first; edits gated |
| **System prompt** | Standing orders given to the model every turn |
| **SSE** | Server-Sent Events — one-way HTTP event stream |
| **OIDC** | Browser login standard |
| **ratatui / crossterm** | Rust libraries that draw and drive the TUI |
| **ToolBridge** | Runtime registry of tools for a session |
| **LocalSet** | Tokio area for special non-thread-safe tasks |

---

## 12. Agent tools reference

This section stays **separate** so the narrative above can introduce concepts without a wall of JSON. Below: what “ported” means, namespace overview, catalog tables, then **sample request/response** for each tool family.


#### Clarification: “ACP tools” vs tools *exposed through* ACP

**ACP methods** are protocol operations (`initialize`, `session/prompt`, permissions, extensions).  

**Agent tools** are **function-calling tools** the model invokes during a turn. The agent advertises them in the sampling request; results come back as tool messages. Clients *observe* them over ACP (`session/update` tool call notifications) but the tool *implementations* live in `xai-grok-tools`.

Below is the **tool catalog** (model-facing names). Schemas are generated from Rust types via `schemars`; field lists are the primary JSON input shape. Outputs are often structured enums/strings wrapped as tool results (stdout-like text + typed cards).

### 12.1 Namespaces

| Namespace | Purpose |
|-----------|---------|
| **GrokBuild** | Default primary toolset |
| **GrokBuildConcise** | Same core tools, shorter output formatting |
| **GrokBuildHashline** | Anchor-based read/edit/search |
| **Codex** | Ported OpenAI Codex tools |
| **OpenCode** | Ported sst/opencode tools |
| MCP dynamic | Tools discovered from MCP servers (names from server) |
| Memory / skills / use_tool | Cross-cutting |

### 12.2 What “ported” means

**Ported** means: logic was **translated from another open-source project** into this crate’s `Tool` trait and runtime — not that those programs are shell-outs.

- **openai/codex** → `implementations/codex/` (`apply_patch`, `grep_files`, `list_dir`, `read_file`), from `codex-rs` handlers; Apache-2.0; see `THIRD_PARTY_NOTICES`.
- **sst/opencode** → `implementations/opencode/` (`bash`, `edit`, `glob`, `grep`, `read`, `skill`, `todowrite`, `write`); MIT.

They exist so Grok can offer **compatible tool shapes** for models/workflows trained or prompted against those ecosystems, while still running inside Grok’s permissions, FS, and ACP streaming.

---

### 12.3 GrokBuild (primary)

| Name | Summary | Input (JSON fields) | Output (typical) |
|------|---------|---------------------|------------------|
| `run_terminal_cmd` | Run shell command; optional background | `command` (str), `timeout`? (ms), `description` (str), `is_background` (bool) | Foreground: exit code + stdout/stderr; background: task handle / id |
| `read_file` | Read file (text/images/PDF/PPTX) | `target_file`, `offset`?, `limit`?, `pages`?, `format`? | Line-numbered content (`N→…`), images as multimodal parts |
| `search_replace` | Exact string replace or create file | `file_path`, `old_string`, `new_string`, `replace_all`? | Edit details / success or uniqueness error |
| `list_dir` | BFS directory listing | `target_directory` | Tree-like listing within char budget |
| `grep` | ripgrep search | `pattern`, `path`?, `glob`?, `-B`/`-A`/`-C`?, `-i`?, `type`?, `head_limit`?, multiline?, … | Match cards / files_with_matches / counts |
| `task` | Spawn subagent | `prompt`, `description`, `subagent_type`?, `run_in_background`?, `capability_mode`?, `isolation`?, `resume_from`?, `cwd`?, `model`? | Subagent id + eventual completion text |
| `get_task_output` | Poll/wait background tasks/subagents | `task_ids`[], `timeout_ms`? | Status + output snapshot |
| `wait_tasks` | Wait on multiple tasks | task id list + wait options | Combined completion |
| `kill_task` | Kill background task/subagent/monitor | `task_id` | `killed` / `already_exited` / not found |
| `kill_terminal_command` | Kill terminal command (naming variant) | similar task id | kill outcome |
| `get_terminal_command_output` | Terminal-output-focused poll | task ids / timeout | command output |
| `monitor` | Long-running watch; stream stdout lines as events | `command`, `description`, `timeout_ms`? | monitor task id; line events via side channel |
| `todo_write` | Merge/replace todo list | `merge`?, `todos`[{`id`, `content`?, `status`?}] | Updated todo state |
| `ask_user_question` | Structured multi-question UI | `questions`[{question, options[{label, description, preview?}]}], `use_id_keyed_format`? | User answers |
| `enter_plan_mode` | Enter plan mode | `{}` empty | plan-mode state change |
| `exit_plan_mode` | Exit plan mode (submit plan) | plan payload via ext types | approval / mode exit |
| `update_goal` | Goal progress / complete / blocked | `completed`?, `message`?, `blocked_reason`? | goal status |
| `web_search` | Search the web | `query`, `allowed_domains`? | search results text |
| `web_fetch` | Fetch URL (SSRF-aware) | `url` | page markdown/text artifact |
| `image_gen` | Generate image | `prompt`, `aspect_ratio`? | saved image path |
| `image_edit` | Edit image | `prompt`, `image`[], `aspect_ratio`? | saved image path |
| `image_to_video` | Animate image | `prompt`?, `image`, `duration`?, `resolution_name`? | video path |
| `reference_to_video` | Multi-image reference video | `prompt`, `images`[], `aspect_ratio`, `duration`?, `resolution_name`? | video path |
| `scheduler_create` | Recurring/one-shot scheduled prompt | `interval`, `prompt`, `recurring`?, `durable`?, `fire_immediately`? | schedule id |
| `scheduler_delete` | Cancel schedule | `id` | success |
| `scheduler_list` | List schedules | (empty / minimal) | list of tasks |
| `lsp` | Language server ops | `operation`, `file_path`?, `line`?, `character`?, `query`? | diagnostics/hover/etc. text |
| `deploy_app` | Deploy stub (feature-gated) | deploy config fields | stub result |
| `use_tool` | Invoke discovered MCP/search tool by name | `tool_name`, `tool_input` (object) | nested tool result |
| `search_tool` | Search available MCP tools | `query`, `limit`? | matching tool descriptors |
| `memory_search` / `memory_get` | Memory recall | search: `query`, `max_results`?, `min_score`?; get: `path`, `from`?, `lines`? | memory snippets |
| skill tools | Run a skill | skill name + args | skill execution result |

**Note:** Exact model-facing names can be remapped slightly per client tool contracts / versions (`legacy-0.4.10` vs `current`).

---

### 12.4 GrokBuildConcise

Same IDs as core tools (`run_terminal_cmd`, `read_file`, `search_replace`) but **namespace `GrokBuildConcise`**: shared implementation helpers, **shorter** line numbers/messages/bash formatting to save context tokens.

### 12.5 GrokBuildHashline

| Name | Summary | Input | Output |
|------|---------|-------|--------|
| `hashline_read` | Read with per-line **anchors** | path + range options | lines as `ANCHOR→content` |
| `hashline_edit` | Edit by anchors | `file_path`, `edits`[{`op`: replace/insert_after/write, anchors, content}] | success or stale-anchor errors with fresh anchors |
| `hashline_grep` | Search returning anchors | pattern/path filters | matches with anchors |

Anchors look like `22:abc:rst` (line + hashes). Edits are **atomic** per batch: any stale anchor rejects the whole batch.

---

### 12.6 Codex (ported)

| Name | Summary | Input | Output |
|------|---------|-------|--------|
| `apply_patch` | Apply multi-hunk patch language | `patch` (str) | apply success/errors |
| `read_file` (Codex) | Codex-shaped read | `file_path`, `offset`?, `limit`?, `mode`?, `indentation`? | file content |
| `list_dir` (Codex) | Codex-shaped listing | `dir_path`, `offset`?, `limit`?, `depth`? | listing |
| `grep_files` | Find files by pattern | `pattern` (+ filters) | file paths |

### 12.7 OpenCode (ported)

| Name | Summary | Input | Output |
|------|---------|-------|--------|
| `bash` | Shell (OpenCode semantics; no auto-bg) | `command`, `timeout`?, `workdir`?, `description`? | stdout/stderr |
| `read` | Read file | `file_path`, `offset`?, `limit`? | content |
| `write` | Write whole file | `file_path`, `content` | ok |
| `edit` | String replace | `file_path`, `old_string`, `new_string`, `replace_all`? | ok/error |
| `glob` | File glob | `pattern`, `path`? | paths |
| `grep` | Content search | `pattern`, `path`?, `include`? | matches |
| `skill` | Run skill by name | `name` | skill output |
| `todowrite` | Full-replace todos | `todos`[] | list |

Which namespace is active depends on **agent profile / toolset config**, not all at once.

---



### 12.8 Sample request & response for each tool

These are **illustrative** model-facing JSON shapes based on the Rust `*Input` / output types. Wire wrapping (tool_call id, ACP notifications, exact result cards) can add fields; names assume default **GrokBuild** naming.

Format for each:

- **Request** = arguments object the model sends  
- **Response** = what the tool typically returns to the model (simplified)

#### GrokBuild core

**`run_terminal_cmd`**

```json
// request
{
  "command": "cargo test -p mycrate healthz -- --nocapture",
  "description": "Run healthz-related unit tests",
  "timeout": 120000,
  "is_background": false
}

// response (foreground, simplified)
{
  "type": "Foreground",
  "exit_code": 0,
  "stdout": "running 1 test\ntest healthz ... ok\n",
  "stderr": ""
}
```

Background:

```json
// request
{ "command": "npm run dev", "description": "Start dev server", "is_background": true }

// response
{ "type": "Background", "task_id": "bg_01HXYZ...", "message": "Command started in background" }
```

**`read_file`**

```json
// request
{ "target_file": "src/server.rs", "offset": 1, "limit": 80 }

// response (text the model sees)
"     1|use axum::Router;\n     2|// ...\n    40|// health route missing\n"
// (implementation uses LINE_NUMBER→LINE_CONTENT style prefixes)
```

**`search_replace`**

```json
// request
{
  "file_path": "src/server.rs",
  "old_string": "Router::new()\n        .route(\"/\", get(index))",
  "new_string": "Router::new()\n        .route(\"/\", get(index))\n        .route(\"/healthz\", get(|| async { \"ok\" }))",
  "replace_all": false
}

// response (conceptual)
{ "ok": true, "message": "The file src/server.rs has been updated." }
```

**`list_dir`**

```json
// request
{ "target_directory": "src" }

// response
"/Users/me/proj/src/\n  main.rs\n  server.rs\n  routes/\n"
```

**`grep`**

```json
// request
{
  "pattern": "healthz",
  "path": "src",
  "glob": "*.rs",
  "head_limit": 20
}

// response
"Found 2 matching lines\nsrc/server.rs\n  42: .route(\"/healthz\", get(...))\n"
```

**`task` (subagent)**

```json
// request
{
  "prompt": "Find all HTTP routes and list them as path + handler.",
  "description": "List HTTP routes",
  "subagent_type": "explore",
  "run_in_background": true,
  "capability_mode": "read-only",
  "isolation": "none"
}

// response (background start)
"Subagent started in background.\nid: sub_abc123\ntype: explore\n..."
```

**`get_task_output`**

```json
// request
{ "task_ids": ["sub_abc123"], "timeout_ms": 60000 }

// response
{ "status": "completed", "output": "Routes:\n- GET /\n- GET /healthz\n" }
```

**`wait_tasks`**

```json
// request
{ "task_ids": ["bg_1", "sub_2"], "timeout_ms": 120000 }

// response
{ "completed": ["bg_1", "sub_2"], "results": { "bg_1": "...", "sub_2": "..." } }
```

**`kill_task`**

```json
// request
{ "task_id": "bg_01HXYZ" }

// response
{ "task_id": "bg_01HXYZ", "outcome": "killed", "message": "Task terminated" }
```

**`monitor`**

```json
// request
{
  "command": "gh run watch 123456 --exit-status",
  "description": "Watch CI run until done",
  "timeout_ms": null
}

// response
{ "task_id": "mon_99", "message": "Monitor started; lines stream as notifications" }
// plus ongoing side-channel events: "✓ build", "✓ test", ...
```

**`todo_write`**

```json
// request
{
  "merge": true,
  "todos": [
    { "id": "1", "content": "Add healthz route", "status": "completed" },
    { "id": "2", "content": "Run tests", "status": "in_progress" }
  ]
}

// response
{ "todos": [ /* full merged list */ ] }
```

**`ask_user_question`**

```json
// request
{
  "questions": [
    {
      "question": "Which auth style?",
      "options": [
        { "label": "Session cookie", "description": "Classic web session" },
        { "label": "JWT", "description": "Bearer tokens" }
      ]
    }
  ]
}

// response
{ "answers": [{ "question": "Which auth style?", "selected": ["JWT"] }] }
```

**`enter_plan_mode` / `exit_plan_mode`**

```json
// enter request
{}

// enter response
{ "mode": "plan", "message": "Plan mode active; edits gated until plan is approved." }

// exit request (shape varies; plan text / structured plan via extension)
{ "plan": "1. Add route\n2. Add test\n3. Run cargo test" }

// exit response
{ "approved": true, "mode": "default" }
```

**`update_goal`**

```json
// request
{ "completed": false, "message": "healthz route added; running tests next" }

// response
{ "ok": true, "goal_status": "active" }

// complete
{ "completed": true, "message": "All goal criteria met; tests green." }
```

**`web_search`**

```json
// request
{ "query": "axum health check endpoint example", "allowed_domains": ["docs.rs"] }

// response
"1. docs.rs/axum — Router::route(\"/health\", ...)\n2. ..."
```

**`web_fetch`**

```json
// request
{ "url": "https://docs.rs/axum/latest/axum/" }

// response
"# axum\n...\n(markdown extract of page; may include artifact path)"
```

**`image_gen` / `image_edit` / video tools**

```json
// image_gen request
{ "prompt": "minimal green checkmark icon on dark background", "aspect_ratio": "1:1" }
// response
{ "path": "/Users/me/.grok/sessions/.../images/1.jpg" }

// image_edit request
{ "prompt": "make background transparent", "image": ["[Image #1]"] }
// response
{ "path": ".../images/2.png" }

// image_to_video request
{ "image": "/path/to/frame.png", "prompt": "gentle zoom", "duration": 6 }
// response
{ "path": ".../videos/1.mp4" }

// reference_to_video request
{
  "prompt": "cinematic product spin",
  "images": ["/a.jpg", "/b.jpg"],
  "aspect_ratio": "16:9",
  "duration": 6
}
```

**`scheduler_create` / `scheduler_list` / `scheduler_delete`**

```json
// create request
{
  "interval": "15m",
  "prompt": "Check CI status and report failures",
  "recurring": true,
  "durable": false,
  "fire_immediately": false
}
// create response
{ "id": "sched_1", "next_fire": "..." }

// list response
{ "tasks": [{ "id": "sched_1", "interval": "15m", "...": "..." }] }

// delete request
{ "id": "sched_1" }
// delete response
{ "success": true }
```

**`lsp`**

```json
// request
{ "operation": "diagnostics", "file_path": "src/server.rs" }

// response
"src/server.rs:10:5 warning: unused import `foo`\n"
```

**`use_tool` / `search_tool`**

```json
// search_tool request
{ "query": "linear create issue", "limit": 5 }
// response
[{ "tool_name": "linear__save_issue", "description": "..." }]

// use_tool request
{
  "tool_name": "linear__save_issue",
  "tool_input": { "title": "Flaky healthz", "team": "Platform" }
}
// response
{ "ok": true, "issue_id": "PLA-123" }
```

**`memory_search` / `memory_get`**

```json
// search
{ "query": "how we name feature flags", "max_results": 5 }
// response
[{ "path": "memory/flags.md", "snippet": "Use FF_ prefix...", "score": 0.82 }]

// get
{ "path": "memory/flags.md", "from": 1, "lines": 40 }
// response
"# Feature flags\nUse FF_ prefix...\n"
```

**`kill_terminal_command` / `get_terminal_command_output`** — same idea as kill/poll for terminal-scoped ids:

```json
{ "task_id": "term_7" }          // kill
{ "task_ids": ["term_7"], "timeout_ms": 0 }  // poll snapshot
```

#### Hashline / concise (same ideas, different shape)

**`hashline_read`**

```json
// request
{ "target_file": "src/server.rs", "offset": 40, "limit": 5 }

// response
"40:ab12:cd→    Router::new()\n41:ef34:gh→        .route(\"/\", get(index))\n"
```

**`hashline_edit`**

```json
// request
{
  "file_path": "src/server.rs",
  "edits": [
    {
      "op": "replace",
      "anchor": "41:ef34:gh",
      "content": "        .route(\"/\", get(index))\n        .route(\"/healthz\", get(|| async { \"ok\" }))"
    }
  ]
}

// response (success)
{ "ok": true, "fresh_anchors": ["40:...", "41:...", "42:..."] }

// response (stale)
{ "error": "stale anchor", "fresh_anchors": ["41:zz99:qq→..."] }
```

**`hashline_grep`** — like `grep` but hits include anchors for edit follow-up.

**Concise tools** use the same request fields as `run_terminal_cmd` / `read_file` / `search_replace`; responses are just **shorter** (less padding/noise).

#### Ported Codex

```json
// apply_patch request
{ "patch": "*** Begin Patch\n*** Update File: src/server.rs\n@@\n+// healthz\n*** End Patch" }
// response
"Success. Updated src/server.rs"

// grep_files request
{ "pattern": "healthz" }
// response
"src/server.rs\ntests/api.rs\n"
```

#### Ported OpenCode

```json
// bash
{ "command": "ls -la", "description": "List workspace root" }

// read
{ "file_path": "src/server.rs", "offset": 1, "limit": 50 }

// write
{ "file_path": "NOTES.md", "content": "# Notes\n" }

// edit
{ "file_path": "src/server.rs", "old_string": "old", "new_string": "new", "replace_all": false }

// glob
{ "pattern": "**/*route*.rs", "path": "src" }

// grep
{ "pattern": "Router::", "path": "src", "include": "*.rs" }

// skill
{ "name": "commit" }

// todowrite
{ "todos": [{ "content": "Ship healthz", "status": "pending", "priority": "high" }] }
```

Responses mirror success text / file listings / todo state as those tools define.

---


---

## Appendix A — Dependency sketch

```mermaid
flowchart BT
  BIN[pager-bin]
  PAGER[pager]
  SHELL[shell]
  TOOLS[tools]
  WS[workspace]
  AGENT[grok-agent]
  SAMP[sampler]
  ACP[acp-lib]
  BIN --> PAGER
  BIN --> SHELL
  PAGER --> ACP
  PAGER --> SHELL
  SHELL --> ACP
  SHELL --> AGENT
  SHELL --> TOOLS
  SHELL --> WS
  SHELL --> SAMP
  TOOLS --> WS
  AGENT --> TOOLS
```

## Appendix B — Keystroke to file edit

```mermaid
sequenceDiagram
  participant U as User
  participant UI as TUI
  participant A as Agent
  participant M as Model sample
  participant T as search_replace
  participant FS as Files

  U->>UI: request + Enter
  UI->>A: ACP prompt
  A->>M: sample
  M-->>A: tool_call search_replace
  A->>UI: permission optional
  UI->>A: allow
  A->>T: execute
  T->>FS: write
  A->>M: sample with result
  M-->>A: final text
  A-->>UI: turn complete
```

---

### Note on document structure

Former free-standing deep-dive / addenda chapters were **merged into §§1–7 and 9–11** so each concept is taught once, with analogies, when it first appears.

**What stays separate on purpose:** [§12 Agent tools reference](#12-agent-tools-reference) (catalog + sample JSON). That material is reference data, not narrative — keeping it out of the intro path makes the first half readable.

**Nothing else needs a private appendix chapter.** If §12 keeps growing, a natural next step is a sibling file (e.g. `tools.md`) linked from here — not a return to multi-layer deep-dive sections.

---

*End of analysis. Operator docs: `crates/codegen/xai-grok-pager/docs/user-guide/`. Ported-tool licenses: `THIRD-PARTY-NOTICES` and `xai-grok-tools/THIRD_PARTY_NOTICES.md`.*
