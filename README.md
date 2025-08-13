# 📄 Embeddings & Chunking with LlamaIndex + Gemini

This project was developed during my **internship at [Outamation](https://www.outamation.com/)**.  
It demonstrates how to process and query custom text data using **LlamaIndex** with **Google’s Gemini LLM**, focusing on **text chunking** and **embeddings** to power semantic search and domain-specific Q&A systems.

---

## 🚀 Overview

The notebook walks through:

- **Text Chunking**  
  Splitting documents into smaller parts for LLM processing and vector database compatibility.  
  - Fixed-length  
  - Overlapping  
  - Semantic (meaning-based)  

- **Text Embeddings**  
  Converting text into numerical vectors that capture meaning, enabling semantic similarity search.

- **Vector Store Integration**  
  Storing embeddings in **ChromaDB** for fast retrieval.

- **Querying with Gemini**  
  Using Google’s Gemini LLM for intelligent question answering over the indexed data.

---

## 🛠️ Tech Stack

- **[LlamaIndex](https://www.llamaindex.ai/)**
- **Google Gemini 1.5 Flash**
- **[ChromaDB](https://www.trychroma.com/)**
- **Hugging Face Embedding Models** (`MiniLM-L6-v2`, `MPNet-base-v2`)
- **Python** (`pandas`, `matplotlib`, `sentence-transformers`)

---
## 📊 Key Features

- Compare **chunking strategies** with visualizations.
- Evaluate **embedding models** for speed vs. dimensionality.
- Visualize **semantic similarity** with heatmaps.
- Build and query a **vector database** for semantic search.
- Retrieve relevant chunks with **similarity scoring**.
## 📈 Example Workflow

1. **Prepare Documents** – Load and preprocess text data.  
2. **Chunking** – Choose between fixed, overlapping, or semantic chunking.  
3. **Embedding** – Encode text using Hugging Face models.  
4. **Indexing** – Store embeddings in ChromaDB.  
5. **Query** – Use Gemini LLM to retrieve and answer questions.

---

## 🏢 Internship Context

This project served as a practical exploration of **retrieval-augmented generation (RAG)** pipelines and modern LLM integration for enterprise search solutions.

---

## 📜 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
