# Multi AI Agent Systems with CrewAI

A learning project based on the **Multi AI Agent Systems with CrewAI** course from [DeepLearning.AI](https://www.deeplearning.ai/), focused on building, orchestrating, and evaluating multi-agent AI systems using **CrewAI**.

## 📚 Course

**Course:** Multi AI Agent Systems with CrewAI
**Platform:** DeepLearning.AI
**Framework:** CrewAI
**Language:** Python

Course: https://learn.deeplearning.ai/courses/multi-ai-agent-systems-with-crewai

---

## 🎯 Learning Objectives

This repository covers the core concepts required to build multi-agent AI applications:

* Understand multi-agent AI systems
* Create specialized AI agents
* Define agent roles and responsibilities
* Create tasks for agents
* Organize agents into a Crew
* Define sequential and hierarchical workflows
* Use tools with AI agents
* Enable agents to collaborate
* Manage context between agents
* Build autonomous agent workflows
* Evaluate multi-agent outputs
* Understand when multi-agent architectures are useful

---

## 🤖 What is a Multi-Agent System?

A **multi-agent system** consists of multiple AI agents that collaborate to solve a problem.

Instead of asking a single LLM to perform every step:

```text
User
  │
  ▼
Manager Agent
  │
  ├──► Research Agent
  │
  ├──► Analysis Agent
  │
  └──► Writing Agent
          │
          ▼
       Final Output
```

Each agent has a specific responsibility.

For example:

| Agent      | Responsibility                |
| ---------- | ----------------------------- |
| Researcher | Collect relevant information  |
| Analyst    | Analyze the information       |
| Writer     | Generate the final response   |
| Reviewer   | Check quality and correctness |
| Manager    | Coordinate the agents         |

---

## 🏗️ CrewAI Architecture

A typical CrewAI application consists of:

```text
                    ┌───────────────┐
                    │     User      │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │     Crew      │
                    └───────┬───────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Research │  │ Analyst  │  │  Writer  │
        │  Agent   │  │  Agent   │  │  Agent   │
        └──────────┘  └──────────┘  └──────────┘
              │             │             │
              └─────────────┼─────────────┘
                            ▼
                    ┌───────────────┐
                    │ Final Result  │
                    └───────────────┘
```

### Core Components

#### Agent

An agent represents a specialized AI worker.

An agent typically has:

* Role
* Goal
* Backstory
* LLM
* Tools
* Memory/context
* Delegation capabilities

#### Task

A task defines the work that an agent needs to perform.

```text
Agent
  │
  ▼
Task
  │
  ▼
Expected Output
```

#### Crew

A Crew coordinates multiple agents and tasks.

```text
Agents + Tasks + Process
            │
            ▼
           Crew
            │
            ▼
       Final Result
```

---

## 📂 Project Structure

```text
multi-ai-agent-systems-with-crewai/
│
├── README.md
│
├── requirements.txt
│
├── .env.example
│
├── src/
│   ├── agents/
│   │   └── agents.py
│   │
│   ├── tasks/
│   │   └── tasks.py
│   │
│   ├── tools/
│   │   └── tools.py
│   │
│   ├── crew.py
│   └── main.py
│
├── examples/
│   ├── basic_crew.py
│   ├── sequential_process.py
│   └── hierarchical_process.py
│
└── notebooks/
    └── experiments.ipynb
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <repository-url>

cd multi-ai-agent-systems-with-crewai
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux/macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or install CrewAI directly:

```bash
pip install crewai
```

---

## 🔑 Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key
```

Depending on the LLM provider and tools being used, additional API keys may be required.

Example:

```env
OPENAI_API_KEY=your_api_key
SERPER_API_KEY=your_api_key
```

Never commit `.env` to Git.

Add it to `.gitignore`:

```text
.env
.venv/
__pycache__/
*.pyc
```

---

## 👨‍💻 Basic Agent Example

```python
from crewai import Agent

researcher = Agent(
    role="AI Researcher",
    goal="Find accurate and relevant information",
    backstory=(
        "You are an experienced AI researcher "
        "specialized in finding and analyzing information."
    ),
    verbose=True
)
```

---

## 📋 Creating a Task

```python
from crewai import Task

research_task = Task(
    description="""
    Research the latest developments in multi-agent AI systems.
    Identify important frameworks, architectures, and use cases.
    """,
    expected_output="""
    A structured report containing:
    - Key developments
    - Important frameworks
    - Common architectures
    - Real-world use cases
    """,
    agent=researcher
)
```

---

## 👥 Creating Multiple Agents

```python
researcher = Agent(
    role="Researcher",
    goal="Research the topic",
    backstory="Expert research analyst"
)

analyst = Agent(
    role="Analyst",
    goal="Analyze the research findings",
    backstory="Expert data and AI analyst"
)

writer = Agent(
    role="Technical Writer",
    goal="Create a clear final report",
    backstory="Experienced technical writer"
)
```

The agents can specialize in different stages of the workflow.

---

## 🔄 Sequential Process

A sequential workflow executes tasks in order:

```text
Research
   │
   ▼
Analysis
   │
   ▼
Writing
   │
   ▼
Final Report
```

Example:

```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, analyst, writer],
    tasks=[
        research_task,
        analysis_task,
        writing_task
    ],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff()
```

---

## 🧠 Hierarchical Process

A hierarchical architecture introduces a manager that coordinates the agents.

```text
              Manager
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
    Research  Analysis  Writing
      Agent     Agent     Agent
```

This architecture is useful when the workflow requires dynamic delegation and coordination.

---

## 🛠️ Tools

Agents can use external tools to extend their capabilities.

Examples include:

* Web search
* File search
* Database access
* APIs
* Python execution
* Retrieval systems
* Custom tools

Conceptually:

```text
Agent
  │
  ├── LLM
  │
  ├── Memory
  │
  └── Tools
       ├── Search
       ├── Database
       └── API
```

---

## 🔗 Agent Collaboration

One of the key ideas behind multi-agent systems is **task delegation and collaboration**.

Example:

```text
Research Agent
      │
      ▼
Research Results
      │
      ▼
Analysis Agent
      │
      ▼
Analysis
      │
      ▼
Writer Agent
      │
      ▼
Final Report
```

The output of one task can become the context/input for another task.

---

## 🧩 Multi-Agent Design Pattern

A useful design pattern is:

```text
                    User Request
                         │
                         ▼
                  ┌─────────────┐
                  │   Manager   │
                  └──────┬──────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      Research        Analysis       Reviewer
        Agent           Agent          Agent
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                    Final Agent
                         │
                         ▼
                     Response
```

The important principle is to give each agent a **clear responsibility** rather than creating several agents that perform essentially the same task.

---

## 🧪 Example Use Case

### AI Market Research System

```text
User
 │
 ▼
Manager
 │
 ├──► Market Research Agent
 │
 ├──► Competitor Analysis Agent
 │
 ├──► Technical Analysis Agent
 │
 └──► Report Writer
          │
          ▼
     Market Report
```

Possible workflow:

1. Research market information.
2. Identify competitors.
3. Analyze competitors.
4. Consolidate findings.
5. Review the analysis.
6. Generate the final report.

---

## 🧠 Key Concepts Learned

### 1. Agent Specialization

Each agent should have a focused role.

Bad:

```text
Agent 1 → Do everything
Agent 2 → Do everything
Agent 3 → Do everything
```

Better:

```text
Researcher → Research
Analyst    → Analyze
Writer     → Write
Reviewer   → Validate
```

### 2. Task Decomposition

Break complex problems into smaller tasks.

```text
Complex Problem
      │
      ├── Task 1
      ├── Task 2
      ├── Task 3
      └── Task 4
```

### 3. Orchestration

The system determines:

* Which agent works first
* Which task comes next
* What information is passed between agents
* When the workflow is complete

### 4. Context Passing

Agent outputs can be used as context for subsequent tasks.

```text
Agent A
   │
   │ output
   ▼
Agent B
   │
   │ output
   ▼
Agent C
```

### 5. Evaluation

Multi-agent systems should be evaluated for:

* Accuracy
* Reliability
* Consistency
* Tool usage
* Latency
* Cost
* Task completion
* Hallucination rate

---

## 💡 When Should You Use Multi-Agent Systems?

Multi-agent architectures are useful when:

* The problem naturally decomposes into specialized tasks.
* Different expertise is required.
* Agents need to collaborate.
* The workflow requires planning and delegation.
* Different tools are needed for different tasks.
* A single agent becomes difficult to control.

A multi-agent system is **not automatically better** than a single-agent system.

For simple tasks:

```text
User → LLM → Answer
```

may be preferable.

For complex workflows:

```text
User
 ↓
Manager
 ↓
Multiple Specialized Agents
 ↓
Final Result
```

can provide better structure and controllability.

---

## 📊 Single Agent vs Multi-Agent

| Feature             | Single Agent | Multi-Agent    |
| ------------------- | ------------ | -------------- |
| Architecture        | Simple       | More complex   |
| Cost                | Lower        | Usually higher |
| Latency             | Lower        | Usually higher |
| Specialization      | Limited      | High           |
| Coordination        | Minimal      | Required       |
| Debugging           | Easier       | More difficult |
| Complex workflows   | Limited      | Strong         |
| Tool specialization | Possible     | Strong         |
| Scalability         | Moderate     | Higher         |

---

## 🚀 Running the Project

Example:

```bash
python src/main.py
```

Or run an individual example:

```bash
python examples/basic_crew.py
```

---

## 📖 Learning Path

Recommended progression:

```text
1. LLM Fundamentals
        ↓
2. Prompt Engineering
        ↓
3. AI Agents
        ↓
4. Tool Calling
        ↓
5. CrewAI Agents
        ↓
6. Tasks
        ↓
7. Crews
        ↓
8. Agent Collaboration
        ↓
9. Multi-Agent Workflows
        ↓
10. Evaluation & Optimization
```

---

## 📝 Notes

This repository is primarily intended for **learning and experimentation** with multi-agent architectures using CrewAI and the corresponding DeepLearning.AI course material.

The examples should be treated as educational implementations rather than production-ready systems.

---

## 🔗 Resources

* [DeepLearning.AI](https://www.deeplearning.ai/)
* [CrewAI Documentation](https://docs.crewai.com/)
* [CrewAI GitHub](https://github.com/crewAIInc/crewAI)

---

## 📌 Status

**Learning Status:** In Progress
**Framework:** CrewAI
**Focus:** Multi-Agent AI Systems
**Language:** Python

---

## 📜 License

This repository contains personal learning implementations and notes based on the course material. Refer to the respective course and framework licenses for original educational content and dependencies.
