# 🔐 Azure AD Auth

Enterprise authentication using Azure Active Directory.

---

## Overview

PYAI supports Azure AD authentication for Azure OpenAI, eliminating the need for API keys. This is the recommended approach for enterprise environments.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart LR
    subgraph Auth["Azure AD Authentication"]
        A["PYAI"] --> D["DefaultAzureCredential"]
        D --> C1["az login"]
        D --> C2["Managed Identity"]
        D --> C3["Service Principal"]
        D --> C4["VS Code"]
        
        D --> T["Access Token"]
        T --> AO["Azure OpenAI"]
    end
```

---

## Benefits

| Aspect | API Key | Azure AD |
|--------|---------|----------|
| **Security** | Key in code/env | No secrets |
| **Rotation** | Manual | Automatic |
| **Audit** | Limited | Full Azure logs |
| **Access Control** | All or nothing | RBAC |
| **Compliance** | Difficult | Enterprise-ready |

---

## Setup

### Step 1: Install Dependencies

```bash
pip install pyagent[azure]
```

### Step 2: Configure Environment

```bash
# Set Azure OpenAI endpoint and deployment
export AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
export AZURE_OPENAI_DEPLOYMENT=gpt-4o-mini

# No API key needed!
```

### Step 3: Azure Login

```bash
# Login to Azure
az login

# If multiple subscriptions, select the right one
az account set --subscription "Your Subscription"
```

### Step 4: Use PYAI

```python
from pyagent import ask

# Just works - Azure AD handles authentication
answer = ask("What is the capital of France?")
print(answer)
```

---

## Authentication Methods

### DefaultAzureCredential (Recommended)

PYAI uses `DefaultAzureCredential` which tries multiple authentication methods:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ffffff', 'lineColor': '#ffffff', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'background': 'transparent', 'mainBkg': 'transparent', 'nodeBorder': '#ffffff', 'clusterBkg': 'transparent', 'clusterBorder': '#ffffff', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent', 'nodeTextColor': '#ffffff'}}}%%
flowchart TB
    subgraph Chain["Credential Chain"]
        DC["DefaultAzureCredential"] --> E1["Environment"]
        E1 --> E2["Workload Identity"]
        E2 --> E3["Managed Identity"]
        E3 --> E4["Azure CLI"]
        E4 --> E5["Azure PowerShell"]
        E5 --> E6["VS Code"]
        E6 --> E7["Azure Developer CLI"]
    end
```

| Method | Use Case |
|--------|----------|
| Environment | CI/CD pipelines |
| Managed Identity | Azure VMs, App Service |
| Azure CLI | Local development |
| VS Code | VS Code debugging |

---

## Local Development

### Using Azure CLI

```bash
# Login
az login

# Verify
az account show

# Use PYAI
python my_script.py
```

### Using VS Code

1. Install Azure Account extension
2. Sign in with Azure account
3. PYAI automatically uses VS Code credentials

---

## Production Deployment

### Azure VM with Managed Identity

```python
# No code changes needed
# Managed Identity is automatically used

from pyagent import ask
answer = ask("Hello!")  # Uses VM's managed identity
```

### Azure App Service

1. Enable System Assigned Managed Identity
2. Grant "Cognitive Services OpenAI User" role
3. Deploy - authentication is automatic

### Kubernetes with Workload Identity

```yaml
# Pod configuration
apiVersion: v1
kind: Pod
metadata:
  labels:
    azure.workload.identity/use: "true"
spec:
  serviceAccountName: pyai-service-account
  containers:
  - name: app
    image: your-app
```

---

## RBAC Requirements

Grant the identity the required role:

```bash
# Get your identity's principal ID
az ad signed-in-user show --query id -o tsv

# Grant role on Azure OpenAI resource
az role assignment create \
  --assignee <principal-id> \
  --role "Cognitive Services OpenAI User" \
  --scope /subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<resource>
```

### Required Roles

| Role | Permission |
|------|------------|
| Cognitive Services OpenAI User | Use models |
| Cognitive Services OpenAI Contributor | Manage + use |

---

## Explicit Credential Usage

```python
from azure.identity import DefaultAzureCredential, AzureCliCredential
from pyagent.core.llm import OpenAIProvider

# Use specific credential
credential = AzureCliCredential()

provider = OpenAIProvider(
    endpoint="https://your-resource.openai.azure.com/",
    deployment="gpt-4o-mini",
    credential=credential
)
```

---

## Service Principal (CI/CD)

```bash
# Set environment variables
export AZURE_CLIENT_ID=<app-id>
export AZURE_CLIENT_SECRET=<secret>
export AZURE_TENANT_ID=<tenant-id>

# DefaultAzureCredential will use these automatically
```

---

## Troubleshooting

### Error: No credential found

```bash
# Verify Azure CLI login
az account show

# Re-login if needed
az login
```

### Error: Access denied

```bash
# Check role assignments
az role assignment list --assignee <your-object-id>

# Grant required role
az role assignment create --assignee <id> --role "Cognitive Services OpenAI User" --scope <resource-id>
```

### Error: Token expired

DefaultAzureCredential automatically refreshes tokens. If issues persist:

```bash
az logout
az login
```

---

## Security Best Practices

1. **Never commit API keys** - Use Azure AD instead
2. **Use Managed Identity** in production
3. **Apply least privilege** - Only grant necessary roles
4. **Enable Azure AD audit logs** for compliance
5. **Rotate credentials** for service principals regularly

---

➡️ [[Configuration]] | [[Sessions-Module]] | [[Home]]
