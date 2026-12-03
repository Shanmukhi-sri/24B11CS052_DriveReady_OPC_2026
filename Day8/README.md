
# Day 8 – Multi-Agent AI Workforce with Supervisor

## Overview

Day 8 focuses on building a complete multi-agent AI workforce using **LangChain, LangGraph and Groq LLM**.

The Sweet Crumbs Home Bakery project is upgraded with three specialized agents managed by a Supervisor.

The system handles customer enquiries, prepares orders, requests owner approval, saves confirmed orders and generates invoices.

## Topics Covered

### 1. Designing Agents from Business Problems
Identifying business problems and assigning responsibilities to specialized agents.

Three main roles:
- **Marketing:** Creates promotional posts and offers.
- **Sales & Support:** Answers customer queries and collects orders.
- **Operations:** Saves approved orders and generates invoices.

### 2. Agent Role Cards
Defined responsibilities for each agent:
- Job description
- Available tools
- State keys to read
- State keys to write
- Approval requirements
- Actions the agent must never perform

### 3. Shared-State Contract
Used `TypedDict` to define shared state between agents.

Important state keys:
- `message`
- `reply`
- `order`
- `approved`
- `invoice`
- `post`
- `done`
- `next`

Each important state key has a clearly defined writer and readers.

### 4. Project Structure
Organized the application into separate Python files:

- `tools.py` – LLM, menu, tools and order-saving functions.
- `agents.py` – Marketing, Sales, Operations and approval agents.
- `team.py` – Shared state, supervisor and LangGraph workflow.
- `app.py` – Main application and user interaction.

### 5. Supervisor Pattern
Implemented a Supervisor that coordinates all agents.

Workflow:
- Supervisor selects the next agent.
- Selected agent performs its task.
- Agent returns its result through shared state.
- Supervisor decides the next step.
- Workflow finishes when the request is completed.

### 6. Supervisor Decision Making
Combined two approaches:

- **Code-based rules:** Handle predictable situations.
- **LLM-based decisions:** Handle situations requiring judgement.

Used Pydantic structured output with a `Decision` model to restrict supervisor choices.

### 7. Recursion Limit
Implemented recursion protection to prevent infinite supervisor loops.

Important concepts:
- `recursion_limit`
- `GraphRecursionError`
- `done` list
- Safe workflow termination

### 8. Logging
Implemented Python logging to track agent activities.

Used:
- `logging.basicConfig()`
- `logging.FileHandler()`
- `logging.StreamHandler()`
- `log.info()`

Created `team.log` to record supervisor decisions and agent actions.

## Workflow Architecture

```text
                 START
                   |
              SUPERVISOR
                   |
          Select Next Agent
             /         \
       MARKETING       SALES
           |             |
       Draft Post    Customer Reply
             \         /
              SUPERVISOR
                   |
             Order Ready?
                   |
             OWNER APPROVAL
               /       \
             YES        NO
              |          |
         OPERATIONS    DECLINE
              |
       Save Order + Invoice
              |
          SUPERVISOR
              |
             FINISH
```

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM
- Pydantic
- ChromaDB
- Python-dotenv
- VS Code

## Project Structure

```text
my-ai-workforce/
│
├── app.py
├── agents.py
├── team.py
├── tools.py
├── requirements.txt
├── .env
├── .gitignore
├── team.log
│
├── data/
│   ├── orders.csv
│   └── chroma/
│
└── tests/
    └── tests.csv
```

## How to Run

Activate the virtual environment:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

## Test Scenarios

1. Customer asks about delivery → Sales & Support responds.
2. Customer places an order → Sales collects order details.
3. Owner approves the order → Operations saves it and generates an invoice.
4. Owner rejects the order → Decline agent sends a polite response.
5. Owner requests a promotional post → Marketing generates a draft.
6. Check `team.log` to verify agent execution and supervisor decisions.

## Key Learnings

- Designing specialized AI agents.
- Implementing multi-agent architecture.
- Managing communication through shared state.
- Building a Supervisor workflow using LangGraph.
- Combining code-based routing with LLM decisions.
- Preventing infinite loops using recursion limits.
- Implementing logging and error handling.
- Integrating human approval into business automation.
- Generating invoices through an Operations agent.

## Day 8 Outcome

Built a complete **Supervisor-Based Multi-Agent AI Workforce** for Sweet Crumbs Home Bakery.

The system coordinates Marketing, Sales & Support and Operations agents to handle customer enquiries, order processing, owner approval and invoice generation.


