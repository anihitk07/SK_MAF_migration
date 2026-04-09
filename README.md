# Multi-Agent Orchestration: Semantic Kernel → Microsoft Agent Framework (MAF)

This repository demonstrates the same 4-agent incident-analysis workflow implemented three ways — showing how **Semantic Kernel (SK)** manages multi-agent orchestration and how **Microsoft Agent Framework (MAF)** progressively simplifies it, first with a manual turn loop and then with the `SequentialBuilder` workflow API.

> **Official migration guide:**  
> [Migrate from Semantic Kernel to Microsoft Agent Framework (Python)](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/?pivots=programming-language-python)

---

## The Use Case

All three notebooks solve the same problem: a team of specialist AI agents collaborating to diagnose a production incident.

| Agent | Role |
|---|---|
| **ClientAnalyst** | Browser / JS / CORS / upload-behavior analysis |
| **NetworkAnalyst** | DNS / TCP / TLS / load-balancer / WAF analysis |
| **ServerAnalyst** | Backend / runtime / database / resource-limit analysis |
| **Coordinator** | Synthesizes all specialist output into root-cause reasoning and an action plan |

The workflow runs **two rounds**: specialists give their independent analysis in round 1, then cross-examine each other and reach a final conclusion in round 2.

---

## Notebooks at a Glance

| Notebook | Framework | Orchestration Style | Status |
|---|---|---|---|
| [`sk_multiagent_orchestration.ipynb`](sk_multiagent_orchestration.ipynb) | Semantic Kernel | `GroupChatOrchestration` + `RoundRobinGroupChatManager` | ✅ Reference baseline |
| [`maf_multiagent_orchestration.ipynb`](maf_multiagent_orchestration.ipynb) | MAF | Manual async turn loop | ✅ Direct SK→MAF translation |
| [`maf_multiagent_workflow_builder.ipynb`](maf_multiagent_workflow_builder.ipynb) | MAF | `SequentialBuilder` workflow agent | ✅ Idiomatic MAF style |

---

## 1 — Semantic Kernel: `GroupChatOrchestration`

**Notebook:** `sk_multiagent_orchestration.ipynb`

SK provides multi-agent orchestration via the `GroupChatOrchestration` primitive. Each agent is a `ChatCompletionAgent` backed by an `AzureChatCompletion` service, and the runtime that drives message routing is `InProcessRuntime`.

### Key SK orchestration concepts

| Concept | SK API |
|---|---|
| Individual agent | `ChatCompletionAgent(service=..., name=..., instructions=...)` |
| Group management | `RoundRobinGroupChatManager(maximum_invocations=N)` |
| Orchestration container | `GroupChatOrchestration(members=[...], manager=...)` |
| Runtime | `InProcessRuntime` (start / stop lifecycle) |
| Invocation | `await runtime.invoke(orchestration=..., input=...)` |
| Result access | `await result.get(timeout=...)` |

### What the SK code looks like

```python
# One shared AzureChatCompletion service
service = AzureChatCompletion(
    endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    deployment_name=os.getenv("AZURE_OPENAI_CHAT_DEPLOYMENT_NAME"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)

# Agents declared with that service
client_agent  = ChatCompletionAgent(service=service, name="ClientAnalyst",  instructions=CLIENT_INSTRUCTIONS)
network_agent = ChatCompletionAgent(service=service, name="NetworkAnalyst", instructions=NETWORK_INSTRUCTIONS)
server_agent  = ChatCompletionAgent(service=service, name="ServerAnalyst",  instructions=SERVER_INSTRUCTIONS)
coordinator   = ChatCompletionAgent(service=service, name="Coordinator",    instructions=COORDINATOR_INSTRUCTIONS)

# Orchestration: round-robin, 8 turns (4 agents × 2 rounds)
manager = RoundRobinGroupChatManager(maximum_invocations=8)
orchestration = GroupChatOrchestration(members=[client_agent, network_agent, server_agent, coordinator], manager=manager)

# Runtime lifecycle
runtime = InProcessRuntime()
runtime.start()
result = await runtime.invoke(orchestration=orchestration, input=initial_prompt)
final_output = await result.get(timeout=300)
runtime.stop()
```

### SK's limitations for iterative, multi-round flows

