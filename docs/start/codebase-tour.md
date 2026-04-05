---
summary: "New contributor walkthrough: repo map, request lifecycle, and cloud model execution"
read_when:
  - You just forked OpenClaw and want to understand the codebase quickly
  - You want to trace how a user message becomes a model reply
  - You want to understand what “cloud code” means in OpenClaw
title: "Codebase Tour and Cloud Code Flow"
---

# Codebase tour and cloud code flow

This page is a practical, newcomer-first walkthrough of OpenClaw internals.

If you just forked the repo, read this in order:

1. Big picture architecture
2. Key directories and why they exist
3. End to end request lifecycle
4. What “cloud code” means here
5. How to debug the path yourself

## Big picture architecture

```mermaid
flowchart LR
  U[User on channel app\nWhatsApp Telegram Discord iMessage Slack] --> C[Channel adapters\nsrc/telegram src/discord src/slack src/imessage src/web]
  C --> G[Gateway runtime\nsrc/gateway/server.impl.ts]
  G --> R[Routing and session resolution\nsrc/routing src/config/sessions]
  R --> A[Agent command path\nsrc/commands/agent.ts]
  A --> P[Embedded Pi runtime\nsrc/agents/pi-embedded.ts]
  P --> M[Model provider transport\nopenai anthropic ollama etc]
  M --> P
  P --> A
  A --> G
  G --> C
  C --> U

  G --> H[HTTP APIs\nsrc/gateway/server-http.ts\nOpenAI Responses Chat Completions hooks tools]
  G --> UI[Control UI and dashboard\nserved by gateway]
```

### Core idea

OpenClaw keeps one always on local control plane (Gateway). Channels, CLI, web UI, and node clients all talk to that same Gateway process, and agent runs are executed through a shared session and queue model.

## Repository map by responsibility

### Runtime entry and command layer

- `src/commands/`: user-facing command handlers (`agent`, `gateway`, `status`, onboarding).
- `src/cli/`: CLI argument wiring, shared deps, progress rendering, terminal output helpers.
- `src/runtime.ts`: runtime abstraction for logs, stdout, stderr, and execution environment.

### Agent runtime and memory layer

- `src/agents/`: model selection, workspace resolution, auth profile behavior, fallback logic, embedded runner integration.
- `src/sessions/` + `src/config/sessions*`: session metadata, transcript updates, reset policies, overrides.
- `src/infra/`: cross-cutting runtime events, heartbeat system, outbound context, remote skill cache, update checks.

### Gateway layer (network and control plane)

- `src/gateway/`: WebSocket protocol handlers, HTTP endpoints, auth, health/readiness, config reload, plugin route enforcement.
- `src/gateway/server.impl.ts`: top-level gateway bootstrap that wires channels, HTTP, WS, plugins, discovery, health, cron, and lifecycle services.

### Channels and routing

- Core channels: `src/telegram`, `src/discord`, `src/slack`, `src/signal`, `src/imessage`, `src/web`.
- Shared routing policies: `src/routing`.
- Plugin-based channels/extensions: `extensions/*`.

### Docs and specs

- `docs/`: product docs, provider guides, gateway runbooks, architecture notes.
- `docs/reference/`: lower-level technical contracts and reference pages.

## Request lifecycle from message to answer

Use this as your mental model for almost every feature.

```mermaid
sequenceDiagram
  autonumber
  participant User as User
  participant Channel as Channel Adapter
  participant Gateway as Gateway Server
  participant AgentCmd as agent command path
  participant Pi as Embedded Pi Runtime
  participant Model as Cloud Model Provider

  User->>Channel: Send message
  Channel->>Gateway: Normalized inbound event
  Gateway->>AgentCmd: Resolve session and dispatch run
  AgentCmd->>Pi: Prepare workspace prompt model auth
  Pi->>Model: Stream inference request
  Model-->>Pi: Delta/tool/lifecycle stream
  Pi-->>AgentCmd: Final payload usage metadata
  AgentCmd-->>Gateway: Result summary and stream events
  Gateway-->>Channel: Outbound reply payload
  Channel-->>User: Delivered answer
```

### Where this is implemented

- Gateway startup and subsystem wiring: `src/gateway/server.impl.ts`
- HTTP surfaces and auth gates: `src/gateway/server-http.ts`
- Gateway-side agent dispatch fallback path (CLI): `src/commands/agent-via-gateway.ts`
- Local embedded agent flow: `src/commands/agent.ts`
- Embedded runner exports and queue entrypoints: `src/agents/pi-embedded.ts`

## What “cloud code” means in OpenClaw

In this repo, “cloud code” is best understood as **cloud model execution under local orchestration**:

- The Gateway and orchestration logic run on your machine (or your server).
- The model inference may run in a cloud provider (OpenAI, Anthropic, etc.).
- Tools, routing, sessions, delivery, and policy checks are orchestrated locally by OpenClaw.

So the system is hybrid:

- **Local control plane:** trust boundary, session storage, channel integration, hooks/plugins, policy.
- **Cloud inference plane:** model forward pass and token generation.

### Cloud flow variants

```mermaid
flowchart TD
  I[Inbound message] --> G[Gateway]
  G --> D{Dispatch mode}
  D -->|Default| WG[Call gateway method agent]
  D -->|local flag or gateway unavailable| LE[Run local embedded agent command]

  WG --> ER[Embedded Pi runner]
  LE --> ER
  ER --> MP[Model provider transport]
  MP -->|OpenAI API key path| OA[openai/*]
  MP -->|Codex OAuth path| OC[openai-codex/*]
  MP -->|Other providers| OP[anthropic ollama bedrock etc]
```

Practical implication: even when you use a cloud model, most product behavior changes happen in local OpenClaw layers (gateway methods, session state, routing, hooks, delivery formatting), not in provider files.

## Quick orientation checklist for new contributors

When debugging “reply looks wrong” or “agent did not answer”, inspect in this order:

1. **Ingress and routing**
   - Was the message accepted by the right channel and allowlist policy
   - Was the expected session key selected
2. **Gateway dispatch**
   - Did the request reach `agent` dispatch and get a `runId`
3. **Agent execution**
   - Did embedded runner emit lifecycle start and end
   - Was there a timeout/fallback/compaction retry
4. **Provider call**
   - Did auth profile resolve correctly
   - Did model transport fail or stream successfully
5. **Delivery**
   - Were payloads suppressed, deduped, or transformed before sending

## Read next

- [Gateway Architecture](/concepts/architecture)
- [Agent Loop](/concepts/agent-loop)
- [Gateway runbook](/gateway)
- [OpenAI provider details](/providers/openai)
