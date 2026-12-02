# Day 7 Task: Powerproductes.com Human-in-the-Loop (HITL) Order Workflow

A modular Python CLI application for **Powerproductes.com** (electrical & appliances store) featuring **Human-in-the-Loop (HITL)** approval via LangGraph `interrupt()` and persistent thread checkpointing.

## Project Structure
```text
├── app.py              # CLI entry point handling user input and owner interrupt resumption
├── graph.py            # LangGraph state machine, Pydantic order extractor, and HITL nodes
├── tools.py            # Groq LLM setup, INR catalog, electrical safety specs, and CSV logger
└── requirements.txt    # Project dependencies
```

## Workflow & Architecture
```text
[START] ──> [sales] ──> [owner_approval (interrupt)] ──┬── (approved) ──> [operations] ──> [END]
                                                       └── (declined) ──> [decline]    ──> [END]
```

1. **Sales & Quote Extraction (`sales`):** Parses natural-language customer messages into a strict `Order` Pydantic schema, maps exact catalog SKUs, attaches electrical safety notes (e.g., required MCB ratings), and calculates the INR total.
2. **Owner Approval Gate (`owner_approval`):** Pauses graph execution using LangGraph's `interrupt()` and `InMemorySaver` checkpointer, prompting the store owner in the terminal (`yes / no`) before finalizing any order.
3. **Operations / Decline (`operations` / `decline`):** Resumes via `Command(resume=...)`. Approved orders are persisted to `data/orders.csv`; declined orders trigger a polite follow-up message.

## Setup & Execution
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure your `.env` file with your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```
3. Run the application:
   ```bash
   python app.py
   ```