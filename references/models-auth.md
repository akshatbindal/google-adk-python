# ADK Python — Models & Authentication Reference

## Gemini Models (Google AI Studio)

```bash
# .env
GOOGLE_API_KEY="your_key_here"
```

```python
from google.adk.agents import Agent

# Common model strings
agent = Agent(model="gemini-2.5-flash", ...)    # Fast, efficient (recommended default)
agent = Agent(model="gemini-2.5-pro", ...)      # Highest capability
agent = Agent(model="gemini-2.0-flash", ...)    # Balanced
agent = Agent(model="gemini-1.5-pro", ...)      # Older, context-heavy tasks
```

## Gemini via Vertex AI

```bash
# .env
GOOGLE_CLOUD_PROJECT="my-project-id"
GOOGLE_CLOUD_LOCATION="us-central1"
GOOGLE_GENAI_USE_VERTEXAI="true"
```

```python
agent = Agent(model="gemini-2.5-flash", ...)  # Same string, Vertex AI handles routing
```

Authenticate:
```bash
gcloud auth application-default login
```

## Anthropic Claude via Vertex AI

```bash
pip install google-adk[anthropic]

# .env for direct Anthropic API:
ANTHROPIC_API_KEY="your_key_here"
```

```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(
    model=LiteLlm(model="anthropic/claude-sonnet-4-6"),
    name="claude_agent",
    ...
)
```

Via Vertex AI (model garden):
```python
agent = Agent(
    model=LiteLlm(model="vertex_ai/claude-sonnet-4-6@20241022"),
    name="claude_vertex_agent",
    ...
)
# Requires GOOGLE_CLOUD_PROJECT and GOOGLE_CLOUD_LOCATION
```

## OpenAI via LiteLLM

```bash
pip install google-adk[litellm]

# .env
OPENAI_API_KEY="your_key_here"
```

```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(model=LiteLlm(model="openai/gpt-4o"), name="gpt_agent", ...)
agent = Agent(model=LiteLlm(model="openai/gpt-4o-mini"), name="gpt_mini_agent", ...)
```

## Ollama (Local Models)

```bash
# Install and run Ollama
brew install ollama    # macOS
ollama pull llama3     # Download model
ollama serve           # Start server at http://localhost:11434
```

```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(
    model=LiteLlm(model="ollama/llama3"),
    name="local_agent",
    ...
)
# Point to custom Ollama URL:
agent = Agent(
    model=LiteLlm(
        model="ollama/llama3",
        api_base="http://my-ollama-server:11434"
    ),
    ...
)
```

## LiteLLM (Any Provider)

LiteLLM supports 100+ providers. Pattern: `provider/model-name`

```python
from google.adk.models.lite_llm import LiteLlm

# Mistral
agent = Agent(model=LiteLlm(model="mistral/mistral-large-latest"), ...)

# Cohere
agent = Agent(model=LiteLlm(model="cohere/command-r-plus"), ...)

# Azure OpenAI
agent = Agent(
    model=LiteLlm(
        model="azure/gpt-4o",
        api_base="https://your-resource.openai.azure.com",
        api_key="your_azure_key",
        api_version="2024-02-15-preview",
    ),
    ...
)
```

## Apigee AI Gateway

For enterprise routing through Apigee:
```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(
    model=LiteLlm(
        model="openai/gpt-4o",
        api_base="https://your-apigee-gateway.apigee.net/v1/openai",
        api_key="your_apigee_key",
    ),
    ...
)
```

## Vertex AI Hosted Third-Party Models

```python
from google.adk.models.lite_llm import LiteLlm

# Models available in Vertex AI Model Garden
agent = Agent(
    model=LiteLlm(model="vertex_ai/meta/llama-3.1-405b-instruct-maas"),
    ...
)
```

## vLLM (Self-hosted)

```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(
    model=LiteLlm(
        model="openai/meta-llama/Meta-Llama-3.1-8B-Instruct",
        api_base="http://localhost:8000/v1",
        api_key="not-needed",  # vLLM usually doesn't require a key locally
    ),
    ...
)
```

## Multi-Model Agent System

Different agents can use different models:
```python
fast = Agent(model="gemini-2.0-flash", name="Router", ...)
powerful = Agent(model="gemini-2.5-pro", name="Reasoner", ...)
local = Agent(model=LiteLlm(model="ollama/llama3"), name="Classifier", ...)

root = Agent(
    model="gemini-2.5-flash",
    name="Orchestrator",
    sub_agents=[fast, powerful, local],
    ...
)
```