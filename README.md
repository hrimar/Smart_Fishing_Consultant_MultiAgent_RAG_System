# Smart Fishing Consultant

## AI-Powered Multi-Agent Fishing Advisor
Smart Fishing Consultant is a LangGraph-based multi-agent system that provides freshwater predator fishing lure recommendations using Retrieval-Augmented Generation (RAG), specialized AI agents, inventory validation and Human-In-The-Loop review.

The system evaluates fishing conditions such as target species, season, location and water clarity and recommends suitable lure types and available products.

---

# Features
- Multi-Agent Architecture using LangGraph
- Retrieval Augmented Generation (RAG)
- Chroma Vector Database
- PDF Knowledge Base
- Inventory Validation Tool
- Human-In-The-Loop Review
- Memory Checkpointing
- OpenRouter Integration
- Structured Outputs with Pydantic

---

# Supported Species
The knowledge base currently supports:
- Northern Pike (Esox Lucius)
- European Perch (Perca Fluviatilis)
- Zander (Sander Lucioperca)
- Wels Catfish (Silurus Glanis)
- Chub (Squalius Cephalus)
- Asp (Leuciscus Aspius)

---

# Project Architecture
```text
START
  ↓
Fishing Knowledge Agent
  ↓
Fishing Strategy Agent
  ↓
Inventory Tool
  ↓
Quality Reviewer Agent
  ↓
Human Review
  ↓
Approve → END
Reject → END
Revise → Strategy Agent
```

---

# Agents

## Fishing Knowledge Agent

Responsibilities:
- Searches the Chroma vector database
- Retrieves relevant fishing knowledge
- Enriches the state with contextual information

Input:
- User Query

Output:
- Retrieved Context

---

## Fishing Strategy Agent

Responsibilities:
- Analyzes retrieved fishing knowledge
- Determines the most suitable lure categories
- Produces structured recommendations

Input:
- User Query
- Retrieved Context
- Optional Revision Request

Output:
- Recommended Lure Types
- Strategy Explanation

---

## Quality Reviewer Agent

Responsibilities:
- Reviews the strategy output
- Validates available products
- Produces the final recommendation

Input:
- Strategy Explanation
- Available Products
- Revision Request

Output:
- Final Recommendation
- Review Notes

---

# Tools

## Inventory Tool
The inventory tool matches recommended lure categories against available products.

Returns:
- Product Name
- Lure Type
- Price
- Stock Availability

Example:
```python
{
    "name": "Strike Pro Buster Jerk",
    "type": "Jerkbait",
    "stock": 5,
    "price": 18.90
}
```

---

# Knowledge Sources

## Predator Fishing Knowledge Base
Contains:
- Fish species
- Lure types
- Seasonal behaviour
- Water clarity recommendations
- Water temperature guidance

---

## Freshwater Predator Fishing Field Guide
Contains:
- Fishing strategies
- Seasonal patterns
- Reservoir tactics
- River tactics
- Decision frameworks

---

# RAG Pipeline

```text
PDF Documents
        ↓
PyPDFLoader
        ↓
Metadata Enrichment
        ↓
RecursiveCharacterTextSplitter
        ↓
Embeddings
        ↓
Chroma Vector Store
        ↓
Retriever
        ↓
AI Agents
```

---

# Vector Store Configuration

Embedding Model:
```text
sentence-transformers/all-MiniLM-L6-v2
```

Chunking Strategy:
```python
chunk_size = 1000
chunk_overlap = 200
```

Retriever Configuration:
```python
search_kwargs = {
    "k": 5
}
```

---

# LLM Configuration

Provider:
```text
OpenRouter
```

Model:
```text
deepseek/deepseek-chat-v3
```

Temperature:
```python
0.2
```

---

# State Design
Instead of using a generic messages array, the project uses a strongly typed state.

Benefits:
- Better readability
- Easier debugging
- Explicit data flow between agents

State Properties:
- user_query
- retrieved_context
- recommended_lure_types
- strategy_explanation
- available_lures
- review_notes
- final_recommendation
- human_decision
- revision_request

---

# Human In The Loop
The workflow supports three human decisions:

## Approve
Accept the recommendation and finish the workflow.

## Reject
Reject the recommendation and finish the workflow.

## Revise
Provide additional guidance and execute the strategy workflow again.

Example:
```text
Focus on fishing near vegetation.
```

---

# Test Scenarios
Implemented scenarios:
1. Pike - Autumn - Reservoir
2. Asp - Summer - River
3. Zander - Night Fishing
4. Chub - Clear River
5. Human Revision Workflow

---

# Technology Stack
- Python
- Google Colab
- LangChain
- LangGraph
- ChromaDB
- HuggingFace Embeddings
- OpenRouter
- DeepSeek Chat V3
- Pydantic

---

# Future Improvements
- Persistent Chroma Storage
- Metadata Filtering
- Inventory Ranking
- Price-Based Recommendations
- Additional Predator Species
- Advanced Revision Routing

---

# Educational Goals
This project was developed as a final course project for:

**AI Agents & Integrations for Developers**

The goal of the project is to demonstrate practical usage of:
- RAG
- Agent Workflows
- LangGraph
- Tool Calling
- Human-In-The-Loop Systems
- AI Orchestration Patterns