# 🔺 The Three Dimensions

PYAI operates across **three dimensions of intelligence**, each building upon the last. This paradigm guides everything from API design to system architecture.

---

## Visual Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph D3["🏭 DIMENSION 3: CREATION"]
        direction LR
        C1["Self-generating<br/>Systems"]
        C2["Code Synthesis<br/>Engines"]
        C3["Autonomous<br/>Development"]
    end
    
    subgraph D2["🔗 DIMENSION 2: ORCHESTRATION"]
        direction LR
        O1["Agent<br/>Coordination"]
        O2["Workflow<br/>Automation"]
        O3["Knowledge<br/>Synthesis"]
    end
    
    subgraph D1["🧠 DIMENSION 1: COGNITION"]
        direction LR
        K1["ask<br/>research"]
        K2["summarize<br/>analyze"]
        K3["extract<br/>generate"]
    end
    
    D1 -->|"builds"| D2
    D2 -->|"enables"| D3
```

---

## 🧠 Dimension 1: Cognition

**The Foundation** — Single-purpose AI operations that just work.

### Philosophy
Every complex system is built from simple primitives. Dimension 1 provides atomic AI operations that can be composed into anything.

### Core Functions

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph Cognition["Dimension 1: Cognition"]
        A["ask()"] --> Q["Question Answering"]
        B["research()"] --> R["Deep Research"]
        C["summarize()"] --> S["Summarization"]
        D["extract()"] --> E["Data Extraction"]
        F["generate()"] --> G["Content Generation"]
        H["translate()"] --> T["Translation"]
        I["analyze()"] --> AN["Analysis"]
    end
```

### Code Examples

```python
from pyagent import ask, research, summarize, extract, generate, translate

# Universal question answering
answer = ask("Explain quantum entanglement in simple terms")

# Deep topic research
result = research("machine learning trends 2026")
print(result.summary)
print(result.key_points)
print(result.insights)

# Summarize anything
summary = summarize("./report.pdf")
summary = summarize("https://example.com/article")
summary = summarize(long_text_string)

# Extract structured data
data = extract(
    text,
    fields=["company_name", "revenue", "employees"]
)

# Generate content
blog_post = generate("blog post about Python async", type="article")
code = generate("fibonacci function", type="code")

# Translation
spanish = translate("Hello, how are you?", to="spanish")
```

### Key Characteristics
| Characteristic | Description |
|----------------|-------------|
| **One-liner** | Every operation is a single function call |
| **Zero config** | Sensible defaults, no setup required |
| **Type-safe** | Full type hints and autocompletion |
| **Composable** | Output of one can feed another |

---

## 🔗 Dimension 2: Orchestration

**Coordinated Intelligence** — Multiple agents working in harmony.

### Philosophy
Real-world tasks require coordination. Dimension 2 enables multiple specialized agents to collaborate, hand off work, and synthesize results.

### Components

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Orchestration["Dimension 2: Orchestration"]
        subgraph Agents["Agents"]
            A1["Agent"]
            A2["Instructions"]
            A3["Skills/Tools"]
            A4["Memory"]
        end
        
        subgraph Execution["Execution"]
            R1["Runner"]
            R2["RunConfig"]
            R3["RunResult"]
        end
        
        subgraph Workflows["Workflows"]
            W1["Workflow"]
            W2["Step"]
            W3["Patterns"]
        end
        
        Agents --> Execution
        Execution --> Workflows
    end
```

### Code Examples

```python
from pyagent import Agent, Runner
from pyagent.blueprint import Workflow, Step
from pyagent.skills import tool

# Define a tool
@tool(description="Get current weather")
async def get_weather(city: str) -> str:
    return f"Weather in {city}: Sunny, 72°F"

# Create specialized agents
researcher = Agent(
    name="Researcher",
    instructions="You find and analyze information.",
    tools=[get_weather]
)

writer = Agent(
    name="Writer",
    instructions="You write compelling content based on research."
)

editor = Agent(
    name="Editor",
    instructions="You polish and improve written content."
)

