# 🧭 Architecture Overview: LightAgent on Metamorphosis-Agent

**Version:** 1.0
**Date:** June 24, 2026
**Target:** box12 (fresh deployment)
**Base:** https://github.com/salmonhealer772/metamorphosis-agent
**Core Runtime:** https://github.com/wanxingai/LightAgent (v0.9.0)

---

## 📌 One-Paragraph Summary

This is metamorphosis-agent with OpenClaw's agent runtime replaced by LightAgent. Everything else stays identical: OpenViking memory, RepoMap tool, workspace identity files (AGENTS.md, SOUL.md), health monitoring, and the full tool ecosystem. LightAgent provides deterministic workflows (LightFlow), enhanced memory governance (MemoryPolicy), intent-based multi-agent routing (LightSwarm), and structured observability (TraceRecorder). A minimal session orchestrator (~400 lines) bridges LightAgent's library model with metamorphosis-agent's session-based patterns.

---

## 🏗️ Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    SESSION ORCHESTRATOR                     │
│  (Minimal layer: session queueing, bootstrap loading,       │
│   health integration, agent lifecycle)                      │
└───────────────────┬─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────┐
│                  LIGHTAGENT RUNTIME                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │LightAgent   │  │LightFlow    │  │LightSwarm           │ │
│  │(core agent) │  │(workflows)  │  │(multi-agent)        │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ToolRegistry │  │MemoryPolicy │  │TraceRecorder        │ │
│  │+ MCP        │  │+ OpenViking │  │+ Guardrails         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└───────────────────┬─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              WORKSPACE & TOOL ECOSYSTEM                     │
│  ┌─────────────────┐  ┌─────────────────────────────────┐   │
│  │OpenViking       │  │Workspace Identity Files         │   │
│  │(ov.py CLI)      │  │- AGENTS.md, SOUL.md, USER.md    │   │
│  │- Vector memory  │  │- TOOLS.md, MEMORY.md            │   │
│  │- all-minilm     │  │- HEARTBEAT.md                   │   │
│  └─────────────────┘  └─────────────────────────────────┘   │
│  ┌─────────────────┐  ┌─────────────────────────────────┐   │
│  │Tools            │  │Health Monitoring                │   │
│  │- RepoMap        │  │- health-state.json              │   │
│  │- search_advanced│  │- 30-min heartbeat pattern       │   │
│  │- web_fetch      │  │- Self-healing                   │   │
│  └─────────────────┘  └─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 What Changes (OpenClaw → LightAgent)

| Component | Before (OpenClaw) | After (LightAgent) | Impact |
|-----------|---------|----------|--------|
| **Agent Runtime** | OpenClaw embedded agent (`pi-agent-core`) | `LightAgent` class | Modern, library-based execution engine |
| **Workflows** | TaskFlow (detached tasks) | `LightFlow` (DAG, checkpointed, approvals) | Deterministic multi-step with resume/rerun |
| **Memory Layer** | Session-based + OpenViking | `MemoryPolicy` + OpenViking adapter | Provenance tracking, write admission controls |
| **Multi-Agent** | Subagents (session-based) | `LightSwarm` (intent-based delegation) | Automatic query routing by role |
| **Tool System** | OpenClaw tools + MCP | `ToolRegistry` + MCP native | Rich metadata, adaptive filtering |
| **Observability** | Session logs + streaming events | `TraceRecorder` (structured, exportable) | Prompt-safe traces with event taxonomy |
| **Safety** | Approval flows, sandboxing | `Guardrails` templates | Policy-driven input/tool/output validation |

---

## ✅ What Stays Identical

