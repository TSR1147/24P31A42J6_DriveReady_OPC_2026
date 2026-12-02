# Day 8 Task: Powerproductes.com Multi-Agent AI Workforce

An upgraded, multi-agent AI workforce for **Powerproductes.com** combining tool-augmented customer sales support, ChromaDB policy RAG, automated marketing draft generation, structured order completeness verification, and Human-in-the-Loop (HITL) owner approval.

## Project Structure
```text
├── app (1).py          # Interactive CLI runner with session management, logging, and HITL resumption
├── agents.py           # Sales agent, completeness checker, marketing agent, and operations/approval nodes
└── tools.py            # Groq LLM, ChromaDB FAQ vector store, catalog pricing, specs, and CSV order logger
```

## Key Capabilities
- **Sales & Technical Spec Agent (`sales`):** Uses `create_agent` with `get_price`, `is_open`, and `search_faq` (backed by persistent ChromaDB at `data/chroma`) to answer electrical sizing questions (e.g., 10A vs. 20A MCB requirements) and quote catalog items accurately.
- **Order Completeness Guard (`checker`):** Uses structured output (`OrderCheck`) to ensure customer name, catalog item, quantity, and delivery city are all provided before triggering owner approval.
- **Marketing Copywriter (`marketing`):** Generates concise (<45 words), high-converting promotional posts for owner review without hallucinating unauthorized discounts.
- **Human-in-the-Loop Approval (`owner_approval` & `operations`):** Pauses execution via `interrupt()` for store owner sign-off, generates a formatted **Powerproductes.com Invoice**, and logs approved orders to `data/orders.csv`.
- **Production Resilience:** Includes session reset commands (`new`), recursion limit guards (`GraphRecursionError`), automatic thread rotation post-order, and file + console logging (`team.log`).

## Setup & Usage
1. Ensure dependencies are installed (`langchain`, `langchain-groq`, `langgraph`, `chromadb`, `python-dotenv`, `pydantic`) and `GROQ_API_KEY` is set in `.env`.
2. Start the workforce CLI:
   ```bash
   python "app (1).py"
   ```
3. **Commands:**
   - Enter any customer inquiry or order request naturally.
   - Prefix with `Owner:` to generate marketing copy.
   - Type `new` to reset the customer conversation thread, or `quit` to exit.