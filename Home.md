# 🧠 PYAI — Intelligence Engine

<p align="center">
  <img src="https://img.shields.io/badge/PYAI-Intelligence%20Engine-blueviolet?style=for-the-badge&logo=python&logoColor=white" alt="PYAI"/>
</p>

<p align="center">
  <strong>The Three-Dimensional Intelligence Engine for Software Factories</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pypi-v0.4.0-blue" alt="PyPI"/>
  <img src="https://img.shields.io/badge/python-3.10+-green" alt="Python"/>
  <img src="https://img.shields.io/badge/tests-671%20passing-brightgreen" alt="Tests"/>
  <img src="https://img.shields.io/badge/modules-25+-orange" alt="Modules"/>
  <img src="https://img.shields.io/badge/classes-150+-red" alt="Classes"/>
</p>

---

## What is PYAI?

**PYAI is not another AI library — it's an Intelligence Engine.**

While other frameworks help you *call* AI models, PYAI embeds intelligence *into* your software architecture. It's the foundation for building **Software Factories** — systems that don't just use AI, but think, adapt, and create.

> *"The best code is the code you never had to write. The best software is the software that writes itself."*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph Traditional["Traditional AI Libraries"]
        A["Your Code"] -->|calls| B["AI API"]
        B -->|returns| A
    end
    
    subgraph PYAI["PYAI Intelligence Engine"]
        C["Application"] <-->|embedded| D["🧠 PYAI"]
        D <-->|orchestrates| E["Agents"]
        D <-->|manages| F["Memory"]
        D <-->|executes| G["Workflows"]
    end
```

---

## 📐 Architecture Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Application["YOUR APPLICATION"]
        APP["🖥️ App Layer"]
    end
    
    subgraph SDK["PYAI SDK - src/pyagent/"]
        subgraph Easy["🚀 easy/"]
            E1["ask • research • summarize"]
            E2["rag • generate • translate"]
            E3["fetch • analyze • code"]
            E4["handoff • guardrails • trace"]
        end
        
        subgraph Core["🧠 core/"]
            C1["Agent"]
            C2["LLMProvider"]
            C3["Memory"]
        end
        
        subgraph Runner["⚡ runner/"]
            R1["Runner"]
            R2["StreamingRunner"]
        end
        
        subgraph Blueprint["🔗 blueprint/"]
            B1["Workflow"]
            B2["Patterns"]
        end
        
        subgraph Skills["🛠️ skills/"]
            S1["@tool decorator"]
            S2["SkillRegistry"]
        end
        
        subgraph Kernel["🔌 kernel/"]
            K1["Kernel"]
            K2["ServiceRegistry"]
        end
    end
    
    subgraph Providers["LLM PROVIDERS"]
        P1["Azure OpenAI"]
        P2["OpenAI"]
        P3["Anthropic"]
        P4["Ollama"]
    end
    
    Application --> SDK
    SDK --> Providers
```

---

## 🔺 The Three Dimensions

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph D3["🏭 DIMENSION 3: CREATION"]
        C1["Self-generating Systems"]
        C2["Code Synthesis"]
        C3["Autonomous Development"]
    end
    
    subgraph D2["🔗 DIMENSION 2: ORCHESTRATION"]
        O1["Agent Coordination"]
        O2["Workflow Automation"]
        O3["Knowledge Synthesis"]
    end
    
    subgraph D1["🧠 DIMENSION 1: COGNITION"]
        K1["ask • research"]
        K2["summarize • analyze"]
        K3["extract • generate"]
    end
    
    D1 --> D2 --> D3
```

| Dimension | Purpose | Key Components |
|-----------|---------|----------------|
| **Cognition** | Single AI operations | `ask()`, `research()`, `summarize()`, `extract()` |
| **Orchestration** | Multi-agent coordination | `Agent`, `Workflow`, `Handoff`, `Patterns` |
| **Creation** | Self-generating systems | `code.write()`, Software Factories |

➡️ [[Three-Dimensions]]

---

## 📚 Documentation

### 🚀 Getting Started
- [[Quick-Start]] — 5-minute setup guide
- [[Installation]] — Install options & extras
- [[Configuration]] — Environment setup

### 💡 Core Concepts
- [[Three-Dimensions]] — COGNITION → ORCHESTRATION → CREATION
- [[Software-Factories]] — Self-generating software
- [[Design-Philosophy]] — Intelligence as Infrastructure

### 📦 Module Reference
| Module | Description |
|--------|-------------|
| [[Easy-Module]] | One-liner APIs (15+ functions) |
| [[Core-Module]] | Agent, Memory, LLM providers |
| [[Runner-Module]] | Execution engine |
| [[Blueprint-Module]] | Workflows and patterns |
| [[Skills-Module]] | Tools and skills |
| [[Kernel-Module]] | Service registry |
| [[Sessions-Module]] | SQLite/Redis persistence |
| [[Evaluation-Module]] | Testing framework |
| [[Voice-Module]] | Real-time voice |
| [[Multimodal-Module]] | Image, audio, video |
| [[VectorDB-Module]] | Vector databases |
| [[OpenAPI-Module]] | OpenAPI tools |
| [[Plugins-Module]] | Plugin architecture |
| [[A2A-Module]] | Agent-to-Agent protocol |

### 🏢 Enterprise
- [[Azure-AD-Auth]] — Enterprise authentication
- [[Guardrails]] — Safety & validation
- [[Tracing]] — Observability

---

## 🚀 Quick Example

```python
# Dimension 1: Cognition
from pyagent import ask
answer = ask("What is quantum computing?")

# Dimension 2: Orchestration
from pyagent import Agent, Runner
agent = Agent(name="Assistant", instructions="Be helpful")
result = Runner.run_sync(agent, "Hello!")

# Dimension 3: Creation
from pyagent import code
api_code = code.write("REST API with user auth")
```

---

## 📊 Comparison

| Feature | PYAI | OpenAI Agents | LangChain |
|---------|:----:|:-------------:|:---------:|
| One-liner APIs | ✅ | ❌ | ❌ |
| Multi-provider | ✅ | ❌ | ✅ |
| Azure AD Auth | ✅ | ❌ | ❌ |
| Sessions | ✅ | ✅ | ✅ |
| Evaluation | ✅ | ❌ | ❌ |
| Voice | ✅ | ✅ | ❌ |
| MCP Protocol | ✅ | ❌ | ❌ |

---

<p align="center">
  <strong>25+ Modules • 150+ Classes • 671 Tests</strong>
</p>