| Component | Status | Details |
|-----------|--------|---------|
| **OpenViking** | ✅ Unchanged | Same vector memory, same `ov.py` CLI, same Ollama backend |
| **RepoMap** | ✅ Unchanged | Same codebase comprehension tool |
| **Search Tools** | ✅ Unchanged | `search_advanced.py`, `search.py` preserved |
| **Workspace Files** | ✅ Unchanged | `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `MEMORY.md`, `USER.md` |
| **Health Monitoring** | ✅ Unchanged | `health-state.json`, 30-min heartbeat, self-healing patterns |
| **Context Management** | ✅ Unchanged | 262K token cap, compaction, archiving to OpenViking |
| **Setup/Deployment** | ✅ Unchanged | `setup.sh`, `run.sh`, portable structure |

---

## 📦 Core Components Deep Dive

### 1. LightAgent (Core Runtime)

**Purpose:** Single agent execution with model calls, tools, memory, streaming, tracing

**Key Features:**
- OpenAI-compatible API (OpenAI, DeepSeek, Qwen, Anthropic, etc.)
- Streaming output with OpenAI format
- Tool calling with `tool_info` metadata
- Memory integration via `MemoryProtocol`
- Opt-in structured tracing (`trace=True`)

**Usage Pattern:**
```python
from LightAgent import LightAgent

agent = LightAgent(
    name="box12-agent",
    model="deepseek/deepseek-chat",
    api_key=***
    base_url="...",
    tools=[search_web, repomap, file_read, file_write],
    memory=openviking_adapter,
    memory_policy=MemoryPolicy(...)
)

response = agent.run("Analyze this codebase", trace=True)
```

---

### 2. LightFlow (Workflow Orchestration)

**Purpose:** Deterministic multi-step workflows with DAG dependencies

**Key Features:**
- Step definitions with explicit dependencies
- Checkpointed execution with resume/rerun support
- Approval nodes for human-in-the-loop
- Fallback agents for fault tolerance
- Step-level metadata (duration, attempts, retry counts)
- Traceable execution

**Usage Pattern:**
```python
from LightAgent import LightFlow, JsonLightFlowStore

store = JsonLightFlowStore(".lightflow_runs")

flow = (
    LightFlow(store=store)
    .step("research", agent=research_agent, timeout=30, max_retry=2)
    .step("analyze", agent=analyze_agent, depends_on=["research"])
    .step("write", agent=writer_agent,
           depends_on=["analyze"],
           requires_approval=True)
)

result = flow.run("Q2 market analysis", run_id="analysis-001", trace=True)

# Resume if interrupted
if not result.success:
    result = flow.resume("analysis-001")
```

**Step Statuses:**
- `pending`, `running`, `success`, `failed`, `skipped`, `waiting_approval`

---

### 3. MemoryPolicy + OpenViking Adapter

**Purpose:** Structured memory governance on top of OpenViking's vector storage

**Key Features:**
- **Provenance tracking:** `source`, `scope`, `agent_name`, `confidence`, `trust_level`
- **Write admission:** Block low-quality writes (length, duplicates, attribution)
- **Scoped retrieval:** Filter by source, scope, agent, trust level
- **Namespace isolation:** Tenant/environment separation
- **Expiration enforcement:** Time-bound memory validity

**Usage Pattern:**
```python
from LightAgent import MemoryPolicy, MemoryScope
from openviking_adapter import OpenVikingMemory

memory = OpenVikingMemory()

agent = LightAgent(
    memory=memory,
    memory_policy=MemoryPolicy(
        namespace="box12",
        allowed_sources=("user", "reflection", "tool"),
        allowed_scopes=("user", "agent"),
        reject_duplicate_writes=True,
        min_write_length=15,
        enforce_expires_at=True
    )
)

# Memory write with scope metadata
agent.run(
    "Store this finding",
    user_id="friend",
    scope=MemoryScope.reflection(
        agent_name="analyst",
        confidence=0.92,
        trust_level="high"
    )
)
```

---

### 4. LightSwarm (Multi-Agent Collaboration)

**Purpose:** Intent-based routing across specialized agents

**Key Features:**
- Automatic query classification and routing
- Role-based agent delegation
- Cross-agent collaboration with handoffs
- Delegation state tracking in memory

**Usage Pattern:**
```python
from LightAgent import LightSwarm, LightAgent

