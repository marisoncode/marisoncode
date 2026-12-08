<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&color=0:030712,40:0B1020,70:312E81,100:00E5FF&height=300&section=header&text=MARISON%20M&fontSize=72&fontColor=F8FAFC&animation=fadeIn&fontAlignY=40&desc=AGENTIC%20AI%20ENGINEER%20%C2%B7%20MULTI-AGENT%20SYSTEMS&descAlignY=62&descSize=18&descColor=67E8F9" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=00E5FF&center=true&vCenter=true&width=820&height=50&lines=Designing+agents+that+plan%2C+act%2C+and+reflect;Orchestrating+multi-agent+systems+at+scale;Giving+LLMs+tools%2C+memory%2C+and+purpose;Shipping+autonomous+software+to+production" />

<br>

<a href="https://www.linkedin.com/in/marison-m" target="_blank"><img src="https://img.shields.io/badge/LINKEDIN-0EA5E9?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
&nbsp;
<a href="mailto:marison399@gmail.com" target="_blank"><img src="https://img.shields.io/badge/EMAIL-8B5CF6?style=for-the-badge&logo=gmail&logoColor=white" /></a>
&nbsp;
<img src="https://komarev.com/ghpvc/?username=marisoncode&style=for-the-badge&color=00E5FF&label=VIEWS&labelColor=080B12" />

<br><br>

<sub><b>AGENTS</b> &nbsp;·&nbsp; <b>ORCHESTRATION</b> &nbsp;·&nbsp; <b>TOOL USE</b> &nbsp;·&nbsp; <b>MEMORY</b> &nbsp;·&nbsp; <b>RAG</b> &nbsp;·&nbsp; <b>MCP</b> &nbsp;·&nbsp; <b>EVALS</b></sub>

</div>

<br>

---

<div align="center">

# Software that thinks, decides, and acts.

<sub>Not chatbots. **Autonomous systems** — agents with goals, tools, memory, and the judgment to know when to ask for help.</sub>

</div>

---

## `01` &nbsp; PROFILE

```python
class Marison:
    role       = "Agentic AI Engineer"
    focus      = ["Multi-Agent Systems", "LLM Orchestration", "Backend Engineering"]
    languages  = ["Python", "JavaScript"]
    builds     = "autonomous systems that do real work, reliably"
    philosophy = "An agent is only as good as its tools, its memory, and its guardrails."

    def solve(self, problem):
        plan   = self.plan(problem)
        result = self.execute(plan)
        return self.reflect(result)   # ship only what survives evaluation
```

I engineer **agentic AI systems**: LLM-driven agents that reason over tasks, call tools, retrieve knowledge, collaborate with other agents, and recover from their own mistakes. Beneath every agent is a solid Python backend — typed APIs, clean data layers, observable and testable.

<br>

## `02` &nbsp; HOW MY AGENTS THINK

<div align="center">

```mermaid
flowchart LR
    U(["User Intent"]) --> S{{"Supervisor Agent"}}

    subgraph TEAM [" Specialist Agents "]
        direction TB
        P["Planner"]
        R["Researcher<br/>RAG + Vector Search"]
        X["Executor<br/>Tool Calling + MCP"]
        C["Critic<br/>Reflection + Evals"]
    end

    S --> P
    P --> R
    P --> X
    R --> C
    X --> C
    C -- "needs revision" --> P
    C -- "approved" --> O(["Result"])

    M[("Shared State<br/>+ Memory")] <--> S
    M <--> TEAM

    classDef core fill:#312E81,stroke:#00E5FF,color:#F8FAFC,stroke-width:2px;
    classDef agent fill:#0B1020,stroke:#8B5CF6,color:#F8FAFC;
    classDef io fill:#00E5FF,stroke:#00E5FF,color:#030712;
    classDef mem fill:#111827,stroke:#0EA5E9,color:#67E8F9;
    class S core;
    class P,R,X,C agent;
    class U,O io;
    class M mem;
```

<sub>A supervisor routes work to specialists. A critic closes the loop. State persists across every step.</sub>

</div>

<br>

## `03` &nbsp; CAPABILITIES

<table>
<tr>
<td width="33%" valign="top">

### 🧠 &nbsp;Agent Design

Goal-driven agents with structured reasoning, planning, and self-correction.

`ReAct` `Plan-and-Execute` `Reflection` `Function Calling` `Structured Output`

</td>
<td width="33%" valign="top">

### 🕸️ &nbsp;Multi-Agent Orchestration

Teams of agents with defined roles, handoffs, and shared state.

`Supervisor` `Hierarchical` `Swarm` `Handoffs` `Human-in-the-Loop`

</td>
<td width="33%" valign="top">

### 🔌 &nbsp;Tools &amp; Protocols

Agents that act on the world through well-defined, safe interfaces.

`MCP Servers` `REST APIs` `Code Execution` `Web &amp; DB Tools` `Webhooks`

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔎 &nbsp;Knowledge &amp; Memory

Grounded agents with short-term, long-term, and semantic memory.

`RAG` `Embeddings` `Vector Search` `Chunking` `Re-ranking` `Persistent State`

</td>
<td width="33%" valign="top">

### 🛡️ &nbsp;Reliability

Agents you can trust in production, not just in demos.

`Evals` `Guardrails` `Retries` `Tracing` `Cost &amp; Latency Control` `Observability`

</td>
<td width="33%" valign="top">

### ⚙️ &nbsp;Backend Foundation

The infrastructure that makes agents scale.

`FastAPI` `Async Python` `PostgreSQL` `Redis` `Queues` `Docker` `SQLAlchemy`

</td>
</tr>
</table>

<br>