# Execute single agent
result = Runner.run_sync(researcher, "What's the weather in Tokyo?")

# Create multi-agent workflow
workflow = (Workflow("ContentPipeline")
    .add_step(Step("research", researcher))
    .add_step(Step("write", writer))
    .add_step(Step("edit", editor))
    .build())

# Orchestration patterns
from pyagent.blueprint import ChainPattern, RouterPattern, SupervisorPattern

# Chain: Sequential processing
chain = ChainPattern([researcher, writer, editor])

# Router: Intelligent routing
router = RouterPattern()
router.add_route("weather", researcher, keywords=["weather", "temperature"])
router.add_route("writing", writer, keywords=["write", "content"])

# Supervisor: Manager-worker pattern
supervisor = SupervisorPattern(
    manager=Agent(name="Manager", instructions="Coordinate tasks"),
    workers=[researcher, writer, editor]
)
```

### Orchestration Patterns

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph Chain["Chain Pattern"]
        CA1["Agent 1"] --> CA2["Agent 2"] --> CA3["Agent 3"]
    end
    
    subgraph Router["Router Pattern"]
        RR["Router"] --> RA1["Agent A"]
        RR --> RA2["Agent B"]
        RR --> RA3["Agent C"]
    end
    
    subgraph Supervisor["Supervisor Pattern"]
        SUP["Manager"] --> SW1["Worker 1"]
        SUP --> SW2["Worker 2"]
        SUP --> SW3["Worker 3"]
    end
```

---

## 🏭 Dimension 3: Creation

**Self-Generating Systems** — The Software Factory.

### Philosophy
The ultimate goal: systems that create systems. Dimension 3 represents AI that doesn't just assist development—it performs development.

### Vision

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph Traditional["Traditional Development"]
        T1["Describe"] --> T2["Code"] --> T3["Test"] --> T4["Debug"]
        T4 -->|"repeat"| T2
    end
    
    subgraph Factory["Software Factory"]
        F1["Describe"] --> F2["Generate"] --> F3["Validate"] --> F4["Deploy"]
    end
```

### Code Examples

```python
from pyagent import code

# Write code from description
api_code = code.write("REST API for user management with JWT authentication")

# Review existing code
review = code.review(my_existing_code)
print(review.issues)
print(review.suggestions)

# Debug an error
fix = code.debug("""
TypeError: 'NoneType' object is not subscriptable
At line 42: data['key']
""")

# Refactor code
improved = code.refactor(
    old_code,
    goal="Convert to async architecture"
)

# Generate tests
tests = code.test(my_function)
```

### The Software Factory Model

| Aspect | Traditional | Software Factory |
|--------|-------------|------------------|
| **Input** | Code | Natural Language |
| **Process** | Manual Coding | AI Generation |
| **Testing** | Manual | Auto-generated |
| **Debugging** | Line by line | Self-healing |
| **Documentation** | Afterthought | Integrated |
| **Iteration** | Hours/Days | Seconds/Minutes |

---

## Dimension Interaction

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph D1["Dimension 1: Cognition"]
        ASK["ask()"]
        RES["research()"]
        SUM["summarize()"]
    end
    
    subgraph D2["Dimension 2: Orchestration"]
        AGT["Agents"]
        WRK["Workflows"]
        PAT["Patterns"]
    end
    
    subgraph D3["Dimension 3: Creation"]
        GEN["code.write()"]
        REV["code.review()"]
        FAC["Software Factory"]
    end
    
    D1 -->|"powers"| AGT
    AGT -->|"coordinate via"| WRK
    WRK -->|"enable"| GEN
    
    ASK -.->|"used by"| AGT
    RES -.->|"feeds"| WRK
    SUM -.->|"supports"| REV
```

---

## Summary

| Dimension | Focus | Primary Use |
|-----------|-------|-------------|
| **1: Cognition** | Individual operations | Quick AI tasks |
| **2: Orchestration** | Agent coordination | Complex workflows |
| **3: Creation** | System generation | Software Factories |

---

➡️ [[Software-Factories]] | [[Easy-Module]] | [[Blueprint-Module]]