- The `GroupChatOrchestration` API controls the full message loop; injecting a **structured second prompt** (built from round-1 output) requires the runtime to finish and be re-invoked, or requires custom manager logic.
- Collecting per-agent responses for reporting means post-processing via `ChatHistory` or capturing streamed `ChatMessageContent` objects.
- The `InProcessRuntime` start/stop lifecycle is boilerplate the application must manage explicitly.
- Dependencies: SK pulls in `google-protobuf` transitively even when no Google AI is used.

---

## 2 — MAF Manual Turn Loop: `FoundryChatClient.as_agent()`

**Notebook:** `maf_multiagent_orchestration.ipynb`

The first MAF migration replaces every SK concept with its MAF equivalent while keeping the same explicit 2-round structure. There is no `InProcessRuntime`, no `GroupChatOrchestration` — just `FoundryChatClient`, agents created via `.as_agent()`, and a direct `await agent.run(prompt)` call per turn.

### SK → MAF concept mapping

| SK concept | MAF equivalent |
|---|---|
| `AzureChatCompletion` service | `FoundryChatClient(project_endpoint=..., model=..., credential=...)` |
| `ChatCompletionAgent` | `chat_client.as_agent(name=..., instructions=...)` |
| `GroupChatOrchestration` | — (replaced by explicit `await agent.run()` calls) |
| `RoundRobinGroupChatManager` | — (replaced by a simple `for agent in participants` loop) |
| `InProcessRuntime` (start/stop) | — (no lifecycle management required) |
| `await result.get(timeout=...)` | `response = await agent.run(prompt)` |
| `ChatMessageContent` | `AgentResponse` (text via `response.text`) |

### What the MAF manual-loop code looks like

```python
from agent_framework import AgentResponse
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential

chat_client = FoundryChatClient(
    project_endpoint=os.getenv("FOUNDRY_PROJECT_ENDPOINT"),
    model=os.getenv("FOUNDRY_MODEL_DEPLOYMENT_NAME"),
    credential=AzureCliCredential(),
)

# Agents are thin wrappers around the same client
client_agent  = chat_client.as_agent(name="ClientAnalyst",  instructions=CLIENT_INSTRUCTIONS)
network_agent = chat_client.as_agent(name="NetworkAnalyst", instructions=NETWORK_INSTRUCTIONS)
server_agent  = chat_client.as_agent(name="ServerAnalyst",  instructions=SERVER_INSTRUCTIONS)
coordinator   = chat_client.as_agent(name="Coordinator",    instructions=COORDINATOR_INSTRUCTIONS)

# Round 1 — each specialist runs independently
for agent in [client_agent, network_agent, server_agent]:
    response = await agent.run(round1_prompt)
    history.append({"agent": agent.name, "text": response.text})

# Coordinator synthesises round 1
coord_r1 = await coordinator.run(_build_coord_prompt(history))

# Round 2 — specialists cross-examine; coordinator concludes
for agent in [client_agent, network_agent, server_agent]:
    response = await agent.run(round2_prompt)
    history.append({"agent": agent.name, "text": response.text})

final = await coordinator.run(_build_final_prompt(history))
```

### What simplifies vs SK

- **No runtime lifecycle.** `InProcessRuntime.start()` / `.stop()` is gone entirely.
- **No orchestration container.** The "group chat" is just a Python `for` loop.
- **No manager configuration.** Turn order and depth are plain Python control flow.
- **Explicit control.** Each round's prompt can be freshly constructed from the previous round's actual output — structured multi-round prompting is trivial.
- **Unified credential model.** `AzureCliCredential` (or any Azure SDK credential) is passed directly; no per-service API-key wiring.

---

## 3 — MAF Workflow Builder: `SequentialBuilder`

**Notebook:** `maf_multiagent_workflow_builder.ipynb`

The workflow-builder version takes the final MAF step: rather than calling `.run()` on individual agents, the agents are composed into a **workflow** using `SequentialBuilder`. The resulting `workflow_agent` behaves like a single agent from the caller's perspective — you stream one prompt in, structured multi-agent output streams back.

### Key `SequentialBuilder` concepts

| Concept | API |
|---|---|
| Compose agents into a pipeline | `SequentialBuilder(participants=[...]).build()` |
| Expose pipeline as a single agent | `workflow.as_agent(name="IncidentWorkflowPipeline")` |
| Streaming execution | `stream = workflow_agent.run(prompt, stream=True)` |
| Per-update access | `async for update in stream:` → `update.author_name`, `update.text` |
| Final response | `await stream.get_final_response()` or `AgentResponse.from_agent_response_updates(updates)` |

