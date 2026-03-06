# ADK Python — Agent Evaluation Reference

## Overview

ADK provides built-in evaluation tools to assess agent quality systematically.

## Evaluation Criteria

- **Trajectory evaluation**: Was the correct sequence of tools called?
- **Response evaluation**: Was the final response correct/appropriate?
- **Safety evaluation**: Did the agent avoid harmful outputs?

## Eval File Structure

Create test cases as JSON or YAML files:

```json
// evals/test_weather.json
[
  {
    "query": "What's the weather in New York?",
    "expected_tool_use": [
      {"tool_name": "get_weather", "tool_input": {"city": "New York"}}
    ],
    "reference": "The weather in New York is sunny and 22°C."
  },
  {
    "query": "Tell me the weather in Tokyo and London.",
    "expected_tool_use": [
      {"tool_name": "get_weather", "tool_input": {"city": "Tokyo"}},
      {"tool_name": "get_weather", "tool_input": {"city": "London"}}
    ]
  }
]
```

## Running Evaluations

```bash
# Run all evals in a directory
adk eval my_agent evals/

# Run a specific eval file
adk eval my_agent evals/test_weather.json

# With a specific session file
adk eval my_agent evals/ --session_path evals/sessions/
```

## Programmatic Evaluation

```python
from google.adk.evaluation import AgentEvaluator

# Evaluate against test cases
evaluator = AgentEvaluator(
    agent=root_agent,
    test_file="evals/test_cases.json",
)
results = evaluator.evaluate()
print(f"Passed: {results.passed}/{results.total}")
```

## User Simulation Testing

```python
# Simulate multi-turn conversations
test_cases = [
    {
        "conversation": [
            {"role": "user", "content": "Book a flight to Paris"},
            {"role": "user", "content": "Make it for next Friday"},
            {"role": "user", "content": "For 2 passengers"},
        ],
        "expected_final_tool": "book_flight",
    }
]
```

## Unit Testing Pattern (pytest)

```python
import asyncio
import pytest
from google.adk.agents import Agent
from google.adk.runners import InMemoryRunner
from google.adk.sessions import InMemorySessionService
from google.genai import types

@pytest.fixture
def runner():
    agent = Agent(
        model="gemini-2.5-flash",
        name="test_agent",
        instruction="You are a helpful assistant.",
        tools=[my_tool],
    )
    return InMemoryRunner(agent=agent)

@pytest.mark.asyncio
async def test_basic_response(runner):
    session_service = runner.session_service
    session = await session_service.create_session(
        app_name=runner.app_name, user_id="test_user"
    )
    
    content = types.Content(role="user", parts=[types.Part(text="Hello")])
    
    final_response = None
    async for event in runner.run_async(
        user_id=session.user_id,
        session_id=session.id,
        new_message=content,
    ):
        if event.is_final_response():
            final_response = event.content.parts[0].text
    
    assert final_response is not None
    assert len(final_response) > 0

@pytest.mark.asyncio
async def test_tool_called(runner):
    session_service = runner.session_service
    session = await session_service.create_session(
        app_name=runner.app_name, user_id="test_user_2"
    )
    
    content = types.Content(role="user", parts=[types.Part(text="Get weather for NYC")])
    
    tool_calls = []
    async for event in runner.run_async(
        user_id=session.user_id,
        session_id=session.id,
        new_message=content,
    ):
        if event.content:
            for part in event.content.parts:
                if hasattr(part, "function_call") and part.function_call:
                    tool_calls.append(part.function_call.name)
    
    assert "get_weather" in tool_calls
```

## Mocking Tools for Tests

```python
def mock_weather_tool(city: str) -> dict:
    """Mock weather that always returns sunny."""
    return {"status": "success", "report": f"Always sunny in {city}, 25°C"}

test_agent = Agent(
    model="gemini-2.5-flash",
    name="test_agent",
    tools=[mock_weather_tool],  # Use mock in tests
    instruction="...",
)
```