researcher = LightAgent(name="researcher", role="Information gathering")
writer = LightAgent(name="writer", role="Content creation")
analyst = LightAgent(name="analyst", role="Data interpretation")

swarm = LightSwarm(
    agents=[researcher, writer, analyst],
    intent_recognition=True
)

response = swarm.run("Analyze Q2 trends and write a report")
# Auto-routes: researcher → analyst → writer
```

---

### 5. TraceRecorder (Observability)

**Purpose:** Structured, exportable execution traces

**Key Features:**
- Event taxonomy: `run`, `model`, `tool`, `error`, `workflow`
- Export capability (`export_trace()`)
- Prompt-safe summaries (token-efficient)
- Workflow-level traceability
- Langfuse integration support

**Usage Pattern:**
```python
result = agent.run("Complex task", trace=True, result_format="object")

# Export trace events
for event in agent.export_trace():
    print(f"{event['type']}: {event['data']}")
    # Types: run_start, model_request, tool_call, tool_result, run_end
```

---

### 6. Guardrails (Safety Controls)

**Purpose:** Policy-driven safety templates

**Key Features:**
- **Input guardrails:** Privacy checks, URL blocking, secret detection
- **Tool guardrails:** Pre-execution approval for sensitive operations
- **Output guardrails:** Redaction and validation
- Custom guardrail extensions

**Usage Pattern:**
```python
from LightAgent import (
    privacy_input_guardrail,
    sensitive_tool_confirmation_guardrail,
    output_redaction_guardrail
)

