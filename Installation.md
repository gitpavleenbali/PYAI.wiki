# 📦 Installation

Complete installation guide for PYAI.

---

## Quick Install

```bash
pip install pyagent
```

---

## Installation Options

### Basic (Minimal)
```bash
pip install pyagent
```
Includes core functionality without optional dependencies.

### With OpenAI
```bash
pip install pyagent[openai]
```
Includes OpenAI SDK for GPT models.

### With Azure OpenAI
```bash
pip install pyagent[azure]
```
Includes Azure SDK with Azure AD authentication support.

### With Anthropic
```bash
pip install pyagent[anthropic]
```
Includes Anthropic SDK for Claude models.

### With All Providers
```bash
pip install pyagent[all-providers]
```
Includes all LLM provider SDKs.

### Full Installation
```bash
pip install pyagent[all]
```
Includes everything: all providers, vector databases, voice, multimodal.

---

## Extra Packages

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Extras["Installation Extras"]
        B["pyagent"] --> O["[openai]"]
        B --> AZ["[azure]"]
        B --> AN["[anthropic]"]
        B --> OL["[ollama]"]
        B --> VD["[vectordb]"]
        B --> VO["[voice]"]
        B --> MM["[multimodal]"]
        B --> AL["[all]"]
    end
```

| Extra | Description |
|-------|-------------|
| `[openai]` | OpenAI GPT models |
| `[azure]` | Azure OpenAI + Azure AD |
| `[anthropic]` | Anthropic Claude models |
| `[ollama]` | Local Ollama models |
| `[vectordb]` | Vector database connectors |
| `[voice]` | Voice/audio processing |
| `[multimodal]` | Image/video support |
| `[all]` | Everything |

---

## Development Installation

```bash
# Clone repository
git clone https://github.com/gitpavleenbali/PYAI.git
cd PYAI

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\activate   # Windows

# Install in development mode
pip install -e ".[all,dev]"

# Run tests
pytest tests/ -v
```

---

## Requirements

### Python Version
- **Minimum**: Python 3.10
- **Recommended**: Python 3.11+

### System Requirements
- Memory: 512MB minimum
- Storage: 100MB for base installation

### Optional Dependencies

| Feature | Requirement |
|---------|-------------|
| OpenAI | `openai>=1.0.0` |
| Azure | `azure-identity>=1.15.0` |
| Anthropic | `anthropic>=0.18.0` |
| ChromaDB | `chromadb>=0.4.0` |
| Redis | `redis>=4.5.0` |
| Voice | `sounddevice`, `numpy` |

---

## Verification

After installation, verify:

```python
# Check version
import pyagent
print(pyagent.__version__)  # 0.4.0

# Test basic functionality
from pyagent import ask
print(ask("Hello!"))  # Works!
```

---

## Upgrading

```bash
# Upgrade to latest
pip install --upgrade pyagent

# Upgrade with extras
pip install --upgrade pyagent[all]
```

---

## Troubleshooting

### ImportError: No module named 'openai'
```bash
pip install pyagent[openai]
```

### Azure Authentication Error
```bash
# Ensure Azure CLI is installed and logged in
az login
pip install pyagent[azure]
```

### Permission Denied
```bash
pip install --user pyagent
# or use virtual environment (recommended)
```

---

➡️ [[Configuration]] | [[Quick-Start]] | [[Home]]
