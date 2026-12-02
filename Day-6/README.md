# Day 6 Task: Multi-Agent E-Commerce Customer Support Graph (LangGraph)

An intent-driven customer support workflow built with **LangGraph**, **ChromaDB**, and **LangChain**. Customer queries are automatically classified and routed to specialized sub-agents for FAQ resolution, product catalog checks, and order creation.

## Architecture & Workflow
```text
[START] ──> [classify] ──┬── (intent: "order") ──> [order_agent] ──> [END]
                         ├── (intent: "faq")   ──> [faq_agent]   ──> [END]
                         └── (intent: "other") ──> [other_node]  ──> [END]
```

## Key Components
- **Structured Intent Classifier (`classify_node`):** Uses `llm.with_structured_output(IntentRoute)` to categorize incoming messages into `order`, `faq`, or `other`.
- **FAQ Agent (`faq_node`):** Backed by an in-memory **ChromaDB** vector collection (`ecommerce_faq`) to retrieve store policies on shipping, returns, cancellations, and payments.
- **Order Agent (`order_node`):** Equipped with inventory tools (`check_product` and `create_order`) to verify SKU stock levels, deduct inventory, and generate order IDs (`ORD-1001+`).
- **General Chat Handler (`other_node`):** Handles greetings and general inquiries politely.

## Tools Implemented
- `search_faq(query)`: Semantic search over store policy documents in ChromaDB.
- `check_product(sku_or_name)`: Looks up real-time price and stock count by SKU (`SKU-101`, `SKU-204`, `SKU-309`) or product name.
- `create_order(sku, quantity, customer_email)`: Validates stock availability, updates inventory, and logs the order.

## Tech Stack
- **Orchestration:** LangGraph (`StateGraph`, conditional edges)
- **LLM:** Groq (`openai/gpt-oss-120b`) via `langchain-groq`
- **Vector Database:** ChromaDB
- **Schema & State:** TypedDict, Pydantic