agent = LightAgent(
    input_guardrails=[privacy_input_guardrail],
    tool_guardrails=[sensitive_tool_confirmation_guardrail],
    output_guardrails=[output_redaction_guardrail]
)
```

---

## 🔄 Session Orchestrator (New Component)

**Purpose:** Bridge LightAgent's library model with metamorphosis-agent's session patterns

**Responsibilities:**
1. **Session queueing** — Serialize runs per session context
2. **Bootstrap loading** — Inject `AGENTS.md`, `SOUL.md`, `USER.md`, `MEMORY.md`
3. **Health integration** — Load `health-state.json`, trigger self-healing
4. **Agent lifecycle** — Create, configure, and manage LightAgent instances
5. **Context assembly** — Build system prompts with workspace files

**Estimated Size:** ~400 lines of Python

**Location:** `.openclaw/workspace/session_orchestrator/`

---

## 📁 Directory Structure (Modded)

```
metamorphosis-agent/
├── run.sh                      # Entry point (unchanged)
├── setup.sh                    # Installation script (modified for LightAgent)
├── .local/bin/                # Local binaries (node, npm, Python, LightAgent)
├── .openclaw/
│   ├── workspace/
│   │   ├── AGENTS.md          # Agent rules (unchanged)
│   │   ├── SOUL.md            # Personality (unchanged)
│   │   ├── IDENTITY.md        # Self-concept (unchanged)
│   │   ├── USER.md            # Human profile (unchanged)
│   │   ├── TOOLS.md           # Tool documentation (unchanged)
│   │   ├── HEARTBEAT.md       # Health checks (unchanged)
│   │   ├── MEMORY.md          # Curated memory (unchanged)
│   │   ├── ov.py              # OpenViking CLI (unchanged)
│   │   ├── session_orchestrator/  # NEW: Session management layer
│   │   │   ├── __init__.py
│   │   │   ├── orchestrator.py    # Core orchestration
│   │   │   ├── bootstrap.py       # Context loading
│   │   │   ├── health.py          # Health monitoring
│   │   │   └── agent_factory.py   # Agent instantiation
│   │   ├── openviking_adapter.py  # NEW: MemoryPolicy integration
│   │   ├── tools/
│   │   │   └── repomap            # (unchanged)
│   │   └── health-state.json      # (unchanged)
│   └── lightflow_runs/            # NEW: Workflow checkpoints
├── .openviking/                   # OpenViking config (unchanged)
├── scripts/                       # Helper scripts (unchanged)
└── diagnostics/                   # Diagnostic tools (unchanged)
```

---

## 🚀 Setup Flow (Modified)

### Phase 1: Base Installation (Unchanged)
1. Node.js 18+ installation
2. Python 3 environment setup
3. Ollama installation and service startup
4. `all-minilm` model pull
5. OpenViking configuration (`ov.conf`, `ov.py`)

### Phase 2: LightAgent Installation (New)
6. LightAgent package installation (`pip install lightagent`)
7. Dependencies: `mem0ai`, `mcp`, `httpx`, `PyYAML`, `loguru`
8. Tool ecosystem registration (RepoMap, search tools → ToolRegistry)
9. Session orchestrator setup

### Phase 3: Workspace Initialization (Unchanged)
10. Workspace files load (`AGENTS.md`, `SOUL.md`, etc.)
11. `health-state.json` initialization
12. OpenViking verification (`ov.py status`)

---

## 🎯 Key Design Decisions

### 1. Why LightAgent Over OpenClaw Runtime?

| Decision Rationale | Explanation |
|-------------------|-------------|
| **Deterministic workflows** | LightFlow provides explicit DAG orchestration with checkpoints — superior for complex, multi-step tasks |
| **Memory governance** | MemoryPolicy adds provenance and admission controls on top of OpenViking's vector storage |
| **Intent-based routing** | LightSwarm's automatic query classification reduces coordination overhead |
| **Structured observability** | TraceRecorder's exportable events enable better debugging and external analysis |
| **Library-based flexibility** | LightAgent as a library (vs. daemon) offers easier extension and integration |
| **Active development** | LightAgent's rapid iteration (v0.6 → v0.9 in 8 weeks) ensures continuous improvement |

### 2. Why Keep OpenViking?

- **Proven memory system** — Already operational in box7 with established patterns
- **Semantic search** — Superior to flat file approaches
- **CLI maturity** — `ov.py` provides intuitive store/find/index operations
- **Vector storage** — Ollama + all-minilm backend is stable and efficient
- **No reinvention** — LightAgent's `MemoryProtocol` wraps OpenViking cleanly

### 3. Why Minimal Session Orchestrator?

- **LightAgent is library-based** — Requires orchestration layer for session management
- **Preserves session patterns** — Maintains bootstrap loading, health monitoring, context assembly
- **Small footprint** — ~400 lines vs. OpenClaw's full Gateway daemon
- **Focused responsibility** — Handles only what LightAgent doesn't provide natively

---

## 📊 Comparison Matrix

| Aspect | OpenClaw Runtime | LightAgent Runtime | Advantage |
|--------|-----------------|-------------------|-----------|
| **Workflow Orchestration** | TaskFlow (detached) | LightFlow (DAG, checkpointed) | **LightAgent** |
| **Memory Governance** | Session + compaction | MemoryPolicy + provenance | **LightAgent** |
| **Multi-Agent Routing** | Subagents (sessions) | LightSwarm (intent-based) | **LightAgent** |
| **Tool Metadata** | Tool ecosystem | ToolRegistry + adaptive | **LightAgent** |
| **Observability** | Session logs | TraceRecorder (structured) | **LightAgent** |
| **Safety Controls** | Approvals + sandboxing | Guardrails templates | **LightAgent** |
| **Session Management** | Gateway daemon | Minimal orchestrator | **OpenClaw** (mature) |
| **Channel Integration** | 20+ native channels | API-first (streaming) | **OpenClaw** |
| **Development Pace** | Established | Rapid (4 releases/8 weeks) | **LightAgent** |
| **Deployment Model** | Service-based | Library-based | **Tie** |

---

## 🔧 Integration Points

### OpenViking ↔ LightAgent MemoryProtocol

**Adapter Interface:**
```python
class OpenVikingMemory:
    """Implements LightAgent's MemoryProtocol"""

    def store(self, data: str, user_id: str) -> dict:
        # Wrap ov.py store command
        # Return: {"stored": True, "memory_id": "...", "user_id": "..."}
        pass

    def retrieve(self, query: str, user_id: str) -> dict:
        # Wrap ov.py find command
        # Return: {"results": [...]}
        pass
