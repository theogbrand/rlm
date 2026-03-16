# RLM Core Architecture

## Overview

RLM (Recursive Language Models) is an inference engine that enables LMs to programmatically examine, decompose, and recursively call themselves over their input. Instead of `llm.completion(prompt)`, you call `rlm.completion(prompt)` — the LM gets a Python REPL where it can write code, make sub-LM calls, and iterate until it finds an answer.

**This is NOT related to Claude Code subagents or multi-agent teams.** RLM is a standalone library with conceptual parallels (hierarchical delegation, depth-based routing) but no integration with Claude Code.

---

## The 4 Core Systems

### 1. RLM Orchestrator (`rlm/core/rlm.py`)

The main loop. Per completion call:
1. Spawns an LMHandler (socket server) + Environment (REPL)
2. Iterates up to `max_iterations`:
   - Sends prompt → LM responds with `` ```repl `` code blocks → executes in REPL → checks for `FINAL()` → repeats or returns
3. Manages depth tracking, budget/timeout/token limits, compaction (context summarization at 85% capacity)
4. Recursive subcalls via `_subcall()` — creates a child RLM at `depth+1` with remaining budget

### 2. LMHandler (`rlm/core/lm_handler.py`)

Multi-threaded TCP socket server that routes LM API requests:
- Main process and REPL subprocesses communicate over sockets (4-byte length prefix + JSON)
- Routes by depth: `depth=0` → default client, `depth=1` → optional alternative backend
- Supports single and batched completions

### 3. Environments (`rlm/environments/`)

Where code executes. 6 options:

| Environment | Isolation | Mechanism |
|---|---|---|
| `LocalREPL` | None (same process) | `exec()` with sandboxed globals |
| `ModalREPL` | Cloud (Modal) | Flask broker + HTTP polling |
| `DockerREPL` | Container | Docker image per call |
| `PrimeREPL` | Cloud (Prime Intellect) | HTTP broker pattern |
| `DaytonaREPL` | Cloud (Daytona) | HTTP broker pattern |
| `E2BREPL` | Cloud (E2B) | E2B SDK |

Each environment injects these functions into the REPL:
- `llm_query(prompt, model?)` — single LM completion via socket → LMHandler
- `rlm_query(prompt, model?)` — recursive child RLM call (or fallback to llm_query at max_depth)
- `llm_query_batched()` / `rlm_query_batched()` — concurrent versions
- `FINAL(answer)` / `FINAL_VAR(name)` — signal completion
- `SHOW_VARS()` — inspect REPL state

### 4. LM Clients (`rlm/clients/`)

Pluggable backends, all implementing `completion()`, `acompletion()`, `get_usage_summary()`:
- OpenAI (+ vLLM, OpenRouter, Vercel AI Gateway via `base_url`)
- Anthropic
- Gemini
- Azure OpenAI
- Portkey (multi-model router)
- LiteLLM (100+ providers)

---

## End-to-End Data Flow

```
User → rlm.completion(prompt)
  → LMHandler starts (TCP socket server)
  → Environment starts (REPL with context loaded)
  → Loop (max_iterations):
      LM generates response with ```repl code blocks
      → Each code block executed in Environment
        → Code can call llm_query() → socket → LMHandler → Client → API
        → Code can call rlm_query() → spawns child RLM (recursive)
      → Check for FINAL()/FINAL_VAR()
      → If found → return RLMChatCompletion
      → Otherwise format iteration, append to history, continue
```

### Recursive Depth Pipeline

```
Depth 0 (root):  Full RLM with REPL, default model
Depth 1 (child): Full RLM with REPL, optionally different model (other_backends)
Depth N (leaf):  At max_depth, rlm_query falls back to plain llm_query (no REPL)
```

### Isolated Environment (Modal) Pipeline

```
ModalREPL.setup() → launches Modal function with Flask broker
Code calls llm_query() → POST /enqueue to broker → blocks
Host poller → GET /pending → forwards to LMHandler via socket → POST /respond
Broker unblocks → returns response to sandbox code
```

### Socket Protocol

```
Request:  { prompt, prompts?, model?, depth }
Response: { error?, chat_completion?, chat_completions? }
Wire format: 4-byte big-endian length + UTF-8 JSON
```

---

## Key Data Structures (`rlm/core/types.py`)

```
RLMChatCompletion
├─ root_model: str
├─ response: str
├─ usage_summary: UsageSummary
│  └─ model_usage_summaries: {model: ModelUsageSummary(calls, tokens, cost)}
├─ execution_time: float
└─ metadata: dict (if logger enabled)
   ├─ run_metadata: RLMMetadata
   └─ iterations: [RLMIteration]
      ├─ prompt, response, final_answer, iteration_time
      └─ code_blocks: [CodeBlock]
         └─ result: REPLResult
            ├─ stdout, stderr, locals, execution_time
            └─ rlm_calls: [RLMChatCompletion]  # recursive
```

---

## Configuration (`RLM()` constructor)

```python
RLM(
    backend="openai",                  # "openai", "anthropic", "portkey", "litellm", "gemini", "azure_openai"
    backend_kwargs={"api_key": "...", "model_name": "gpt-4o"},
    environment="local",               # "local", "modal", "docker", "prime", "daytona", "e2b"
    environment_kwargs={},
    max_depth=1,                       # Max recursion depth
    max_iterations=30,                 # Max iterations per completion
    max_budget=None,                   # USD spend limit
    max_timeout=None,                  # Seconds limit
    max_tokens=None,                   # Total token limit
    max_errors=None,                   # Consecutive error limit
    custom_system_prompt=None,         # Override default system prompt
    other_backends=None,               # Alt backend for child depths
    other_backend_kwargs=None,
    logger=None,                       # RLMLogger for trajectory capture
    verbose=False,                     # Rich console output
    persistent=False,                  # Reuse env across calls
    custom_tools=None,                 # Inject functions/data into REPL
    compaction=False,                  # Summarize history near context limit
)
```

---

## Files to Edit by Use Case

| Goal | File(s) |
|---|---|
| Change iteration loop / orchestration | `rlm/core/rlm.py` |
| Modify system prompt | `rlm/utils/prompts.py` |
| Change REPL functions available to LM | `rlm/environments/local_repl.py` |
| Change code/answer parsing | `rlm/utils/parsing.py` |
| Add new LM backend | `rlm/clients/` + `rlm/clients/__init__.py` |
| Add new sandbox environment | `rlm/environments/` + `rlm/environments/base_env.py` |
| Change data structures / return types | `rlm/core/types.py` |
| Change socket protocol | `rlm/core/comms_utils.py` |
| Change logging / trajectory capture | `rlm/logger/rlm_logger.py` |
