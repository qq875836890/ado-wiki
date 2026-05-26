---
wiki: Freyr-Unified-RIMS
path: /Agentic SDLC/Agentic SDLC Pipelines Solution
url: https://dev.azure.com/FreyrDevOps/ac7f81b5-512a-4594-81eb-ac46ce826f73/_wiki/wikis/01157276-56e7-4844-8920-16c2c0fc1fd8?pagePath=%2FAgentic%20SDLC%2FAgentic%20SDLC%20Pipelines%20Solution
---

A comprehensive guide for all teams building AI agents with necessary agent architecture, development workflow, hosting, orchestration, and operational standards.

[[_TOC_]]

---

## 1. Introduction and Purpose

### What Is an Agent?

An AI Agent is an LLM wrapped with **tools and a reasoning loop**. While a plain LLM can only generate text, an agent can **take actions** in external systems (Azure DevOps, databases, APIs, file systems) autonomously. The key difference: an LLM answers questions; an agent **completes task**.

::: mermaid

flowchart LR

    subgraph plainLLM ["Plain LLM"]

        I1["Input"] --> LLM1["LLM"] --> O1["Text Output"]

    end

  

    subgraph agentFlow ["AI Agent"]

        I2["Input"] --> Think["Think"]

        Think --> Act["Act"]

        Act --> Tools["Tools(APIs, Files, DBs)"]

        Tools --> Observe["Observe"]

        Observe --> Think

        Think --> Final["Final Answer"]

    end

::: 
---

## 2. Monorepo Structure - Multi-Agent, Single Repository

All agents are hosted in a single repository. Each team owns their agent folder. This enables shared infrastructure, unified pipelines, and consistent standards.