```

**MemoryPolicy Integration:**
- Namespace: `"box12"`
- Allowed sources: `"user"`, `"reflection"`, `"tool"`
- Write admission: min length 15, reject duplicates
- Expiration: enforce time-bound validity

---

### Tools ↔ ToolRegistry

**Registration Pattern:**
```python
from LightAgent import ToolRegistry

registry = ToolRegistry()

@registry.tool
def search_web(query: str, sources: str = "all", count: int = 5) -> str:
    """Multi-source web search"""
    # Implementation using search_advanced.py

search_web.tool_info = {
    "tool_name": "search_web",
    "tool_description": "Search Wikipedia, Wikidata, Bing",
    "tool_params": [...],
    "categories": ["research", "information"],
    "estimated_latency_ms": 2500
}
```

**Existing Tools Mapped:**
- `search_advanced.py` → `search_web` tool
- `repomap` → `analyze_codebase` tool
- `web_fetch` → `fetch_url` tool
- File operations → `read_file`, `write_file`, `edit_file` tools

---

### Health Monitoring ↔ Session Orchestrator

**Health Check Pattern:**
```python
def load_health_state(workspace: Path) -> dict:
    """Load and interpret health-state.json"""
    health_file = workspace / ".openclaw" / "health-state.json"

    with open(health_file) as f:
        health = json.load(f)

    # Check for down services
    for service, status in health.items():
        if status.get("status") == "down":
            logger.warning(f"{service} is down — triggering self-healing")
            # Auto-restart Ollama, OpenViking as needed
```

**Self-Healing Actions:**
- Ollama down → `ollama serve &`
- OpenViking down → Verify service, restart if needed
- Disk >90% → Alert user, suggest cleanup

---

## 🎓 Onboarding Guide for New Maintainer

### Month 1 Learning Path

**Week 1: Foundation**
- ✅ Read this architecture overview
- ✅ Study LightAgent README (https://github.com/wanxingai/LightAgent)
- ✅ Review metamorphosis-agent base repo
- ✅ Understand OpenViking memory system

**Week 2: Core Components**
- ✅ Deep dive: LightAgent class
- ✅ Deep dive: LightFlow workflows
- ✅ Study: MemoryPolicy + OpenViking adapter
- ✅ Review: ToolRegistry patterns

**Week 3: Session Layer**
- ✅ Study: Session orchestrator design
- ✅ Review: Bootstrap context loading
- ✅ Understand: Health monitoring integration
- ✅ Explore: Workspace file patterns

**Week 4: Multi-Agent & Advanced**
- ✅ Study: LightSwarm intent routing
- ✅ Review: TraceRecorder observability
- ✅ Explore: Guardrails safety patterns
- ✅ Practice: Run diagnostic checks

### Key Files to Know

| File | Purpose | Priority |
|------|---------|----------|
| `LIGHTAGENT_ARCHITECTURE_PLAN.md` | This document | 🔴 Essential |
| `.openclaw/workspace/AGENTS.md` | Agent rules, behavioral patterns | 🔴 Essential |
| `.openclaw/workspace/SOUL.md` | Personality, core truths | 🔴 Essential |
| `session_orchestrator/orchestrator.py` | Session management | 🔴 Essential |
| `openviking_adapter.py` | Memory integration | 🟡 Important |
| `.openclaw/workspace/ov.py` | OpenViking CLI | 🟡 Important |
| `HEARTBEAT.md` | Health check patterns | 🟡 Important |
| `TOOLS.md` | Tool ecosystem docs | 🟢 Reference |

### Diagnostic Checklist

Run this prompt to verify system health:
```
 diagnostics/agent-diagnostic-prompt.md