### What the workflow-builder code looks like

```python
from agent_framework.orchestrations import SequentialBuilder

# Same 4 agents as before — only the orchestration call changes
workflow = SequentialBuilder(participants=[client_agent, network_agent, server_agent, coordinator]).build()
workflow_agent = workflow.as_agent(name="IncidentWorkflowPipeline")

# Call the entire pipeline as if it were a single agent — streaming
async def run_workflow_round(round_num: int, prompt: str):
    stream = workflow_agent.run(prompt, stream=True)
    updates = []

    async for update in stream:
        updates.append(update)
        author = getattr(update, "author_name", None) or "Workflow"
        text   = getattr(update, "text", "") or ""
        if text.strip():
            print(f"[{author}] {text}")

    if hasattr(stream, "get_final_response"):
        return await stream.get_final_response()
    return AgentResponse.from_agent_response_updates(updates)

round1_result = await run_workflow_round(1, round1_prompt)
final_result  = await run_workflow_round(2, round2_prompt_with_r1_output)
```

### What simplifies vs the manual loop

- **No explicit `for agent in participants` loop.** Participant ordering is declared once in `SequentialBuilder`; the framework drives execution.
- **Streaming built-in.** The `stream=True` flag gives per-agent update events without any extra plumbing — useful for live display in a notebook or UI.
- **Single-agent surface.** Callers only see one `workflow_agent`; swapping orchestration strategies (sequential vs fan-out vs hierarchical) requires only swapping the builder — agent definitions stay unchanged.
- **Author attribution is automatic.** Each `update.author_name` carries the originating agent's name, eliminating the need to track it manually.

---

## Side-by-Side Comparison

| Dimension | Semantic Kernel | MAF Manual Loop | MAF SequentialBuilder |
|---|---|---|---|
| **Agent type** | `ChatCompletionAgent` | `client.as_agent()` | `client.as_agent()` |
| **Service/client** | `AzureChatCompletion` (key/endpoint) | `FoundryChatClient` (endpoint + credential) | `FoundryChatClient` (endpoint + credential) |
| **Orchestration** | `GroupChatOrchestration` + `RoundRobinGroupChatManager` | Python `for` loop + `await agent.run()` | `SequentialBuilder(...).build()` |
| **Runtime lifecycle** | `InProcessRuntime` start / stop | None | None |
| **Multi-round control** | Re-invoke runtime or custom manager | Plain Python control flow | Re-call `workflow_agent.run()` per round |
| **Streaming** | Custom `ChatMessageContent` handler | Not built-in / post-processed | `stream=True` + `async for update in stream` |
| **Auth** | API key per service | Any Azure SDK credential | Any Azure SDK credential |
| **Extra packages** | `semantic-kernel`, `protobuf` | `agent-framework-core`, `agent-framework-foundry` | + `agent-framework-orchestrations` |
| **Lines of orchestration code** | ~25 | ~20 | ~10 |

---

## Setup

### Prerequisites

- Python 3.11+
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) — run `az login` before executing any MAF notebook
- An Azure AI Foundry project with a deployed chat model

### Environment variables

Create a `.env` file at the root of this repository:

```
# Used by the Semantic Kernel notebook
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_CHAT_DEPLOYMENT_NAME=<deployment-name>
AZURE_OPENAI_API_KEY=<your-key>

# Used by both MAF notebooks
FOUNDRY_PROJECT_ENDPOINT=https://<your-project>.services.ai.azure.com/api/projects/<project-name>
FOUNDRY_MODEL_DEPLOYMENT_NAME=<deployment-name>
```

### Install and run

```bash
# Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows PowerShell
# source .venv/bin/activate     # macOS / Linux

# Open any notebook in VS Code and run cells top to bottom
```

> Each notebook's first cell installs its own dependencies; no manual `pip install` is needed.

---

## References

| Resource | Link |
|---|---|
| SK → MAF migration guide | https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/?pivots=programming-language-python |
| MAF `FoundryChatClient` docs | https://learn.microsoft.com/en-us/agent-framework/foundry/ |
| MAF orchestrations (`SequentialBuilder`) | https://learn.microsoft.com/en-us/agent-framework/orchestrations/ |
| Semantic Kernel multi-agent docs | https://learn.microsoft.com/en-us/semantic-kernel/frameworks/agent/agent-orchestration/ |
| Azure AI Foundry | https://ai.azure.com |
