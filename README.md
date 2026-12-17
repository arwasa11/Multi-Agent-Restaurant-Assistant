# Intelligent Multi-Agent Restaurant Assistant

**Course:** Advanced Agentic AI Systems Engineering  

## Project Overview

Intelligent Multi-Agent Restaurant Assistant is a conversational restaurant ordering system built using a multi-agent architecture. It integrates LangGraph for workflow orchestration, ChatGroq for natural language understanding, and Retrieval-Augmented Generation (RAG) for retrieving menu information from ChromaDB.

Menu information is extracted from a PDF using Tesseract OCR and indexed using multilingual embeddings. SQLite manages current prices, item availability, and confirmed orders.

Specialized agents coordinate menu retrieval, customer interaction, availability checking, recommendations, order validation, and fulfillment. A web interface allows customers to browse the menu, modify orders, and explicitly confirm purchases.

## Problem Definition

Traditional restaurant ordering systems often require customers to search menus manually or rely on staff for recommendations, ingredient information, and availability checks. During busy periods, this can lead to delays, misunderstandings, and ordering errors.

The system lets customers explore menu items, request recommendations, modify orders, and confirm purchases. Specialized agents separate these tasks to improve modularity and reliability.

### Target Users

- Restaurant customers seeking an interactive ordering experience.
- Restaurant staff receiving confirmed orders.
- Restaurant managers seeking to streamline the ordering process.

## Project Structure

| Component | Description |
| --- | --- |
| `notebooks/` | Main implementation of agents, the RAG pipeline, and the LangGraph workflow. |
| `data/` | Original menu PDF, extracted menu records, and SQLite database. |
| `vector_store/` | Persistent ChromaDB database for semantic menu retrieval. |
| `web/` | Customer-facing web interface and Flask integration. |
| `reports/` | Final project documentation. |
| `README.md` | Project overview, architecture, setup, and usage guidance. |

## Architecture Diagram

```mermaid
flowchart TD
    U[Customer] --> W[Web Interface]
    W --> L[LangGraph Orchestration]
    L --> A[Specialized Agents]
    A --> R[Menu Retrieval and RAG]
    R --> C[(ChromaDB)]
    A --> G[ChatGroq]
    A --> S[(SQLite)]
    A --> L
    L --> W
    P[Menu PDF] --> O[Tesseract OCR]
    O --> E[Menu Preparation and Embeddings]
    E --> C
    E --> S
```

### Architecture Components

| Component | Responsibility |
| --- | --- |
| Web Interface | Menu browsing and interactive customer chat. |
| LangGraph | Agent execution and conditional routing. |
| Menu Retrieval Agent | Retrieves relevant menu information from ChromaDB. |
| Customer Interaction Agent | Interprets messages and order modifications. |
| Availability Agent | Checks item availability in SQLite. |
| Recommendation Logic | Filters retrieved items for relevant, available suggestions. |
| Order Validation Agent | Validates items, quantities, and totals. |
| Order Fulfillment Agent | Saves confirmed orders to SQLite. |
| ChatGroq | LLM-based language understanding. |
| ChromaDB | Stores menu embeddings and supports semantic retrieval. |
| SQLite | Stores menu prices, availability, and orders. |

### Architecture Layers

- Presentation Layer — customer-facing web interface.
- Orchestration Layer — LangGraph workflow coordination.
- Agent Layer — specialized agents and order-processing logic.
- Retrieval Layer — RAG, multilingual embeddings, and ChromaDB.
- Data Layer — SQLite and PDF-derived menu information.

## Workflow Diagram

```mermaid
flowchart TD
    A[Customer Message] --> B{Confirmation?}
    B -->|No| C[Menu Retrieval]
    C --> D[Customer Interaction]
    D -->|Order update| E[Availability Check]
    D -->|Recommendation| F[Recommendation Logic]
    D -->|Other response| H[Display Response]
    E -->|Available| G[Order Validation]
    E -->|Unavailable| F
    F --> H
    G --> H
    H -->|Next message| A
    B -->|Yes| I{Valid order awaiting confirmation?}
    I -->|Yes| J[Order Fulfillment]
    I -->|No| K[Confirmation Error]
    J --> H
    K --> H
```

### Workflow Explanation

| Step | Component | Responsibility |
| --- | --- | --- |
| 1 | Customer Interface | Receives the customer's message. |
| 2 | Entry Routing | Determines whether the message is a confirmation or a new request. |
| 3 | Menu Retrieval Agent | Retrieves relevant menu items through semantic search. |
| 4 | Customer Interaction Agent | Interprets intent and identifies items or modifications. |
| 5 | Availability Agent | Checks item availability in SQLite. |
| 6 | Recommendation Logic | Suggests relevant, available alternatives when requested or needed. |
| 7 | Order Validation Agent | Validates identifiers, quantities, and the total. |
| 8 | Human Confirmation | Lets the customer review, modify, or confirm the order. |
| 9 | Order Fulfillment Agent | Rechecks and saves the confirmed order. |
| 10 | Customer Response | Displays summaries, suggestions, or confirmation messages. |

