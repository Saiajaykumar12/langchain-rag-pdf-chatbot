# RAG PDF Chatbot — LangChain + OpenAI (Notebook Walkthrough)

A step-by-step notebook implementation of a RAG pipeline for PDF Q&A.
Built as the foundation for the
[Education RAG Chatbot](https://github.com/Saiajaykumar12/education-rag-chatbot)
— a deployed Streamlit app using the same architecture.

## What This Covers

This notebook breaks down each stage of a RAG pipeline individually,
making it easier to understand, debug, and modify each component:

| Notebook | What It Covers |
|----------|---------------|
| `rag_load_document.ipynb` | PDF loading, text splitting, chunk inspection |
| `rag_based_pdf_qna_bot.ipynb` | Embedding, vector store, retrieval chain, Q&A |

## RAG Pipeline
PDF Document
↓
PyPDFLoader — extract raw text
↓
RecursiveCharacterTextSplitter — chunk into segments
↓
OpenAI Embeddings — convert chunks to vectors
↓
FAISS Vector Store — index for similarity search
↓
User Question → similarity search → top-k chunks retrieved

## Project Structure
langchain-rag-pdf-chatbot/

├── rag_load_document.ipynb      # Stage 1: document loading and chunking

├── rag_based_pdf_qna_bot.ipynb  # Stage 2: full RAG Q&A pipeline

├── rag_agent.py                 # Script version of the pipeline

├── data_science_syllabus.pdf    # Sample document for testing

├── requirements.txt

└── README.md
## Setup

```bash
git clone https://github.com/Saiajaykumar12/langchain-rag-pdf-chatbot
cd langchain-rag-pdf-chatbot
pip install -r requirements.txt
```

Add your OpenAI API key to `.env`:
OPENAI_API_KEY=your_key_here
Then open either notebook in Jupyter and run cell by cell.

## Key Concepts Demonstrated

- **Chunking strategy** — why chunk size and overlap matter for retrieval quality
- **Embedding vs. generation models** — different models for different tasks
- **Similarity search** — how FAISS finds relevant context from thousands of chunks
- **Prompt engineering** — how the retrieved context is injected into the LLM prompt

## Related

→ [Education RAG Chatbot](https://github.com/Saiajaykumar12/education-rag-chatbot)
— deployed Streamlit version of this pipeline with multi-PDF support,
chat history, and source citation UI
