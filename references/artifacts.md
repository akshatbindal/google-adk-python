# ADK Python — Artifacts Reference

## What are Artifacts?

Artifacts are binary or text blobs (files) associated with a session or user.  
They persist beyond the conversation turn and can be shared between agents.

Examples: uploaded PDFs, generated images, CSVs, audio files.

## Working with Artifacts in Tools

```python
from google.adk.tools import ToolContext
from google.genai import types

def save_report(content: str, filename: str, tool_context: ToolContext) -> dict:
    """Saves a report as an artifact."""
    artifact = types.Part(
        inline_data=types.Blob(
            data=content.encode("utf-8"),
            mime_type="text/plain",
        )
    )
    version = tool_context.save_artifact(filename=filename, artifact=artifact)
    return {"status": "success", "filename": filename, "version": version}


def load_report(filename: str, tool_context: ToolContext) -> dict:
    """Loads a previously saved artifact."""
    artifact = tool_context.load_artifact(filename=filename)
    if artifact is None:
        return {"status": "error", "error_message": f"Artifact '{filename}' not found"}
    content = artifact.inline_data.data.decode("utf-8")
    return {"status": "success", "content": content}
```

## Artifact in Instructions (Text Artifacts)

For text artifacts, you can reference them directly in instructions:
```python
agent = Agent(
    instruction="Summarize the document: {artifact.report.txt}",
    ...
)
# This injects the text content of the 'report.txt' artifact into the instruction
```

## Setting Up ArtifactService

```python
from google.adk.artifacts import InMemoryArtifactService  # dev only
from google.adk.runners import Runner

artifact_service = InMemoryArtifactService()
runner = Runner(
    agent=root_agent,
    app_name="my_app",
    session_service=session_service,
    artifact_service=artifact_service,  # Add artifact service
)
```

For production use `GcsArtifactService`:
```python
from google.adk.artifacts import GcsArtifactService

artifact_service = GcsArtifactService(bucket_name="my-artifacts-bucket")
```

## Versioning

Every `save_artifact` call creates a new version. Load a specific version:
```python
artifact = tool_context.load_artifact(filename="report.txt", version=2)
```

Load latest (default):
```python
artifact = tool_context.load_artifact(filename="report.txt")  # version=None → latest
```

## Mime Types

Common mime types for artifacts:
```python
"text/plain"           # plain text
"application/json"     # JSON
"application/pdf"      # PDF files
"image/png"            # PNG images
"image/jpeg"           # JPEG images
"audio/wav"            # Audio
"text/csv"             # CSV files
```

## Artifact Scope

- **Session artifacts**: Accessible within the current session only
- **User artifacts**: Accessible across all sessions for a user (prefix: `user:`)

```python
# User-scoped artifact (persists across sessions)
tool_context.save_artifact(filename="user:preferences.json", artifact=pref_artifact)
pref = tool_context.load_artifact(filename="user:preferences.json")
```