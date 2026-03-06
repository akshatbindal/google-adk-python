# ADK Python — Custom Agents (BaseAgent) Reference

## When to Use Custom Agents

Use `BaseAgent` subclasses when you need:
- Non-LLM logic (rule-based, deterministic)
- Integration with external systems
- Custom orchestration that doesn't fit Sequential/Parallel/Loop

## Minimal Custom Agent

```python
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event, EventActions
from google.genai import types
from typing import AsyncGenerator

class MyCustomAgent(BaseAgent):
    """A simple custom agent that always responds with a fixed message."""
    
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # Yield one or more events
        yield Event(
            author=self.name,
            content=types.Content(
                role="model",
                parts=[types.Part(text="Custom agent response here.")]
            )
        )

# Instantiate
my_agent = MyCustomAgent(name="my_custom_agent", description="Does custom things.")
```

## Custom Agent with State Access

```python
class StatefulAgent(BaseAgent):
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # Read from state
        user_name = ctx.session.state.get("user_name", "stranger")
        
        # Write to state
        ctx.session.state["visited_count"] = ctx.session.state.get("visited_count", 0) + 1
        
        yield Event(
            author=self.name,
            content=types.Content(
                role="model",
                parts=[types.Part(text=f"Hello {user_name}! Visit #{ctx.session.state['visited_count']}")]
            )
        )
```

## Custom Agent with Sub-Agents

```python
from google.adk.agents import BaseAgent, LlmAgent, SequentialAgent

class SmartRouter(BaseAgent):
    """Routes to different agents based on content."""

    def __init__(self, name: str, fast_agent: BaseAgent, slow_agent: BaseAgent):
        super().__init__(name=name, sub_agents=[fast_agent, slow_agent])
        self.fast_agent = fast_agent
        self.slow_agent = slow_agent

    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # Decide which sub-agent to run
        query = ctx.session.events[-1].content.parts[0].text if ctx.session.events else ""
        
        if len(query) < 50:  # Short query → fast agent
            target = self.fast_agent
        else:
            target = self.slow_agent
        
        # Delegate to sub-agent
        async for event in target.run_async(ctx):
            yield event
```

## Escalation Pattern (for LoopAgent)

```python
class ConditionalEscalate(BaseAgent):
    """Checks a condition and escalates to stop a loop."""
    
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        is_done = ctx.session.state.get("task_complete", False)
        
        # Escalate=True tells LoopAgent to stop iterating
        yield Event(
            author=self.name,
            actions=EventActions(escalate=is_done)
        )
        # Optionally emit a status message too
        if is_done:
            yield Event(
                author=self.name,
                content=types.Content(
                    role="model",
                    parts=[types.Part(text="Task complete. Stopping loop.")]
                )
            )
```

## Pydantic Fields in Custom Agents

```python
from pydantic import Field

class ConfigurableAgent(BaseAgent):
    # Declare extra fields with Pydantic
    threshold: float = Field(default=0.5, description="Decision threshold")
    prefix: str = Field(default="Result:", description="Response prefix")
    
    model_config = {"arbitrary_types_allowed": True}  # needed if using non-pydantic fields
    
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        score = ctx.session.state.get("score", 0.0)
        message = f"{self.prefix} {'Pass' if score >= self.threshold else 'Fail'} (score={score})"
        yield Event(
            author=self.name,
            content=types.Content(role="model", parts=[types.Part(text=message)])
        )

agent = ConfigurableAgent(name="scorer", threshold=0.7, prefix="Evaluation:")
```

## Event Structure

```python
from google.adk.events import Event, EventActions

Event(
    author="agent_name",           # Required: who emitted this
    content=types.Content(...),    # Optional: the message content
    actions=EventActions(
        escalate=False,            # True = stop LoopAgent
        transfer_to_agent=None,    # Transfer control to named agent
        state_delta={},            # State changes to apply
        artifact_delta={},         # Artifact changes
    ),
    id="optional_unique_id",       # Auto-generated if not set
)
```