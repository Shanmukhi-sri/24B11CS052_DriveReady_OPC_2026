
# Day 8 – Multi-Agent AI Workforce with Supervisor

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