Repo: [agentic-sdlc - Repos](https://dev.azure.com/FreyrDevOps/Freyr-Unified-RIMS/_git/agentic-sdlc)

```
agentic-sdlc/
├── .gitignore
├── CODEOWNERS
├── README.md
│
├── agents/                          # One folder per agent (23 agents total)
│   │
│   └── [Each agent follows identical internal structure:]
│       ├── .env.example             # Environment variable template
│       ├── agent.py                 # Agent entry point
│       ├── azure-pipelines.yml      # Standalone Azure Pipeline (Tier 1)
│       ├── requirements.txt         # Python dependencies
│       ├── system_prompt.txt        # LLM system prompt
│       ├── templates/inputs         # Folder to take input files 
│       ├── outputs                  # Folder to store output files which can feed to other agents 
│       ├── system_prompt.txt        # LLM system prompt
│       ├── README.md            # Agent-specific documentation
│       └── tests/
│           └── test_agent.py        # Unit/integration tests
|

│   │── rca/                         # Requirements Creation Agent (Session 1)
│   │   ├── .env.example
│   │   ├── agent.py
│   │   ├── azure-pipelines.yml
│   │   ├── requirements.txt
│   │   ├── system_prompt.txt
│   │   ├── transcriptions
│   │   ├── outputs
│   │   ├── README.md
│   │   └── tests/
│   │       └── test_agent.py
│   │
│   │── ric/                         # Requirements Impact Collector (Session 1)
│   │── caa/                         # Change Assessment Agent (Session 1)
│   │── tsa/                         # Test Strategy Agent (Session 1)
│   │
│   │── vpa/                         # Validation Plan Agent (Validation)
│   │── saa/                         # System Automation Testing Agent (Validation)
│   │── tca/                         # Test Case Code Generation Agent (Validation)
│   │── sqa/                         # Software Quality Assurance Agent (Validation)
│   │── tcac/                        # SQA Test Case Code Generation Agent 
│   │── uat/                         # User Acceptance Testing Agent (Validation)
│   │── uatc/                        # UAT Case Agent (Validation)
│   │
│   │── cca/                         # Code Creation Agent (Out of Session)
│   │── sta/                         # Scrum Test Automation Agent (Out of Session)
│   │
│   │── fda/                         # Feature DoD Agent (Session 2)
│   │── sae/                         # System Automation Executor (Session 2)
│   │── sqae/                        # SQA Executor (Session 2)
│   │── uate/                        # UAT Executor (Session 2)
│   │── rtm/                         # Release Traceability Matrix Agent (Session 2)
│   │
│   │── psd/                         # Product Support Documentation Agent (Support)
│   │── tsr/                         # Test Summary Report Agent (Support)
│   │── vsr/                         # Validation Summary Report Agent (Support)
│   │── rda/                         # Release DoD Agent (Support)
│   │── boss/                        # BOSS Agent
│
├── workflow-pipeline/                       # Orchestrator pipeline
│   └── orchestrator-patch-release.yml  # Tier 2 -- full SDLC orchestration
│
└── docs/                            # Cross-cutting documentation
    ├── README.md
    └── Common Agentic SDLC Documents  
```
## 3. Hosting on Azure Pipelines

All agents are hosted and executed via Azure Pipelines. Each agent has its own pipeline YAML file in the respective agents directory. Pipelines run on Azure Hosted Pool servers on-demand.

### Pipeline Execution Flow

```mermaid

flowchart LR

    Trigger["Manual OR CI Push"] --> Checkout["Checkout Repository"]

    Variables --> Variables["Load Variable Groups"]

    Checkout --> Setup["Setup Python 3.12"]

    Setup --> Deps["Install Dependencies"]

    Deps --> Test["Run pytest"]

    Test --> Run["Run Agent"]

    Run --> Commit["Commit Output Reports"]

```

### Pipeline YAML Template

The following template is an example:

```yaml

# pipelines/<agent-name>.yml

trigger: (OR None)

  branches:

    include:

      - main

  paths:

    include:

      - agents/<agent-name>/**

      # Add input path triggers here, e.g.:

      # - inputs/<agent-name>/**

  

pr: none

  

pool:

  vmImage: "ubuntu-latest"

  

variables:

  - group: <Agent-Name> Variable Library

  # Contains: LLM_API_KEY, LLM_MODEL, and agent-specific secrets

  

steps:

  - checkout: self

    fetchDepth: 0

    persistCredentials: true

  

  - task: UsePythonVersion@0

    inputs:

      versionSpec: "3.12"

    displayName: "Set up Python"

  

  - script: |

      python -m pip install --upgrade pip

      pip install -r agents/<agent-name>/requirements.txt

    displayName: "Install dependencies"

  

  - script: python -m pytest agents/<agent-name>/tests/ -v --tb=short

    displayName: "Run tests"

  

  - script: |

      python agents/<agent-name>/agent.py run --path "<input-path>"

    displayName: "Run Agent"

    env:

      LLM_API_KEY: $(LLM_API_KEY)

      LLM_MODEL: $(LLM_MODEL)

      # Add agent-specific env vars here

  

  - script: |

      if [ ! -d "outputs" ] || [ -z "$(ls -A outputs 2>/dev/null)" ]; then

        echo "No output files to commit"

        exit 0

      fi

      git config user.email "agent@pipeline"

      git config user.name "Agent Pipeline"

      git add outputs/

      git diff --cached --quiet || (git commit -m "Add agent output [skip ci]" && git push origin HEAD:$(Build.SourceBranchName))

    displayName: "Commit output report"

```

### Environment Variable Management

All secrets and configuration are stored in **ADO Variable Groups** (Library), never in pipeline YAML or code.

**Variable Group Pattern**

| `<Agent-Name> Variable Library` | Agent-specific secrets (API keys, tokens) |

**Variable Group setup:**

1. Navigate to Pipelines > Library in Azure DevOps

2. Create a new Variable Group named after the agent

3. Add all variables from the agent's `.env.example`

4. Mark sensitive values (tokens, API keys) as **secret**

5. Reference the group in the pipeline YAML with `- group: <name>`

**Pipeline Creation with Agent specific pipeline YAML**

On Azure Pipelines, a folder has been created with name Agents. The pipelines can be created for agent inside this folder and mapped with agent's respective azure-pipeline.yaml 

![image.png](/.attachments/image-fc8727a8-498a-4d14-9808-fdfe33b560df.png)

URL: [Pipelines - Pipelines](https://dev.azure.com/FreyrDevOps/Freyr-Unified-RIMS/_build?definitionScope=%5CAgents)

## 4. Multi-Agent Orchestration

When multiple agents need to run in coordination, Azure Pipelines provides the orchestration layer where a pipeline can accomplish full SDLC orchestration. 

### Orchestration Patterns

**Sequential** - Agent A's output feeds Agent B's input. Extraction agent feeds a planning agent

**Parallel** - Independent agents run simultaneously. Team-specific agents process different inputs

**Conditional** - Agent runs only if prior agent's outcome meets a condition. Review agent runs only if changes are detected

## 5. Agent Anatomy - The Five Components 

Every agent can be composed of five components. 

- **System Prompt** - The behavioral brain of the agent. A text file (`system_prompt.txt`) that tells the LLM who it is, what it should do, what rules to follow, and what output format to produce.

- **Reasoning LLM** - The thinking engine. The LLM reads the system prompt and user message, decides which tool to call, interprets tool results, and decides whether to continue or return a final answer.

- **Tools** - Functions registered with the agent framework that the agent calls to interact with external systems. Each tool has a name, description (read by the LLM), typed parameters, and a structured return value.

- **Agent Loop** - Think --> Act --> Observe --> Repeat **(The framework that orchestrates the Think-Act-Observe cycle. The framework that orchestrates the Think-Act-Observe cycle)**

- **Infrastructure** - How the agent is triggered, where it runs, and how output is delivered. Every agent planned to run on Azure Pipelines.

---

## 6. Choosing the Reasoning LLM

The LLM is the most consequential choice in agent design. It determines reasoning quality, tool-calling reliability, cost, and latency. Every team must document their model choice and rationale.

**Evaluate your agent requirements against these five dimensions:**

- **Reasoning Depth** - Does the agent make complex multi-step decisions? | Simple extraction, routing | Multi-file analysis, planning, consolidation |

- **Context Window** | How much input data does the agent process per run? | Small payloads (<4K tokens) | Large documents (>32K tokens) |

- **Tool Calling Fidelity** | How many tools does the agent have? How complex are the parameters? | 2-5 simple tools | 10+ tools with nested parameters |

- **Cost Sensitivity** | Is this a high-volume pipeline or a rare manual trigger? | Runs thousands of times/day | Runs a few times per sprint |

- **Latency Requirement** | Must the agent respond in real-time? | Async pipeline, minutes OK | Interactive API, seconds matter |

### LLM Configuration Standards

Every agent must configure these parameters via variables:

**Model ID** | `LLM_MODEL` | Use the model that matches your decision matrix evaluation

**Temperature** | `LLM_TEMPERATURE` | 0.1-0.3 for structured output agents; 0.5-0.7 for creative/generative agents

**Max Tokens** | `LLM_MAX_TOKENS` | Set based on expected output size; higher for agents producing long reports

**Base URL** | `LLM_BASE_URL` | Set for Azure OpenAI, self-hosted, or non-OpenAI providers

**API Key** | `LLM_API_KEY` | Always from environment variable or ADO Variable Group, never hardcoded

---

## 7. Agent Framework Selection

The agent framework manages the reasoning loop, tool registration, and LLM communication. Teams must select a framework that best fits their agent's requirements and document the rationale.

### Framework Comparison

- **LangChain** - Largest ecosystem, many integrations, extensive tooling (LangSmith tracing) | Broad integration needs across many providers and data sources; Heavy dependency tree; many abstractions to learn

- **LangGraph** - Graph-based workflow, stateful agents, conditional branching, human-in-the-loop. Agent needs complex multi-step workflows with branching logic; state must persist across step. Steeper learning curve; requires thinking in graph nodes and edges

- **CrewAI** - Role-based multi-agent collaboration, task delegation, structured crew workflows. Multiple specialized agents must collaborate on a shared goal with defined roles. Opinionated structure; less flexible for single-agent use cases

- **AutoGen** - Conversational multi-agent patterns, code execution sandboxing, nested agent chats. Agents that converse with each other to solve problems; research or code-generation agents. Microsoft-backed; strong Azure integration; multi-agent focused

- **Strands SDK** - Minimal abstraction, single-file agents, thin LLM wrapper. Simple tool-calling agents where transparency and low overhead matter. Smaller community; fewer built-in integrations

- **Semantic Kernel** - Microsoft-native, strong Azure/C# support, planner patterns. C#/.NET agents or deep Microsoft ecosystem integration | Python SDK less mature than C# counterpart

### Framework Selection Criteria

When choosing a framework for your agent, evaluate these dimensions:

- **Agent Complexity** - Single agent vs. multi-agent collaboration vs. graph-based workflow

- **Tool Ecosystem** - Does the framework have pre-built connectors for your target systems?

- **LLM Provider Support** - Does it support your chosen LLM provider natively?

- **State Management** - Does your agent need persistent state across steps or conversations?

- **Observability** - Built-in tracing, logging, debugging support?

- **Team Familiarity** - Does the team have prior experience with this framework?

- **Community & Maintenance** - Active development, documentation quality, community support?

- **Deployment Model** - Compatibility with your hosting strategy (Azure Pipelines, containers, serverless)?

### Framework-Agnostic Code Standards

Regardless of framework choice, every agent must follow these patterns:

- **Tool functions** must have clear docstrings (the LLM reads these to decide when to call them)

- **Tool functions** must return structured data (`dict` with `status` field), not raw strings

- **Tool functions** must not raise exceptions -- return error dicts with recovery hints

- **Configuration** must come from environment variables, never hardcoded

- **Credential handling** must be done in helper functions, never passed through the LLM

---

## 8. Tool Design and Development Standards

Tools are the hands of the agent. They determine what the agent can and cannot do. Every tool must follow these golden rules regardless of which framework is used. 

### How Tools Work in the Agent Loop

1. Agent sends user message + tool schemas to LLM

2. LLM returns a tool-call request (e.g. `list_files(path="/inputs")`)

3. Agent executes the tool, sends the result back to LLM

4. LLM decides: call another tool or return a final answer

5. Repeat until the LLM produces a final text answer

---

## 9. System Prompt Engineering

The system prompt is your most powerful lever. Changing the prompt changes agent behavior without changing code.

### Four-Layer Prompt Structure

Every system prompt must contain these four layers:

- **1. IDENTITY** - Who is the agent?

- **2. CAPABILITIES** - What can it do? What tools does it have?

- **3. RULES** - What constraints must it follow?

- **4. FORMAT** - What should the output look like?



