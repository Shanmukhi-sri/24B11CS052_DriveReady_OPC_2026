
# Day 4 – AI Agent with Tools, Pydantic & Google Sheets

## Technologies Used
- Python
- LangChain
- LangChain-Groq
- Groq LLM
- Pydantic
- Google Colab
- Google Sheets
- gspread

## Features

### 1. Price Checking
The `get_price` tool checks the bakery menu and calculates the total price based on the selected item and quantity.

### 2. Opening Hours
The `is_open` tool checks the bakery's opening hours for a particular day.

### 3. Order Validation
A Pydantic `Order` model validates customer information, including:
- Customer name
- Cake item
- Quantity
- Pickup date
- Eggless preference

It also checks that the quantity is at least one and that the item belongs to the supported menu.

### 4. Google Sheets Integration
The `log_order` tool saves confirmed orders to a Google Sheet.

Each order is stored as a separate row containing the customer details and calculated total amount.

### 5. AI Agent
The LangChain agent uses the available tools to understand customer requests and perform the required actions.

It asks for missing order details instead of saving incomplete orders.

### 6. Error Handling
The project uses `try-except` blocks to handle errors and provide polite responses when the agent encounters a problem.

## Project Workflow

1. Customer sends a message.
2. The AI agent understands the request.
3. The agent selects the appropriate tool.
4. The tool checks the information or processes the order.
5. Pydantic validates the order details.
6. The confirmed order is saved to Google Sheets.
7. The agent provides a confirmation to the customer.
