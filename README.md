# Agent Analytics Wrapper Pattern  
**Per-Agent Observability for Autonomous AI Systems**

Yohei (@yoheinakajima) – January 30, 2026

## Core Concept

Wrap (or decorate) any function/tool that an agent invokes, injecting an **agent ID** to automatically capture usage logs, latency, success/failure, token usage, etc. without changing the function's core logic.

This pattern is widely used in production agent frameworks (LangGraph, LlamaIndex, custom swarms, Moltbook-style agent coordination) to achieve per-agent attribution in scalable, multi-agent environments.

### Why This Pattern Works Well

- Minimal invasiveness: wrap once, forget
- Works on any callable (tools, APIs, other agents, even sub-agents)
- Scales naturally to agent swarms / forking
- Enables dashboards like:
  - Calls per agent
  - Latency distribution per agent per tool
  - Cost attribution per agent
  - Error patterns per agent
  - Swarm behavior insights

## Implementation Example (Python – Decorator Style)

```python
from functools import wraps
import time
import uuid
from typing import Callable, Any

# Simple per-agent context (in production: use contextvars, LangGraph state, or middleware)
class AgentContext:
    def __init__(self):
        self.agent_id: str = str(uuid.uuid4())  # or persistent ID for long-lived agents

current_agent_ctx = AgentContext()

def track_agent_usage(
    agent_id_param: str = "agent_id",          # optional: if passed explicitly in kwargs
    log_fn=print,                              # replace with your logger / OTEL / Prometheus
) -> Callable:
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            # Resolve agent ID: context > explicit kwarg > fallback
            agent_id = (
                kwargs.get(agent_id_param)
                or getattr(current_agent_ctx, "agent_id", "unknown")
            )

            start = time.perf_counter()
            log_fn(f"Agent {agent_id} → {func.__name__} started | args={args[:2]}...")

            try:
                result = func(*args, **kwargs)
                duration = time.perf_counter() - start
                log_fn(f"Agent {agent_id} → {func.__name__} succeeded | duration={duration:.3f}s")
                # Emit metrics here: Prometheus, OTEL span, DB insert, etc.
                return result
            except Exception as e:
                duration = time.perf_counter() - start
                log_fn(f"Agent {agent_id} → {func.__name__} failed | duration={duration:.3f}s | error={str(e)}")
                raise

        return wrapper
    return decorator

# Example usage: wrap your tools once
@track_agent_usage()
def search_web(query: str) -> str:
    # Simulate real work
    time.sleep(1.2)
    return f"Results for '{query}'"

# In agent loop – agent calls normally, wrapper captures automatically
result = search_web("latest on Moltbook OpenClaw")
