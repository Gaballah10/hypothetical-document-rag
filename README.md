# hyde-rag

**Retrieval-Augmented Generation with HyDE (Hypothetical Document Embeddings).**

Instead of embedding the user's raw question, this project first asks an LLM to write a *hypothetical* answer, then embeds that answer to search the vector store. The result is often better retrieval for short, vague, or under-specified queries.

---

## Table of Contents

- [How HyDE Works](#how-hyde-works)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Evaluation](#evaluation)
- [Roadmap](#roadmap)
- [References](#references)
- [Contributing](#contributing)
- [License](#license)

---

## How HyDE Works

Standard RAG embeds the **query** and looks for similar document chunks. The problem: a short question and a long, detailed passage often live in different regions of embedding space.

HyDE closes that gap:

1. **Generate**: an LLM writes a hypothetical document that answers the query (it may contain inaccuracies, and that's fine).
2. **Embed**: the hypothetical document is embedded instead of the query.
3. **Retrieve**: the embedding is used to find the real, most similar chunks in your corpus.
4. **Answer**: the retrieved real documents are passed to the LLM as context to produce the final grounded answer.

The hypothetical document acts as a bridge: it looks like a real answer, so it lands near real answers in vector space.

## Features

- HyDE query transformation with a configurable prompt
- Baseline (vanilla) RAG for side-by-side comparison
- Pluggable LLM and embedding providers
- Support for multiple vector stores
- Document ingestion: chunking, embedding, indexing
- Simple CLI and Python API
- Evaluation scripts to compare HyDE vs. standard retrieval

## Architecture

```mermaid
flowchart LR
    Q[User Query] --> H[LLM: generate hypothetical document]
    H --> E[Embedding model]
    E --> V[(Vector store)]
    V --> R[Top-k real chunks]
    R --> G[LLM: generate final answer]
    Q --> G
    G --> A[Answer]
```


## References

- Gao, L., Ma, X., Lin, J., Callan, J. (2022). *Precise Zero-Shot Dense Retrieval without Relevance Labels.* [arXiv:2212.10496](https://arxiv.org/abs/2212.10496)

