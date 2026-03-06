# ADK Python — Callbacks Reference

## Overview

Callbacks intercept agent execution at key lifecycle points. They can:
- Observe behavior (logging, monitoring)
- Modify requests/responses
- Short-circuit execution (return early without calling the model/tool)

## Callback Signatures

```python
from google.adk.agents.callback_context import CallbackContext
from google.adk.agents.invocation_context import InvocationContext
from google.adk.models import LlmRequest, LlmResponse
from google.adk.tools import BaseTool
from google.adk.events import Event
from typing import Optional, AsyncGenerator

# ---- AGENT LIFECYCLE ----

def before_agent_callback(callback_context: CallbackContext) -> Optional[types.Content]:
    """Called before the agent starts processing.
    Return Content to skip agent execution entirely."""
    return None  # proceed normally

def after_agent_callback(callback_context: CallbackContext) -> Optional[types.Content]:
    """Called after the agent finishes.
    Return Content to replace the agent's final response."""
    return None

# ---- MODEL LIFECYCLE ----

def before_model_callback(
    callback_context: CallbackContext, llm_request: LlmRequest
) -> Optional[LlmResponse]:
    """Called before each LLM API call.
    Modify llm_request in place, or return LlmResponse to skip the call."""
    # Example: log prompt
    print(f"Sending to LLM: {llm_request.contents[-1]}")
    return None

def after_model_callback(
    callback_context: CallbackContext, llm_response: LlmResponse
) -> Optional[LlmResponse]:
    """Called after each LLM response.
    Return a new/modified LlmResponse to replace it."""
    return llm_response

# ---- TOOL LIFECYCLE ----

def before_tool_callback(
    tool: BaseTool, args: dict, callback_context: CallbackContext
) -> Optional[dict]:
    """Called before each tool execution.
    Return a dict to short-circuit the tool (use that as the result)."""
    print(f"Tool '{tool.name}' called with args: {args}")
    return None  # proceed with actual tool

def after_tool_callback(
    tool: BaseTool, args: dict, callback_context: CallbackContext, tool_response: dict
) -> Optional[dict]:
    """Called after each tool execution.
    Return a dict to replace the tool's result."""
    return tool_response
```

## Attaching Callbacks

```python
from google.adk.agents import Agent

agent = Agent(
    model="gemini-2.5-flash",
    name="my_agent",
    before_agent_callback=before_agent_callback,
    after_agent_callback=after_agent_callback,
    before_model_callback=before_model_callback,
    after_model_callback=after_model_callback,
    before_tool_callback=before_tool_callback,
    after_tool_callback=after_tool_callback,
)
```

## Accessing State in Callbacks

```python
def rate_limit_callback(
    callback_context: CallbackContext, llm_request: LlmRequest
) -> Optional[LlmResponse]:
    count = callback_context.state.get("call_count", 0)
    callback_context.state["call_count"] = count + 1
    if count >= 10:
        from google.adk.models import LlmResponse
        from google.genai import types
        return LlmResponse(
            content=types.Content(
                parts=[types.Part(text="Rate limit reached. Please wait.")]
            )
        )
    return None
```

## Common Patterns

### Guardrail / Content Filter
```python
def content_filter(
    callback_context: CallbackContext, llm_request: LlmRequest
) -> Optional[LlmResponse]:
    last_user_msg = ""
    for content in reversed(llm_request.contents or []):
        if content.role == "user":
            last_user_msg = "".join(p.text for p in content.parts if p.text)
            break
    
    blocked_terms = ["forbidden_topic", "restricted_content"]
    if any(term in last_user_msg.lower() for term in blocked_terms):
        from google.adk.models import LlmResponse
        from google.genai import types
        return LlmResponse(
            content=types.Content(
                parts=[types.Part(text="I can't help with that topic.")]
            )
        )
    return None
```

### Tool Audit Log
```python
import datetime

def audit_tool(tool: BaseTool, args: dict, callback_context: CallbackContext) -> Optional[dict]:
    log_entry = {
        "timestamp": datetime.datetime.utcnow().isoformat(),
        "tool": tool.name,
        "args": args,
        "user": callback_context.state.get("user_id", "unknown"),
    }
    # Write to your audit system
    print(f"AUDIT: {log_entry}")
    return None  # still execute the tool
```

### Cache Tool Results
```python
def cached_tool(tool: BaseTool, args: dict, callback_context: CallbackContext) -> Optional[dict]:
    cache_key = f"cache:{tool.name}:{str(sorted(args.items()))}"
    cached = callback_context.state.get(cache_key)
    if cached:
        print(f"Cache hit for {tool.name}")
        return cached
    return None  # cache miss — call the real tool

def store_cache(tool: BaseTool, args: dict, callback_context: CallbackContext, result: dict) -> Optional[dict]:
    cache_key = f"cache:{tool.name}:{str(sorted(args.items()))}"
    callback_context.state[cache_key] = result
    return result
```

## CallbackContext Properties

| Property | Type | Description |
|---|---|---|
| `callback_context.state` | `dict-like` | Session state (read/write) |
| `callback_context.invocation_id` | `str` | Unique ID for current invocation |
| `callback_context.agent_name` | `str` | Name of the current agent |
| `callback_context.artifacts` | `ArtifactService` | Access to ADK artifacts |