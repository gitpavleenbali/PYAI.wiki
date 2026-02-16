# 🚀 Quick Start

Get PYAI running in 5 minutes.

---

## Installation

```bash
# Basic installation
pip install pyagent

# With OpenAI support
pip install pyagent[openai]

# With Azure OpenAI + Azure AD
pip install pyagent[azure]

# Everything
pip install pyagent[all]
```

---

## Configuration

### Option 1: OpenAI

```bash
export OPENAI_API_KEY=sk-your-api-key
```

### Option 2: Azure OpenAI (Recommended for Enterprise)

```bash
export AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
export AZURE_OPENAI_DEPLOYMENT=gpt-4o-mini
# No API key needed - uses Azure AD via az login
```

---

## Your First Line of AI

```python
from pyagent import ask

answer = ask("What is the capital of France?")
print(answer)  # Paris
```

That's it. One line. No configuration classes. No chains. No boilerplate.

---

## Execution Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
sequenceDiagram
    participant User
    participant PYAI
    participant LLM
    
    User->>PYAI: ask("question")
    PYAI->>PYAI: Auto-detect provider
    PYAI->>PYAI: Build prompt
    PYAI->>LLM: API call
    LLM-->>PYAI: Response
    PYAI-->>User: Answer string
```

---

## More Examples

### Research a Topic

```python
from pyagent import research

result = research("AI trends in 2026")
print(result.summary)
print(result.key_points)
```

### Summarize a Document

```python
from pyagent import summarize

summary = summarize("./report.pdf")
# Or summarize a URL
summary = summarize("https://example.com/article")
```

### RAG in 2 Lines

```python
from pyagent import rag

docs = rag.index("./documents/")
answer = docs.ask("What is the main conclusion?")
```

### Create an Agent

```python
from pyagent import Agent, Runner

agent = Agent(
    name="Helper",
    instructions="You are a helpful assistant."
)

result = Runner.run_sync(agent, "Tell me a joke")
print(result.final_output)
```

---

## Next Steps

- [[Installation]] — Detailed installation options
- [[Configuration]] — All configuration options
- [[Easy-Module]] — All one-liner APIs
- [[Core-Module]] — Agent framework details

---

## Architecture Context

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph QuickStart["You Are Here"]
        QS["Quick Start"]
    end
    
    subgraph Next["Next Steps"]
        N1["Easy Module"]
        N2["Core Module"]
        N3["Workflows"]
    end
    
    QS --> N1
    QS --> N2
    N1 --> N3
    N2 --> N3
```

➡️ [[Home]] | [[Installation]] | [[Easy-Module]]
