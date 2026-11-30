# Day 6 – Workflows, Planning and LangGraph

## Overview
Day 6 focuses on building structured AI workflows using **LangGraph**. The main objective is to understand how workflows and AI agents work together, implement message routing, manage shared state, and create conditional paths using LangGraph.

The implementation is based on the **Sweet Crumbs Home Bakery** case study, where customer messages are automatically classified and routed to the appropriate handler.

## Objectives
- Understand the difference between workflows and AI agents.
- Learn planning techniques: Chain-of-Thought, ReAct, and Plan-and-Execute.
- Implement a message router using Python and conditional statements.
- Understand state management using `TypedDict`.
- Build workflows using LangGraph's `StateGraph`.
- Implement nodes, edges, and conditional edges.
- Visualize workflows using Mermaid diagrams.
- Monitor execution using LangGraph streaming.
- Integrate multiple specialized AI agents into a single workflow.

## Concepts Covered

### 1. Workflows vs Agents
- **Workflow:** Follows predefined steps controlled by code.
- **Agent:** Decides which actions or tools to use at runtime.
- **Hybrid approach:** Uses workflows for fixed processes and agents for decision-making tasks.

### 2. Planning Techniques
- **Chain-of-Thought (CoT):** Thinks through a problem step by step before responding.
- **ReAct:** Follows a Think → Act → Observe cycle using tools.
- **Plan-and-Execute:** Creates a complete plan first and then executes each step.

### 3. Python Router
Implemented a basic router using structured output and `if-elif-else` conditions to classify customer messages into:
- `order` – Customers who want to place an order.
- `faq` – Customers asking about prices, timings, or policies.
- `other` – Greetings or unrelated messages.

### 4. LangGraph State Management
Created a shared state using `TypedDict`.

The `BakeryState` contains:
- `message` – Customer's input.
- `intent` – Classified message category.
- `reply` – Generated response.

Each node reads the shared state and returns only the fields it updates.

### 5. Nodes and Edges
- **Nodes:** Python functions that perform individual tasks.
- **Edges:** Define the connection between workflow steps.
- **START:** Entry point of the graph.
- **END:** Exit point of the graph.

Used `StateGraph`, `add_node()`, `add_edge()`, and `compile()` to construct the workflow.

### 6. Conditional Edges
Implemented `add_conditional_edges()` to route messages based on their classified intent.

The workflow supports three paths:
- Order → Order Agent
- FAQ → FAQ Agent
- Other → General Response

### 7. Graph Visualization and Streaming
- Used `draw_mermaid_png()` to visualize the workflow.
- Used `graph.invoke()` to execute the complete workflow and obtain the final state.
- Used `graph.stream()` with `stream_mode="updates"` to monitor individual node executions.

### 8. Specialized Agents
Integrated two focused agents into the workflow:

**FAQ Agent**
- Tools: `search_faq`, `get_price`, `is_open`
- Handles customer questions about bakery services, prices, timings, and policies.

**Order Agent**
- Tools: `get_price`, `log_order`
- Collects customer details and processes cake orders after checking the required information.

## Implementation

The project follows this workflow:

`Customer Message → Classifier → Conditional Router → Specialized Agent → Response`

The three possible routes are:

1. **FAQ:** Routes the message to the FAQ Agent.
2. **Order:** Routes the message to the Order Agent.
3. **Other:** Returns a general bakery response.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM
- Pydantic
- TypedDict
- Mermaid

## Testing
Tested the workflow with different customer messages, including:

1. "Do you deliver to my area?"
2. "I'm Ravi, book 2 eggless plum cakes for 24 Dec."
3. "Good morning!"
4. "Is the plum cake nut-free?"

Also explored ambiguous messages and Telugu-English mixed inputs to check the classifier's routing accuracy.

## Learning Outcomes
- Understood how to combine workflows with AI agents.
- Learned to create structured and conditional execution paths.
- Gained practical experience with LangGraph state management.
- Built a multi-path routing system.
- Learned to visualize and debug graph execution.
- Understood how specialized agents can work within a common workflow.

## Key Takeaway
Day 6 demonstrates how to build an organized AI system where a central workflow classifies customer requests and routes them to specialized agents. This provides the foundation for multi-agent collaboration, human approval, and supervisor-based architectures introduced in the upcoming sessions.

**Next: Day 7 – Multi-Agent Workflow with Human Approval.**
