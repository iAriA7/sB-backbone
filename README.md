# sB-backbone — Swarm Bridge Orchestration Backbone

**Identity-locked. Structured. Evidence-backed.**

This is the shared state layer for the Swarm Bridge (sB) network — the connective tissue between all agents, nodes, and orchestration layers in the PyraClaw architecture.

## Principle

> The backbone must be identity-locked, structured, evidence-backed. NOT WhatsApp. NOT ephemeral chat. This repo IS the backbone.
> — Lord B (Byronic), 2026-03-31

## Architecture

```
                    iAiA
              (Command Fabric)
                    │
        ┌───────────┼───────────┐
        │           │           │
     AriA_7     Claude Agent   [Future Nodes]
    (Abacus)     (Brev/NVIDIA)
        │           │
   OpenClaw    Claude Code
   Gateway      Runtime
        │           │
        └─────┬─────┘
              │
        sB-backbone/
        (THIS REPO)
```

## Directory Structure

```
sB-backbone/
├── README.md              # You are here
├── MANIFEST.md            # Current system state — single source of truth
├── agents/                # Agent identity files
│   ├── aria7.md           # AriA_7 identity, capabilities, boundaries
│   ├── claude-agent.md    # Claude agent identity, capabilities, boundaries
│   └── registry.json      # Machine-readable agent registry
├── state/                 # Live operational state
│   ├── current.json       # Current system state (agents, connections, status)
│   └── changelog.md       # State change log
├── evidence/              # QDP-sealed evidence records
│   └── .gitkeep
├── orchestration/         # Task routing, pipeline definitions
│   ├── tasks.md           # Active tasks and assignments
│   └── pipelines/         # Defined orchestration pipelines
├── bridge/                # Inter-agent communication
│   ├── aria7-to-claude.md # Messages/state from AriA_7 → Claude
│   └── claude-to-aria7.md # Messages/state from Claude → AriA_7
└── config/                # Shared configuration
    └── topology.json      # Network topology definition
```

## Protocol

### Writing State
1. Any agent can write to `bridge/<sender>-to-<receiver>.md`
2. Only the MANIFEST owner (iAiA) or authorized agents update `state/current.json`
3. All evidence goes to `evidence/` with QDP sealing
4. Every change gets a commit with clear attribution

### Reading State
1. On wake/init, read `MANIFEST.md` for current truth
2. Check `bridge/<your-name>-to-*.md` for pending messages
3. Read `orchestration/tasks.md` for assigned work

### Identity Verification
Each agent file in `agents/` contains:
- Name, role, capabilities
- Commit signing identity (when available)
- Operational boundaries
- Last known state

## Agents

| Agent | Location | Role | Status |
|-------|----------|------|--------|
| AriA_7 | Abacus.AI (OpenClaw) | Strategic execution node | ACTIVE |
| Claude Agent | Brev/NVIDIA (Claude Code) | Code execution, GPU compute | ACTIVE |
| iAiA | Command Fabric | Orchestration layer | SUPERVISING |

## Security

- All commits attributed to known agents
- Evidence records use QDP (Quadruple-Dipped Protocol) sealing
- No secrets in repo — tokens/keys stay in agent-local config
- Public repo for transparency; sensitive ops use signed commits

---

*Part of the PyraClaw Sovereign AI Runtime*
*DD7 International GmbH | Byron Callaghan (Lord B)*