```

**Checks:**
- ✅ Ollama service status
- ✅ OpenViking availability
- ✅ all-minilm model loaded
- ✅ Workspace files present
- ✅ LightAgent runtime operational
- ✅ Tool ecosystem registered
- ✅ Health monitoring active

---

## 📚 Reference Documentation

### LightAgent Official
- **Repository:** https://github.com/wanxingai/LightAgent
- **README:** Core usage patterns, API reference
- **FAQ:** https://github.com/wanxingai/LightAgent/blob/main/FAQ.md
- **LightFlow Guide:** https://github.com/wanxingai/LightAgent/blob/main/docs/lightflow.md
- **Memory Security:** https://github.com/wanxingai/LightAgent/blob/main/docs/memory_security.md
- **Tools Guide:** https://github.com/wanxingai/LightAgent/blob/main/docs/tools.md

### Metamorphosis-Agent Base
- **Repository:** https://github.com/salmonhealer772/metamorphosis-agent
- **README:** System overview, setup guide
- **Workspace:** AGENTS.md, SOUL.md, TOOLS.md

### OpenViking
- **CLI:** `ov.py` (in workspace)
- **Commands:** `status`, `store`, `find`, `index`, `ls`
- **Config:** `.openviking/ov.conf`

---

## 🎯 Success Metrics

### System Health
- **Service uptime:** Ollama, OpenViking > 99%
- **Memory operations:** OpenViking store/find latency < 2s
- **Workflow execution:** LightFlow checkpoint success rate > 95%
- **Tool availability:** All tools registered and operational

### Developer Experience
- **Onboarding time:** New maintainer productive within 4 weeks
- **Debug capability:** Trace exports enable root-cause analysis
- **Extension ease:** New tools added via ToolRegistry in < 1 hour
- **Documentation clarity:** This plan enables independent onboarding

---

## 🚦 Quick Start Commands

```bash
# Initial setup
git clone https://github.com/salmonhealer772/metamorphosis-agent
cd metamorphosis-agent
./setup.sh  # Modified for LightAgent

# Start agent
./run.sh

# Check health
python3 .openclaw/workspace/ov.py status
cat .openclaw/health-state.json

# Store memory
python3 .openclaw/workspace/ov.py store "system initialized with LightAgent runtime"

# Query memory
python3 .openclaw/workspace/ov.py find "how to run workflows"

# Analyze codebase
.openclaw/tools/repomap .
```

---

## 📝 Maintenance Notes

### Regular Tasks
- **Daily:** Review session logs in `memory/YYYY-MM-DD.md`
- **Weekly:** Check OpenViking memory usage, prune if needed
- **Monthly:** Review and update `MEMORY.md` with curated insights
- **Quarterly:** Full diagnostic via `agent-diagnostic-prompt.md`

### Upgrade Path
- **LightAgent updates:** Monitor https://github.com/wanxingai/LightAgent/releases
- **OpenViking updates:** Check Ollama model updates (`all-minilm`)
- **Tool ecosystem:** Add new tools to ToolRegistry as needed

---

## 🏁 Summary

**This architecture delivers:**
1. ✅ **Deterministic workflows** with LightFlow's checkpointed DAG orchestration
2. ✅ **Enhanced memory governance** via MemoryPolicy on OpenViking
3. ✅ **Intent-based multi-agent routing** with LightSwarm
4. ✅ **Structured observability** through TraceRecorder
5. ✅ **Policy-driven safety** with Guardrails templates
6. ✅ **Preserved ecosystem** — OpenViking, RepoMap, workspace files unchanged

**The swap modernizes the runtime** while retaining proven patterns, resulting in a more flexible, observable, and workflow-capable agent system.

---

*Document prepared for box12 deployment. Next maintainer: Start with Week 1 of onboarding guide, then run diagnostic checklist.*