## `04` &nbsp; STACK

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,mongodb,redis,docker,git,github,react,js,tailwind&theme=dark" />

<br><br>

<img src="https://img.shields.io/badge/LangGraph-312E81?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-0F172A?style=for-the-badge&logo=langchain&logoColor=00E5FF" />
<img src="https://img.shields.io/badge/MCP-8B5CF6?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/Transformers-172554?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/RAG-0EA5E9?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />

</div>

<br>

| LAYER | TECHNOLOGIES |
| :-- | :-- |
| `AGENTS` | LangGraph · Tool Calling · MCP · ReAct · Reflection |
| `MODELS` | LLMs · Prompt Engineering · Transformers · Hugging Face |
| `KNOWLEDGE` | RAG · Embeddings · Vector Search · Memory Stores |
| `BACKEND` | Python · FastAPI · REST · SQLAlchemy · Pydantic |
| `DATA` | PostgreSQL · MongoDB · Redis · SQL |
| `INFRA` | Docker · Git · GitHub · Postman |
| `INTERFACE` | React · JavaScript · Tailwind CSS |

<br>

## `05` &nbsp; ORCHESTRATION PATTERNS I USE

| PATTERN | WHEN IT WINS |
| :-- | :-- |
| **Supervisor** | One router agent delegates to specialists. Clear control, easy to debug. |
| **Planner → Executor** | Long tasks that need a plan before action. |
| **Reflection Loop** | Output quality matters. A critic agent reviews and sends work back. |
| **Hierarchical Teams** | Complex domains split into sub-teams with their own supervisors. |
| **Swarm / Handoff** | Dynamic routing where agents pass control based on context. |
| **Human-in-the-Loop** | High-stakes actions that require approval checkpoints. |

<br>

## `06` &nbsp; FEATURED SYSTEMS

<!--
  EDIT THIS SECTION: replace each block with your real projects.
  Add your repo link, one-line outcome, and stack tags.
-->

<table>
<tr>
<td width="50%" valign="top">

### 🧩 &nbsp;Multi-Agent Research Assistant
A supervisor-led team that plans, searches, reads, and writes grounded reports.

`LangGraph` `RAG` `FastAPI` `PostgreSQL`

**[→ View project](https://github.com/marisoncode)**

</td>
<td width="50%" valign="top">

### 🛠️ &nbsp;Tool-Using Automation Agent
An agent that calls APIs and MCP tools to complete real workflows end to end.

`Tool Calling` `MCP` `Redis` `Docker`

**[→ View project](https://github.com/marisoncode)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔎 &nbsp;Production RAG Pipeline
Hybrid retrieval with embeddings, re-ranking, and cited answers.

`Embeddings` `Vector Search` `Hugging Face`

**[→ View project](https://github.com/marisoncode)**

</td>
<td width="50%" valign="top">

### 🧪 &nbsp;Agent Evaluation Harness
Automated evals that score agent runs for accuracy, cost, and latency.

`Evals` `Tracing` `Python`

**[→ View project](https://github.com/marisoncode)**

</td>
</tr>
</table>

<br>

## `07` &nbsp; ENGINEERING PRINCIPLES

<table>
<tr>
<td width="25%" valign="top" align="center">

**01**<br>
**Simple wins**

The best agent architecture is the smallest one that works.

</td>
<td width="25%" valign="top" align="center">

**02**<br>
**Tools over tokens**

Reliable tool design beats clever prompting.

</td>
<td width="25%" valign="top" align="center">

**03**<br>
**Measure everything**

If it isn't evaluated and traced, it isn't done.

</td>
<td width="25%" valign="top" align="center">

**04**<br>
**Humans stay in control**

Autonomy with guardrails and clear escalation.

</td>
</tr>
</table>

<br>

## `08` &nbsp; NOW

```yaml
building:   multi-agent systems with shared memory and tool access
exploring:  agent evals, long-horizon planning, MCP ecosystems
refining:   reliability, observability, and cost control for agents
open_to:    agentic AI roles, collaborations, and ambitious builds
```

<br>

## `09` &nbsp; GITHUB ACTIVITY

<div align="center">

<img height="170" src="https://github-stats-extended.vercel.app/api/top-langs/?username=marisoncode&layout=compact&theme=github_dark&hide_border=true&title_color=00E5FF&text_color=94A3B8&bg_color=080B12" />
&nbsp;
<img height="170" src="https://streak-stats.demolab.com/?user=marisoncode&theme=dark&hide_border=true&background=080B12&ring=00E5FF&fire=8B5CF6&currStreakLabel=00E5FF&sideLabels=94A3B8&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=64748B" />

<br><br>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=marisoncode&bg_color=080B12&color=00E5FF&line=8B5CF6&point=F8FAFC&area=true&area_color=312E81&hide_border=true&radius=12" />

</div>

<br>

## `10` &nbsp; LET'S BUILD

<div align="center">

If you're building agents, multi-agent platforms, or AI products that need to work in the real world, let's talk.

<br>

<a href="https://www.linkedin.com/in/marison-m" target="_blank"><img src="https://img.shields.io/badge/CONNECT%20ON%20LINKEDIN-0EA5E9?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
&nbsp;
<a href="mailto:marison399@gmail.com" target="_blank"><img src="https://img.shields.io/badge/SEND%20AN%20EMAIL-8B5CF6?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<br><br>

**Plan · Orchestrate · Act · Reflect · Ship**

<sub>`marisoncode` &nbsp;·&nbsp; Agentic AI &nbsp;·&nbsp; Multi-Agent Systems</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&color=0:030712,35:312E81,70:0EA5E9,100:00E5FF&height=140&section=footer" />
