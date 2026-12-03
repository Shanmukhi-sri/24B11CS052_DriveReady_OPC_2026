
# Day 7 – Multi-Agent Systems & Human-in-the-Loop Approval

## Overview
Day 7 focuses on building a multi-agent workflow using **LangGraph** and moving the project from Google Colab to VS Code.

The main objective is to divide business responsibilities between agents and introduce human approval before performing important operations.

**Case Study:** Sweet Crumbs Home Bakery

## Topics Covered

### 1. From Google Colab to VS Code
- Moving Python code from notebooks into separate `.py` files.
- Running applications through the VS Code terminal.
- Managing dependencies using `requirements.txt`.
- Managing API keys using `.env`.

### 2. Project Setup and Virtual Environment
- Creating a Python virtual environment using `venv`.
- Installing dependencies.
- Using `.gitignore` to protect sensitive files.
- Understanding project structure.

### 3. When to Split an Agent
An agent should be split when:
- It has too many tools.
- Different tasks require different rules.
- Different permissions are required.
- Human approval is necessary.
- Testing and maintenance become difficult.

### 4. Multi-Agent Communication Through State
Agents communicate through shared state rather than directly calling each other.

Example:
- Sales & Support prepares an order.
- The order is stored in shared state.
- Operations reads the order and performs the required action.

### 5. Checkpoints in LangGraph
- Checkpoints save graph state after every step.
- `InMemorySaver()` stores checkpoints in memory.
- `thread_id` identifies a particular execution.
- Checkpoints allow paused workflows to resume.

### 6. Human-in-the-Loop
Human approval is required before:
- Confirming and saving orders.
- Giving discounts.
- Sending invoices.
- Publishing social media offers.

This prevents important actions from happening without authorization.

### 7. Interrupt and Resume
LangGraph provides `interrupt()` to pause execution and wait for human input.

Important concepts:

- `interrupt()` – pauses graph execution.
- `Command(resume="yes")` – resumes execution with the human's decision.
- `thread_id` – identifies the paused execution.
- `checkpointer` – saves the graph state.

### 8. Approval Workflow

The workflow contains four nodes:

1. **Sales:** Prepares the customer order.
2. **Owner Approval:** Waits for approval.
3. **Operations:** Saves the approved order.
4. **Decline:** Sends a polite response if rejected.

Workflow:

`START → Sales → Owner Approval`

- Yes → Operations → END
- No → Decline → END

## Project Structure

```text
my-ai-workforce/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
├── .env
├── .gitignore
│
├── data/
│   └── orders.csv
│
└── tests/
    └── tests.csv
```

