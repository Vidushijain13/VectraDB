# VectraDB — Vector Database Engine in C++

A vector database built from scratch in C++ with a full RAG pipeline powered by a local LLM via Ollama.  
Every algorithm implemented from scratch — no external vector libraries.

**Built by [Vidushi Jain](https://github.com/Vidushijain13)**

---

## Features

- **3 Search Algorithms** — HNSW, KD-Tree, Brute Force with live benchmark comparison
- **3 Distance Metrics** — Cosine, Euclidean, Manhattan
- **RAG Pipeline** — Paste documents → embed with Ollama → ask questions → get AI answers
- **PCA Scatter Plot** — Live 2D visualization of semantic clusters
- **Full REST API** — Insert, search, delete, benchmark endpoints

---

## Setup

**Requirements:** MSYS2 (GCC 13+), Git, Ollama

```powershell
# 1. Pull AI models
ollama pull nomic-embed-text
ollama pull llama3.2

# 2. Clone and compile
git clone https://github.com/Vidushijain13/VectraDB.git
cd VectraDB
g++ -std=c++17 -O2 main.cpp -o db -lws2_32

# 3. Run
.\db.exe
```

Open **http://localhost:8080**

---

## How the RAG Pipeline Works

```
Your Text → Ollama (embed) → HNSW Index → Semantic Search → Ollama (llama3.2) → Answer
```

---

## Project Structure

```
VectraDB/
├── main.cpp     ← C++ backend: algorithms, REST API, RAG
├── httplib.h    ← Single-header HTTP server
└── index.html   ← Frontend: scatter plot, chat UI, benchmark
```

---

## License
MIT