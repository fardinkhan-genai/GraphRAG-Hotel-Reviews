# GraphRAG Hotel Reviews with Neo4j and Azure OpenAI

> A portfolio project demonstrating how unstructured hotel reviews can be transformed into a knowledge graph and queried using natural language.

## Overview

This project implements a simple **Graph Retrieval-Augmented Generation (GraphRAG)** workflow using **Azure OpenAI** and **Neo4j Aura**.

Instead of relying only on text retrieval, the project extracts entities and relationships from hotel reviews, stores them as a graph, converts user questions into Cypher queries, retrieves structured graph context, and finally asks an LLM to produce a natural-language answer.

## Architecture

```text
Hotel Review Text
       │
       ▼
Azure OpenAI
NER + Relationship Extraction
       │
       ▼
Entities + Relationships
       │
       ▼
Azure OpenAI
Cypher Generation
       │
       ▼
Neo4j Aura
Knowledge Graph
       │
       │  Natural-language question
       ▼
Azure OpenAI
Cypher Retrieval Generation
       │
       ▼
Neo4j
Graph Context / Records
       │
       ▼
Azure OpenAI
Final Answer Generation
       │
       ▼
Human-readable Answer
```

## What the project demonstrates

- Named Entity Recognition and relationship extraction with an LLM
- Ontology-constrained information extraction
- Knowledge graph construction with Neo4j
- Cypher query generation with an LLM
- Natural-language-to-graph querying
- Retrieval of structured context from a graph database
- LLM-based answer generation grounded in retrieved graph data
- Environment-variable based configuration for API credentials

## Graph schema

The notebook uses the following entity types:

- `Hotel`
- `Location`
- `Facilities`
- `CustomerType`
- `Reviewer`

Relationships:

- `Hotel -[:is_located_in]-> Location`
- `Hotel -[:has_facilities]-> Facilities`
- `Hotel -[:has_customers]-> CustomerType`
- `Hotel -[:has_reviewer]-> Reviewer`

## Example questions

The notebook demonstrates natural-language questions such as:

- Which hotels are visited by businessmen?
- Which hotels have the best facility?
- Which customer has given the best review about The Creek Hotel?

The exact answer depends on the data loaded into the Neo4j graph.

## Project structure

```text
GraphRAG-Hotel-Reviews/
│
├── GraphRAG-Hotel-Reviews.ipynb   # Main end-to-end notebook
├── reviews/                        # Hotel review text files
├── .env.example                    # Environment-variable template
├── .gitignore                      # Prevents secrets and local files from being committed
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

## Prerequisites

Before running the notebook, you need:

1. Python 3.10 or compatible Python environment
2. An Azure OpenAI resource and deployed model
3. A Neo4j Aura database
4. The hotel review text files used by the notebook

## Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd GraphRAG-Hotel-Reviews
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env` and fill in your own credentials.

```text
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_KEY=
GPT_ENGINE=
api_version=
NEO4J_USERNAME=
NEO4J_PASSWORD=
NEO4J_URI=
```

**Never commit `.env` to GitHub.**

### 5. Add the review data

Place the required review text files inside the `reviews/` directory. The notebook currently reads files named like `201801.txt`, `201802.txt`, `201803.txt`, `201804.txt`, and `201805.txt`.

### 6. Run the notebook

Open the notebook in VS Code or Jupyter and execute the cells in order.

## How the pipeline works

### 1. Load configuration

The notebook loads Azure OpenAI and Neo4j configuration from environment variables using `python-dotenv`.

### 2. Extract entities and relationships

Each hotel review is sent to Azure OpenAI with a predefined ontology. The model identifies entities such as hotels, locations, facilities, customer types, and reviewers, and returns their relationships.

### 3. Generate Cypher

The extracted relationships are passed to Azure OpenAI, which generates Cypher statements for creating the corresponding Neo4j nodes and relationships.

### 4. Build the graph

The generated Cypher statements are executed against Neo4j Aura to construct the knowledge graph.

### 5. Convert questions into Cypher

A user can ask a question in natural language. Azure OpenAI generates a Cypher query based on the graph schema.

### 6. Retrieve graph context

The Cypher query is executed against Neo4j and the returned records become the structured retrieval context.

### 7. Generate the final answer

Azure OpenAI receives the original question and retrieved records and generates a user-friendly response.

## Important security note

The repository must not contain:

- Azure OpenAI API keys
- Neo4j passwords
- `.env` files
- Other private credentials

Use `.env.example` only as a template.

## Current project scope

This is intentionally a **simple educational GraphRAG implementation**. It demonstrates the core architecture clearly rather than attempting to provide a production-grade framework.

## Limitations

- LLM-generated Cypher can require validation before execution.
- The ontology is manually defined for the hotel-review domain.
- The example pipeline processes a fixed set of review files.
- The graph schema is domain-specific.
- Production systems should add stronger query validation, error handling, observability, and access controls.

## Future improvements

Possible next steps include:

- Add Cypher validation before execution
- Replace repeated file-reading cells with a reusable ingestion function
- Add graph visualization screenshots
- Add automated tests
- Add a Streamlit interface
- Add hybrid vector + graph retrieval
- Add source-document references to generated answers
- Add better handling for duplicate entities and relationships
- Add logging and structured error handling

## Learning outcome

This project helped me understand how **LLMs, knowledge graphs, Cypher, and retrieval-augmented generation can work together** to answer questions using structured relationships extracted from unstructured text.

## Author

**Fardin Khan**

Data Science & Generative AI learner

---

If you found the project useful, feel free to explore the notebook and connect with me on LinkedIn.
