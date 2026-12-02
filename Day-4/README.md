# Day 4 Task: Sweet Crumbs Home Bakery AI Order Assistant

An intelligent conversational AI order assistant built for **Sweet Crumbs Home Bakery** using LangChain, Groq LLMs, Pydantic validation, and Google Sheets (`gspread`) for real-time order logging.

## Overview
This notebook implements a bilingual (English & Telugu) customer service and order-taking agent. It answers menu pricing and store timing queries using dedicated tools and logs validated customer orders directly into a Google Sheet.

## Key Features
- **Tool-Calling Agent:** Uses `create_agent` with `ChatGroq` (`openai/gpt-oss-20b`) to dynamically call tools rather than guessing prices or hours.
- **Structured Order Validation:** Leverages Pydantic (`BaseModel`) to enforce strict schema validation on customer orders (`name`, `item`, `qty`, `date`, and `eggless` preference).
- **Automated Google Sheets Logging:** Authenticates via Google Colab (`google.colab.auth`) and appends confirmed orders directly into a `"Sweet Crumbs Orders"` spreadsheet.
- **Conversational Memory:** Maintains multi-turn conversation history so customers can ask questions and place orders naturally across multiple messages.

## Tools Implemented
| Tool | Description |
| :--- | :--- |
| `get_price(item, qty)` | Calculates total price in INR (`₹`) from the bakery menu (`plum cake`, `chocolate cake`, `cupcake`). |
| `is_open(day)` | Checks store operating hours for any given day of the week. |
| `log_order(...)` | Validates order parameters via Pydantic and appends a new row to Google Sheets. |

## Tech Stack
- **LLM:** Groq (`openai/gpt-oss-20b`) via `langchain-groq`
- **Framework:** LangChain (`create_agent`, `@tool`)
- **Validation:** Pydantic
- **Storage:** Google Sheets API (`gspread`)
- **Environment:** Google Colab