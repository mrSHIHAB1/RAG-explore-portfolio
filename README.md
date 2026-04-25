# M.R. Shihab's RAG System

A Retrieval-Augmented Generation (RAG) system built using LangChain, ChromaDB Cloud, and OpenRouter API. This system enables intelligent question-answering based on the content of M.R. Shihab's personal website (https://www.mrshihab.xyz/).

## Project Structure

```
portfolio-rag/
├── notebooks/
│   ├── RAG.ipynb                 # Main notebook with complete RAG implementation
│   
├── data/
│   └── sample_data.txt           # Reference data
├── src/                          # Optional:  for production use
├── README.md                     # This file
├── requirements.txt              # Python dependencies
└── .gitignore                    # Git ignore rules
```

## System Architecture

### 1. Data Loading
- Loads content from M.R. Shihab's personal website using `WebBaseLoader`
- Supports any URL-based content source

### 2. Preprocessing
- Uses `RecursiveCharacterTextSplitter` to chunk text into manageable pieces
- Configurable chunk size and overlap for optimal retrieval

### 3. Embedding & Storage
- Generates embeddings using `SentenceTransformerEmbeddings` (all-MiniLM-L6-v2 model)
- Stores embeddings in ChromaDB Cloud for persistent, scalable retrieval

### 4. RAG Chain
- Retriever: Fetches relevant document chunks based on queries
- Prompt Template: Formats context and queries for the LLM
- LLM: Uses OpenRouter API with GPT-OSS-120B model
- Output Parser: Formats LLM responses as clean text

## Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
- OpenRouter API Key
- ChromaDB Cloud credentials (API Key, Tenant ID, Database name)

### Installation

1. Clone or navigate to this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up environment variables (create `.env` file):
   ```
   OPENAI_API_KEY=your_openrouter_api_key
   CHROMADB_API_KEY=your_chromadb_api_key
   CHROMADB_TENANT_ID=your_tenant_id
   CHROMADB_DATABASE=rag
   ```

4. Open the notebook:
   ```bash
   jupyter notebook notebooks/RAG.ipynb
   ```

## Usage

The RAG system workflow:

1. **Load Website Content**: WebBaseLoader fetches content from the specified URL
2. **Chunk Text**: RecursiveCharacterTextSplitter breaks content into manageable pieces
3. **Generate Embeddings**: SentenceTransformerEmbeddings converts text to numerical vectors
4. **Store in Vector DB**: ChromaDB Cloud persists embeddings for retrieval
5. **Query**: Submit natural language questions
6. **Retrieve**: System fetches relevant document chunks
7. **Generate Response**: LLM uses context to provide accurate answers

### Example Query

```python
query = "What are M.R. SHIHAB's main focus areas?"
response = rag_chain.invoke(query)
print(response)
```

## Features

- **Web-Based Content Loading**: Fetch and process content directly from URLs
- **Semantic Search**: Find relevant information using embeddings
- **Context-Aware Responses**: LLM generates answers based on retrieved context
- **Cloud Vector Storage**: Persistent, scalable document storage with ChromaDB Cloud
- **Flexible LLM Integration**: Easy to swap different models via OpenRouter API
- **Production Ready**: Uses industry-standard tools and best practices

## Technologies Used

- **LangChain**: Orchestrate LLM workflows and chains
- **ChromaDB Cloud**: Manage vector embeddings at scale
- **Sentence Transformers**: Generate semantic embeddings
- **OpenRouter API**: Access various LLM models
- **WebBaseLoader**: Load content from URLs
- **Jupyter Notebooks**: Interactive development environment

## API Configuration

### OpenRouter
- **Endpoint**: https://openrouter.ai/api/v1
- **Model**: openai/gpt-oss-120b:free (free tier available)
- **Authentication**: Bearer token via API key

### ChromaDB Cloud
- **Authentication**: API key, tenant ID, database name
- **Collection**: my_documents_collection
- **Embeddings**: all-MiniLM-L6-v2