### Conditional Routing

- Order requests proceed to availability checking and validation.
- Recommendation requests retrieve and filter relevant menu items.
- Unavailable items route to recommendation logic.
- Invalid orders return a correction message.
- Valid confirmations proceed to fulfillment; invalid confirmations are rejected.

### Conversational Interaction

```text
Customer: I want two BBQ Chicken Pizzas.
Assistant: 2 x BBQ Chicken Pizza = 84 SAR
           Please confirm your order.
Customer: Add one water.
Assistant: 2 x BBQ Chicken Pizza = 84 SAR
           1 x Water = 3 SAR
           Total: 87 SAR
Customer: Confirm
Assistant: Your order has been confirmed. Total: 87 SAR.
```

### State Management

The shared `RestaurantState` contains the customer message, session ID, retrieved menu items, order items, total, validation status, confirmation status, and execution logs. Nodes return updates to the state. The interface retains it between messages and invokes the graph again for each message.

### Human-in-the-Loop

The customer must explicitly confirm the order after reviewing the summary. The fulfillment agent rechecks the order before saving it in SQLite.

## Agents and Their Roles

| Agent | Responsibility | Technology |
| --- | --- | --- |
| Menu Retrieval Agent | Retrieves relevant menu items using semantic search. | ChromaDB, Hugging Face |
| Customer Interaction Agent | Interprets messages, intent, and order modifications. | ChatGroq |
| Availability Agent | Checks current item availability. | SQLite |
| Recommendation Logic | Filters retrieved items for suitable, available alternatives. | RAG, SQLite |
| Order Validation Agent | Validates IDs and quantities, checks consistency, and calculates totals. | Python, SQLite |
| Order Fulfillment Agent | Rechecks confirmed orders, prevents duplicate submissions, and saves order details. | SQLite |

### Agent Coordination

LangGraph coordinates nodes through shared state. For two BBQ Chicken Pizzas, the retrieval agent finds the item, the interaction agent identifies the quantity, availability is checked, and validation calculates the total. After customer confirmation, fulfillment saves the order.

## Technologies & AI Tools Used

| Technology | Purpose |
| --- | --- |
| Python | Agents, data processing, and application logic. |
| LangGraph | Conditional routing and shared state management. |
| LangChain | Document representations, embeddings, and retrieval integrations. |
| ChatGroq | LLM-based message interpretation and response generation. |
| RAG | Grounds responses in retrieved menu information. |
| ChromaDB | Stores embeddings, documents, and metadata. |
| Hugging Face | Provides the multilingual embedding model. |
| Tesseract OCR | Extracts text from the scanned menu PDF. |
| PyMuPDF | Renders PDF pages as images for OCR. |
| SQLite | Stores menu items, availability, and confirmed orders. |
| Flask | Connects the web interface to Python. |
| HTML, CSS, JavaScript | Implements the interactive menu and chat interface. |
| Google Colab | Development and testing environment. |

### AI Models

| Model | Role |
| --- | --- |
| `openai/gpt-oss-120b` via Groq | Intent recognition, order interpretation, and conversational responses. |
| `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | Converts menu text and queries into semantic embeddings. |

## RAG Pipeline

1. **Document Extraction** — Extract menu text from the PDF using Tesseract OCR.
2. **Data Preparation** — Clean and organize menu information into records.
3. **Chunking** — Represent each menu item as an independent document.
4. **Embedding Generation** — Convert documents into 384-dimensional vectors.
5. **Vector Storage** — Store embeddings and metadata in ChromaDB.
6. **Semantic Retrieval** — Retrieve relevant menu items for customer queries.
7. **Response Processing** — Use retrieved information for recommendations and interaction.

### Database Integration

ChromaDB supports semantic menu retrieval and recommendations. SQLite manages structured menu data, prices, availability, and confirmed order transactions.

## Installation and Setup

The project was developed in Google Colab. Install the Python dependencies used by the notebook and ensure Tesseract OCR is installed.

```bash
pip install langchain langgraph langchain-groq langchain-chroma langchain-huggingface sentence-transformers pymupdf pytesseract pillow flask pandas
```

On Colab, install Tesseract with `!apt-get install -y tesseract-ocr`. Add your Groq API key to Colab Secrets as `GROQ_API_KEY` and grant the notebook access. Keep the key out of GitHub.

## How to Run

1. Open the project notebook in Google Colab.
2. Run the setup and model initialization cells.
3. Run the PDF extraction, menu preparation, embedding, and ChromaDB storage cells.
4. Initialize SQLite tables and run the agent definitions.
5. Build and compile the LangGraph workflow.
6. Run the tests and launch the web interface using the notebook's web cell.
7. Browse the menu, add items, review the order, and confirm it.

## Future Improvements

- Add Reflection and Self-Critique.
- Strengthen security guardrails.
- Support multiple restaurant tables.
- Integrate a real kitchen management system.
- Add customer complaint handling.



SDAIA Academy GitHub Repository Link:   https://github.com/SDAIAAcademy


