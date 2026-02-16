# ⚙️ Configuration

Environment variables and configuration options for PYAI.

---

## Provider Configuration

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Config["Configuration Flow"]
        E["Environment Variables"] --> A["Auto-Detection"]
        A --> P["Provider Selection"]
        P --> O["OpenAI"]
        P --> AZ["Azure OpenAI"]
        P --> AN["Anthropic"]
        P --> OL["Ollama"]
    end
```

---

## Environment Variables

### OpenAI

```bash
export OPENAI_API_KEY=sk-your-api-key
export OPENAI_MODEL=gpt-4          # Optional, default: gpt-4o-mini
export OPENAI_ORG_ID=org-xxx       # Optional
```

### Azure OpenAI (Recommended for Enterprise)

```bash
# Required
export AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
export AZURE_OPENAI_DEPLOYMENT=gpt-4o-mini

# Authentication (pick one)
# Option 1: Azure AD (recommended - no API key!)
# Just use az login, DefaultAzureCredential handles the rest

# Option 2: API Key
export AZURE_OPENAI_API_KEY=your-api-key
```

### Anthropic

```bash
export ANTHROPIC_API_KEY=sk-ant-your-key
export ANTHROPIC_MODEL=claude-3-opus-20240229  # Optional
```

### Ollama (Local)

```bash
export OLLAMA_HOST=http://localhost:11434
export OLLAMA_MODEL=llama2
```

---

## Auto-Detection Priority

PYAI automatically detects the provider based on available environment variables:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Priority["Detection Priority"]
        C1{"AZURE_OPENAI_ENDPOINT?"}
        C2{"OPENAI_API_KEY?"}
        C3{"ANTHROPIC_API_KEY?"}
        C4{"OLLAMA_HOST?"}
        
        C1 -->|Yes| AZ["Use Azure OpenAI"]
        C1 -->|No| C2
        C2 -->|Yes| OAI["Use OpenAI"]
        C2 -->|No| C3
        C3 -->|Yes| AN["Use Anthropic"]
        C3 -->|No| C4
        C4 -->|Yes| OL["Use Ollama"]
        C4 -->|No| ERR["Error: No provider"]
    end
```

---

## YAML Configuration

For complex setups, use YAML configuration:

```yaml
# pyagent.yaml
version: "1.0"

providers:
  default: azure
  
  azure:
    endpoint: ${AZURE_OPENAI_ENDPOINT}
    deployment: gpt-4o-mini
    auth: azure_ad  # or api_key
    
  openai:
    api_key: ${OPENAI_API_KEY}
    model: gpt-4

agents:
  assistant:
    name: "Assistant"
    instructions: "You are a helpful assistant."
    provider: azure
    
  researcher:
    name: "Researcher"
    instructions: "You find and analyze information."
    provider: openai
    skills:
      - web_search
      - summarize

memory:
  type: redis
  url: redis://localhost:6379
  
sessions:
  type: sqlite
  path: ./sessions.db
```

### Load Configuration

```python
from pyagent.config import load_config

config = load_config("pyagent.yaml")
agent = config.get_agent("assistant")
```

---

## Programmatic Configuration

```python
from pyagent.core.llm import OpenAIProvider
from pyagent import Agent

# Explicit provider configuration
provider = OpenAIProvider(
    api_key="sk-...",
    model="gpt-4",
    temperature=0.7,
    max_tokens=1000,
    timeout=30.0
)

agent = Agent(
    name="MyAgent",
    instructions="...",
    llm=provider
)
```

---

## Configuration Options

### LLM Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | str | varies | Model identifier |
| `temperature` | float | 0.7 | Randomness (0-2) |
| `max_tokens` | int | 1000 | Max response length |
| `timeout` | float | 30.0 | Request timeout |
| `retry_count` | int | 3 | Retry attempts |

### Agent Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | str | "Agent" | Agent name |
| `instructions` | str | None | System prompt |
| `max_iterations` | int | 10 | Max reasoning loops |
| `enable_memory` | bool | True | Use memory |
| `verbose` | bool | False | Debug output |

---

## .env File Support

Create a `.env` file in your project root:

```env
# .env
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=gpt-4o-mini

# Optional
LOG_LEVEL=INFO
CACHE_TTL=3600
```

Load with:

```python
from dotenv import load_dotenv
load_dotenv()

from pyagent import ask
answer = ask("Hello!")
```

---

## Configuration Hierarchy

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Hierarchy["Configuration Hierarchy"]
        P1["1. Programmatic"] --> P2["2. Environment Variables"]
        P2 --> P3["3. YAML Config"]
        P3 --> P4["4. Defaults"]
    end
```

Higher priority overrides lower.

---

➡️ [[Azure-AD-Auth]] | [[Installation]] | [[Home]]
