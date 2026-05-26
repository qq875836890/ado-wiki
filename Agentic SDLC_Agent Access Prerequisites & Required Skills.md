---
wiki: Freyr-Unified-RIMS
path: /Agentic SDLC/Agent Access Prerequisites & Required Skills
url: https://dev.azure.com/FreyrDevOps/ac7f81b5-512a-4594-81eb-ac46ce826f73/_wiki/wikis/01157276-56e7-4844-8920-16c2c0fc1fd8?pagePath=%2FAgentic%20SDLC%2FAgent%20Access%20Prerequisites%20%26%20Required%20Skills
---

Agent Access Prerequisites & Required Skills
============================================

> This page documents the prerequisites, access requirements, and skills needed to access, understand, and modify **process agent code** across all agents in the SQAE (Software Quality Automation Engine) framework. This applies to all agent types — MCP, Process/A2A, UI, API, and TCG agents.

* * *

Table of Contents
-----------------

1.  [Overview](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#1-overview)
2.  [Agent Types & What You May Need to Modify](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#2-agent-types--what-you-may-need-to-modify)
3.  [Access Prerequisites](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#3-access-prerequisites)
4.  [Secret Management — Azure Key Vault](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#4-secret-management--azure-key-vault)
5.  [Environment Setup Prerequisites](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#5-environment-setup-prerequisites)
6.  [Required Technical Skills](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#6-required-technical-skills)
7.  [Prompt Writing Skills](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#7-prompt-writing-skills)
8.  [Python Proficiency Requirements](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#8-python-proficiency-requirements)
9.  [Configuration & JSON Skills](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#9-configuration--json-skills)
10.  [Azure DevOps Pipeline Knowledge](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#10-azure-devops-pipeline-knowledge)
11.  [Skill Level Summary by Role](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#11-skill-level-summary-by-role)
12.  [Onboarding Checklist](https://claude.ai/chat/4db6283d-7026-46e3-9abf-904d1e668f76#12-onboarding-checklist)

* * *

1. Overview
-----------

The SQAE framework consists of multiple intelligent agents that automate software quality tasks — test generation, test execution, impact assessment, and reporting. Each agent has its own codebase, configuration, and pipeline.
Anyone who needs to **access**, **run**, **configure**, or **modify** agent code must meet the prerequisites listed on this page.

    SQAE Agent Framework
    ─────────────────────────────────────────────────────
     Dispatcher Pipeline
       ├── MCP Agent          → API / tool testing
       ├── Process Agent      → A2A multi-turn conversation testing
       ├── UI Agent           → UI / browser testing
       ├── API Agent          → REST API testing
       └── TCG Agent          → Test case generation from ADO features
    ─────────────────────────────────────────────────────
    Secret management
       Azure Key Vault  ←── all PATs, API keys, tokens stored here
            ↓  (linked via ADO Variable Group)
       Pipeline runtime  /  local .env (dev only)
    ─────────────────────────────────────────────────────
    

> **Important:** All secrets — ADO PATs, OpenAI API keys, MCP tokens — are stored in **Azure Key Vault**. No secrets are stored directly in ADO pipeline variables or committed to the repository.

* * *

2. Agent Types & What You May Need to Modify
--------------------------------------------

| Agent | Primary file(s) | What you might modify |
| --- | --- | --- |
| **MCP Agent** | `mcp_tester/core.py`, `generate_tests.py` | Tool test suites, MCP endpoint config, gate config JSON |
| **Process / A2A Agent** | `validate_agent_json.py`, `token_manager.py` | Test queries, evaluation criteria, auth config, prompt templates |
| **TCG Agent** | `generate_tests.py` (agents/tcg) | Test case generation prompts, ADO attachment parsing |
| **UI Agent** | UI pipeline config | Browser test steps, selectors, test data |
| **API Agent** | API pipeline config | Endpoint definitions, assertion rules |
| **Dispatcher** | `pipeline-dispatcher.yml` | Feature type routing, pipeline IDs, stage conditions |

* * *

3. Access Prerequisites
-----------------------

Before you can view or modify any agent code, the following access must be granted by the team lead or repository admin.

### 3.1 Repository access

| Access level | Who needs it | How to request |
| --- | --- | --- |
| **Read** (view code, run pipelines) | QA Engineers, Analysts | Raise an ADO access request to the repo admin |
| **Contribute** (push branches, raise PRs) | QA Engineers modifying agent code | Request Contributor role on the ADO repo |
| **Admin** (merge to main, manage policies) | QA Lead, Release Manager | Granted by project admin only |

> **Repo location:** `agents/sqae/` within the main ADO repository.

### 3.2 Pipeline access

| Pipeline | Access needed | Notes |
| --- | --- | --- |
| `pipeline-dispatcher.yml` | Queue build permission | Required to trigger the dispatcher manually |
| `pipeline-mcp-tests.yml` | Queue build permission | Required to trigger MCP tests |
| `pipeline-agent-tests.yml` | Queue build permission | Required to trigger A2A / process agent tests |
| `pipeline-generate.yml` | Queue build permission | Required to trigger test case generation |

### 3.3 Azure Key Vault access

All secrets are stored in **Azure Key Vault**. Access to retrieve or rotate secrets requires one of the following roles:
| Role | Who needs it | Permissions |
| --- | --- | --- |
| **Key Vault Reader** | All contributors who run agents locally | Retrieve secret values — read only |
| **Key Vault Secrets Officer** | QA Lead, DevOps Admin | Create, update, and rotate secrets |
| **Key Vault Administrator** | DevOps / Infrastructure Admin only | Full vault management, access policies, audit logs |

> **How to request:** Raise a request to the Azure subscription admin with your Azure AD account and the required role.

### 3.4 ADO work item access

| Access | Purpose |
| --- | --- |
| **Work Items — Read** | Required for the TCG agent to read feature attachments and acceptance criteria |
| **Work Items — Write** | Required if your changes update work item states or add test results back to ADO |

* * *

4. Secret Management — Azure Key Vault
--------------------------------------

All secrets used by the agents are stored in **Azure Key Vault** as the single source of truth. This section explains how secrets are organised, how pipelines consume them, and how to update or rotate a secret when needed.

### 4.1 Secret inventory

| Secret name (Key Vault) | Pipeline variable | Purpose | Rotation frequency |
| --- | --- | --- | --- |
| `sqae-openai-api-key` | `OPENAI_API_KEY` | LLM calls for test generation and evaluation scoring | On key expiry / as required |
| `sqae-ado-pat` | `ADO_PAT` | Read ADO work items and feature attachments | Every 90 days (PAT expiry) |
| `sqae-mcp-auth-token` | `MCP_AUTH_TOKEN` | Cognito JWT for MCP endpoint authentication | On token refresh / expiry |
| `sqae-mcp-token-sqa` | `MCP_TOKEN_SQA` | MCP token scoped to SQA environment | On token refresh / expiry |
| `sqae-mcp-token-dso` | `MCP_TOKEN_DSO` | MCP token scoped to DSO environment | On token refresh / expiry |

> Secret names in Key Vault follow the convention `sqae-<purpose>`. Do not rename secrets without updating the ADO variable group link.

### 4.2 How secrets flow from Key Vault to pipelines

    Azure Key Vault
      sqae-openai-api-key  =  "sk-proj-..."
      sqae-ado-pat         =  "xxxxxxxxxxxx"
      sqae-mcp-auth-token  =  "eyJ..."
            |
            |  (linked via ADO Variable Group)
            v
    ADO Variable Group: "ADO Transcription Agent Library"
      OPENAI_API_KEY  →  sqae-openai-api-key
      ADO_PAT         →  sqae-ado-pat
      MCP_AUTH_TOKEN  →  sqae-mcp-auth-token
            |
            |  (referenced in pipeline YAML)
            v
    pipeline-*.yml
      variables:
        - group: ADO Transcription Agent Library
            |
            |  (injected into script steps)
            v
      - script: python run_tests.py
        env:
          OPENAI_API_KEY: $(OPENAI_API_KEY)
          ADO_PAT:        $(ADO_PAT)
          MCP_AUTH_TOKEN: $(MCP_AUTH_TOKEN)
    

### 4.3 How to update or rotate a secret

> **Who can do this:** Key Vault Secrets Officer or Key Vault Administrator only.

**Step 1 — Log in to Azure Portal**
Navigate to: `portal.azure.com → Key Vaults → [vault name] → Secrets`
**Step 2 — Locate the secret**
Search by name (e.g. `sqae-ado-pat`) and open it.
**Step 3 — Create a new version**
1.  Click **+ New Version**
2.  Paste the new secret value in the **Value** field
3.  Set an **expiry date** to match the credential's expiry (recommended for PATs)
4.  Click **Create**

> Key Vault retains all previous versions. The latest enabled version is used automatically — no pipeline YAML changes required.

**Step 4 — Verify the ADO variable group link**
1.  Go to **ADO → Pipelines → Library → ADO Transcription Agent Library**
2.  Confirm the variable group is still linked to the Key Vault
3.  Click **Save** on the variable group to force a refresh if needed
**Step 5 — Trigger a test pipeline run**
Run a pipeline manually to confirm the new secret is picked up correctly and no `401 Unauthorized` errors occur.
**Step 6 — Notify the team**
Inform the QA Lead and relevant team members that the secret has been rotated, especially if the old credential is being immediately invalidated.

### 4.4 ADO PAT — specific rotation steps

The ADO PAT (`sqae-ado-pat`) is a Personal Access Token with Work Items Read scope. It expires every 90 days.
| Step | Action |
| --- | --- |
| 1 | Log in to ADO as the service account |
| 2 | Go to **User Settings → Personal Access Tokens** |
| 3 | Click **+ New Token** |
| 4 | Name: `SQAE-Agent-PAT`, Scope: **Work Items — Read**, Expiry: 90 days |
| 5 | Copy the generated token value immediately (shown only once) |
| 6 | Update `sqae-ado-pat` in Azure Key Vault following the steps in Section 4.3 |
| 7 | Revoke the old PAT from the PAT management page |
| 8 | Trigger a pipeline run to verify the new PAT works correctly |

> Set a calendar reminder **1 week before expiry** to rotate before pipelines start failing.

### 4.5 Retrieving secrets locally (for developers)

For local runs, retrieve secrets from Key Vault using the Azure CLI.
**Prerequisites:**

    # Install Azure CLI
    # https://learn.microsoft.com/en-us/cli/azure/install-azure-cli
    
    # Authenticate
    az login
    
    # Confirm vault access
    az keyvault secret list --vault-name <your-vault-name>
    

**Populate your local .env:**

    OPENAI_KEY=$(az keyvault secret show --vault-name <vault-name> --name sqae-openai-api-key --query value -o tsv)
    ADO_PAT_VAL=$(az keyvault secret show --vault-name <vault-name> --name sqae-ado-pat --query value -o tsv)
    MCP_TOKEN=$(az keyvault secret show --vault-name <vault-name> --name sqae-mcp-auth-token --query value -o tsv)
    
    printf "OPENAI_API_KEY=%s\nADO_PAT=%s\nMCP_AUTH_TOKEN=%s\n" \
      "$OPENAI_KEY" "$ADO_PAT_VAL" "$MCP_TOKEN" > .env
    
    echo ".env populated from Azure Key Vault"
    

Or retrieve them manually from the Azure Portal and paste into `.env`.

    # Verify everything is in place
    python check_setup.py
    

> **Security rule:** Never paste secret values into chat messages, emails, tickets, or documents. Always retrieve directly from Key Vault.

### 4.6 Audit & monitoring

Azure Key Vault logs all access and rotation events, available in Azure Monitor / Log Analytics.
| Who | What to check | Frequency |
| --- | --- | --- |
| DevOps Admin | Secret access logs — who retrieved which secret | Monthly |
| QA Lead | Expiry dates — confirm no secrets are close to expiring | Weekly |
| All team members | Pipeline failure logs — `401 Unauthorized` usually means an expired secret | On every failure |

* * *

5. Environment Setup Prerequisites
----------------------------------

### 5.1 Software requirements

| Software | Minimum version | Purpose |
| --- | --- | --- |
| **Python** | 3.11+ | All agent scripts are written in Python 3.11 |
| **Git** | 2.x+ | Branch management and code commits |
| **Azure CLI** | Latest | Retrieve secrets from Azure Key Vault locally |
| **pip** | Latest | Python package management |
| **VS Code** (recommended) | Any recent | Code editing with Python extension |

### 5.2 Python dependencies

    pip install -r requirements.txt
    

| Package | Used by | Purpose |
| --- | --- | --- |
| `openai` | All agents | LLM API calls (GPT-4o, GPT-4o-mini) |
| `python-dotenv` | All agents | Load `.env` secrets locally |
| `azure-keyvault-secrets` | Local setup | Retrieve secrets from Azure Key Vault via SDK |
| `azure-identity` | Local setup | Authenticate to Azure for Key Vault access |
| `httpx` | Process / A2A agent | Async HTTP client for A2A calls |
| `aiohttp` | MCP agent | Async HTTP for MCP streaming |
| `requests` | All agents | Synchronous HTTP calls |
| `python-docx` | TCG agent | Parse Word document attachments from ADO |
| `openpyxl` | TCG agent | Parse Excel attachments from ADO |
| `deepeval` | Process agent | LLM evaluation metrics (Relevance, Faithfulness, Similarity) |
| `a2a-sdk` | Process agent | A2A protocol client |

### 5.3 Verify your setup

    python check_setup.py
    

Expected output:

    ✅ Azure CLI authenticated
    ✅ Key Vault accessible: <vault-name>
    ✅ .env file found
    ✅ OPENAI_API_KEY is set
    ✅ ADO_PAT is set
    ✅ MCP_AUTH_TOKEN is set
    ✅ All Python dependencies installed
    ✅ Config file found: input_config.json
    ✅ All checks passed! You are ready to run.
    

* * *

6. Required Technical Skills
----------------------------

| Skill | Required for | Level needed |
| --- | --- | --- |
| **Python** — reading and understanding scripts | All agents | Intermediate |
| **Python** — modifying agent logic, adding test cases | MCP / Process / TCG agents | Intermediate–Advanced |
| **Prompt writing** | TCG agent, Process agent, LLM evaluation config | Intermediate |
| **JSON** — reading and editing config files | All agents | Basic–Intermediate |
| **Azure Key Vault** — retrieving and rotating secrets | All contributors | Basic |
| **Azure CLI** — command line secret retrieval | All contributors | Basic |
| **Azure DevOps Pipelines** — reading YAML | All agents | Basic |
| **Azure DevOps Pipelines** — modifying YAML | Dispatcher, MCP, Agent pipelines | Intermediate |
| **ADO Variable Groups** — linking Key Vault to pipelines | DevOps / QA Lead | Intermediate |
| **Git** — branching, committing, raising PRs | All contributors | Basic–Intermediate |
| **REST APIs** — understanding requests and responses | MCP / API agents | Basic–Intermediate |
| **MCP protocol** — tool calls and streaming | MCP agent | Intermediate |
| **A2A protocol** — multi-turn conversation structure | Process / A2A agent | Intermediate |

* * *

7. Prompt Writing Skills
------------------------

### 7.1 Why prompt writing matters in this framework

| Agent | Where prompts are used |
| --- | --- |
| **TCG Agent** | System prompt instructs the LLM to generate test cases from ADO feature docs |
| **Process Agent** | Prompts define the user queries sent to the A2A agent under test |
| **MCP Agent** | Prompts guide test generation and evaluation criteria mapping |
| **Evaluator** | Prompts assess whether the agent response is relevant, faithful, and accurate |

### 7.2 Key concepts

**a) System vs user prompts**

    System prompt   →  Sets the agent role, rules, and output format
    User prompt     →  The actual input or question sent to the agent
    

**b) Output format control** — always specify the exact structure:

    system_prompt = """
    You are a test case generator.
    Return ONLY a valid JSON array. No preamble, no markdown fences, no explanation.
    Format:
    [
      { "test_id": "TC-001", "description": "...", "input": "...", "expected_output": "..." }
    ]
    """
    

**c) Grounding prompts with context** — inject source documents to prevent hallucination:

    prompt = f"""
    Feature specification:
    \"\"\"
    {feature_document_text}
    \"\"\"
    Generate test cases covering happy path, negative, and edge case scenarios.
    Return only JSON.
    """
    

**d) Evaluation prompts** — define what a correct response looks like:

    eval_criteria = {
        "relevance":        "The response directly addresses the user question",
        "faithfulness":     "The response does not include information absent from the source",
        "no_hallucination": "All identifiers and references match the actual data"
    }
    

**e) Common mistakes to avoid**
| Mistake | Problem | Fix |
| --- | --- | --- |
| Vague instructions | LLM returns inconsistent formats | Specify the exact output structure with an example |
| No format constraint | Markdown fences break JSON parsing | Add `Return ONLY valid JSON. No markdown.` |
| Missing context | LLM hallucinates details | Inject relevant document text into the prompt |
| Over-long prompts | Slow, costly, may hit context limits | Split large tasks into smaller focused prompts |
| No error handling | One bad response breaks the pipeline | Wrap parsing in try/except and validate output |

### 7.3 Testing prompts before committing

    python validate_agent_json.py --config input_config.json
    

Check the HTML report in `reports/` for response quality before raising a PR.

* * *

8. Python Proficiency Requirements
----------------------------------

### 8.1 Read and run agents (minimum)

| Topic | What you need to know |
| --- | --- |
| Variables, data types | `str`, `dict`, `list`, `int`, `bool` |
| Functions | Read definitions and understand return values |
| `if/else`, `for` loops | Follow control flow |
| `import` statements | Know what packages are in use |
| Running a script | `python script.py --arg value` from the terminal |
| Environment variables | Secrets come from `.env` (Key Vault values) via `os.getenv()` |

### 8.2 Modify config and test cases (intermediate)

| Topic | What you need to know |
| --- | --- |
| `dict` / `list` manipulation | Add, update, remove entries |
| `json` module | `json.load()`, `json.dumps()`, `json.loads()` |
| `async` / `await` | Understand the pattern — most HTTP calls are async |
| `try/except` | Read error handling; know where failures surface |
| f-strings | Modify prompt templates using `f"... {variable} ..."` |
| File I/O | Read/write `.json`, `.txt`, `.md` files |
| Environment variables | Understand how Key Vault secrets reach scripts via `os.getenv()` |

### 8.3 Modify agent core logic (advanced)

| Topic | What you need to know |
| --- | --- |
| `async` / `await` / `asyncio` | Write and modify async functions |
| `httpx` async HTTP | Modify agent HTTP requests and streaming response handling |
| Pydantic models | Read and update request/response data models |
| LLM API calls | `openai.chat.completions.create()` — model, messages, parameters |
| Streaming responses | Handle streamed output from MCP and A2A endpoints |
| ADO REST API | Read work items, attachments, and pipeline results |
| Azure Key Vault SDK | `azure-keyvault-secrets` — retrieve secrets programmatically |
| Regex | Parse structured text from LLM responses |
| Pytest | Write or modify automated test suites |

* * *

9. Configuration & JSON Skills
------------------------------

### 9.1 Key config files

| File | Agent | Purpose |
| --- | --- | --- |
| `input_config.json` | Process agent | Test queries, evaluation criteria, auth settings |
| `gate_config.json` | MCP agent | Module, endpoint, test data for the current run |
| `config.json` | MCP agent | Base MCP server configuration |
| `applications-sqa.json` | MCP agent | Application module test data |
| `registrations-mcp.json` | MCP agent | Registrations module test data |
| `new-mcp-template.json` | MCP agent | Template for new MCP test configs |
| `.env` | All agents | Local secrets from Key Vault — never committed to the repo |

### 9.2 Example: adding a new test query

    {
      "queries": [
        {
          "test_id": "q010",
          "description": "Check agent response for product ingredient query",
          "category": "regulation_query",
          "user_query": "What are the active ingredients in Product XYZ?",
          "expected_keywords": ["ingredient", "active", "composition"],
          "eval_criteria": {
            "relevance": true,
            "faithfulness": true,
            "no_hallucination": true
          }
        }
      ]
    }
    

### 9.3 JSON rules

*   Validate after editing: `python -m json.tool config.json`
*   Never use trailing commas
*   Always use double quotes for strings
*   **Never store secrets in JSON files** — all secrets must come from Azure Key Vault

* * *

10. Azure DevOps Pipeline Knowledge
-----------------------------------

### 10.1 To run pipelines

*   Navigate to **Pipelines** in ADO and trigger a manual run
*   Know the parameters: `MASTER_BUILD_ID`, `FEATURE_ID`, `module`, `env`
*   Read pipeline logs to understand what stage failed and why
*   Understand **manual approval gates** — some stages require a reviewer to resume
*   Know that all secrets come from **Azure Key Vault** via the linked variable group

### 10.2 To modify pipelines

| Concept | Description |
| --- | --- |
| `trigger` / `pr` | Controls when a pipeline auto-runs |
| `parameters` | Input values when triggering manually |
| `variables` / `variable groups` | Variable group links to Azure Key Vault |
| `stages` / `jobs` / `steps` | Pipeline structure hierarchy |
| `condition` | Controls whether a step or stage runs |
| `env:` block | How Key Vault secrets are injected into script steps |
| `dependsOn` | Stage ordering and output variable passing |
| `script:` | Inline bash commands for agent invocations |
**Example — how a Key Vault secret reaches a script step:**

    variables:
      - group: ADO Transcription Agent Library   # linked to Azure Key Vault
    
    steps:
      - script: python run_tests.py
        env:
          OPENAI_API_KEY: $(OPENAI_API_KEY)   # resolved from Key Vault at runtime
          ADO_PAT:        $(ADO_PAT)
          MCP_AUTH_TOKEN: $(MCP_AUTH_TOKEN)
    

### 10.3 Pipeline trigger flow

    Manual trigger (MASTER_BUILD_ID)
            |
    pipeline-dispatcher.yml
            |  detects feature_type
            ├── mcp / mcp-tool  →  pipeline-mcp-tests.yml
            ├── agent           →  pipeline-agent-tests.yml
            ├── ui              →  pipeline-ui-tests.yml
            └── api             →  pipeline-api-tests.yml
    

* * *

11. Skill Level Summary by Role
-------------------------------

| Role | Repo access | Prompt writing | Python | JSON config | Key Vault | ADO pipelines |
| --- | --- | --- | --- | --- | --- | --- |
| **QA Analyst** (run & review) | Read | Basic | Basic | Basic | Reader | Basic |
| **QA Engineer** (configure & test) | Contribute | Intermediate | Intermediate | Intermediate | Reader | Intermediate |
| **QA Lead** (modify core logic) | Contribute | Advanced | Advanced | Intermediate | Secrets Officer | Intermediate |
| **Release Manager** (approve & tag) | Read + approve PRs | None required | None required | Basic | None required | Basic |
| **DevOps / Pipeline Admin** | Admin | None required | Basic | Intermediate | Administrator | Advanced |

* * *

12. Onboarding Checklist
------------------------

### Access setup

*   [ ] ADO repository access granted (Read or Contribute as appropriate)
*   [ ] ADO pipeline queue permission granted for relevant pipelines
*   [ ] **Azure Key Vault Reader** role granted by Azure admin
*   [ ] Azure CLI installed and `az login` verified
*   [ ] Able to list secrets: `az keyvault secret list --vault-name <vault-name>`
*   [ ] Access to ADO variable group **"ADO Transcription Agent Library"** confirmed
*   [ ] ADO Work Items Read permission confirmed

### Environment setup

*   [ ] Python 3.11+ installed — `python --version`
*   [ ] Azure CLI installed — `az --version`
*   [ ] Repository cloned locally
*   [ ] `.env` file populated from Azure Key Vault (see Section 4.5)
*   [ ] Dependencies installed — `pip install -r requirements.txt`
*   [ ] Setup verified — `python check_setup.py` all green
*   [ ] Local test run successful — `python validate_agent_json.py --config input_config.json`

### Knowledge prerequisites confirmed

*   [ ] Understands agent types and which pipeline dispatches to which agent
*   [ ] Understands that all secrets live in Azure Key Vault — not in code or pipeline variables
*   [ ] Can retrieve a secret from Key Vault via Azure CLI or Azure Portal
*   [ ] Can read and edit a JSON config file
*   [ ] Understands Python at the appropriate proficiency level for their role
*   [ ] Understands prompt writing basics (system vs user, output format control)
*   [ ] Knows how to trigger a pipeline in ADO and read the logs
*   [ ] Familiar with the ADO PR Flow process (see ADO PR Flow wiki page)

### First tasks (guided)

*   [ ] Retrieve secrets from Key Vault and confirm `.env` is correctly populated
*   [ ] Run an existing agent test locally and review the HTML report
*   [ ] Add one new test query to `input_config.json` and verify it runs
*   [ ] Raise a PR with the change, following the ADO PR Flow process

* * *

_Last updated: May 2026 · Maintained by the QA & Automation Team (Ashish)_