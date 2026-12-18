<div align="center">

# EmbeddingGemma — In-Browser Semantic Search

**Rank documents by meaning, not keywords, with Google's EmbeddingGemma running entirely in the browser.**

[**Live demo →**](https://embedding-gemma.vercel.app)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)
![Transformers.js](https://img.shields.io/badge/Transformers.js-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)

</div>

---

## Overview

This app loads [`onnx-community/embeddinggemma-300m-ONNX`](https://huggingface.co/onnx-community/embeddinggemma-300m-ONNX) with Transformers.js and computes sentence embeddings on the client. Enter a query and the app scores every document by embedding similarity and ranks them. No backend and no API key: text never leaves the browser.

## Screenshots

![EmbeddingGemma ranking ten documents for the Red Planet query with two Mars results at the top](docs/embeddinggemma.jpg)

## Features

- **Client-side inference** with Transformers.js (no server calls after the model download)
- **Automatic fallback** across WASM and WebGPU backends and `q8` / `q4` / `fp32` precisions, so the model loads on as many devices as possible
- **Retry with exponential backoff** for model and tokenizer downloads
- **EmbeddingGemma task prompts** (`task: search result | query:` and `title: none | text:`) for better retrieval quality
- **Editable document set**: add or remove documents and re-run the ranking
- Similarity scores shown next to each ranked result

## How It Works

1. The query and documents get their EmbeddingGemma prompt prefixes.
2. The tokenizer and model produce a `sentence_embedding` for each text.
3. A single matrix multiplication gives query–document similarity scores.
4. Documents are sorted by score and displayed.

## Tech Stack

| Area | Tools |
| --- | --- |
| UI | React 19, TypeScript, Lucide icons |
| ML runtime | `@huggingface/transformers` (ONNX Runtime Web: WASM / WebGPU) |
| Model | EmbeddingGemma 300M (ONNX) |
| Build & Deploy | Vite 7, Vercel |

## Getting Started

```bash
git clone https://github.com/dogukan2201/EmbeddingGemma.git embeddinggemma-semantic-search
cd embeddinggemma-semantic-search
npm install
npm run dev
```

The first run downloads the model weights (cached by the browser afterwards).

## Project Structure

```
src/
├── services/embeddingService.ts  # Model loading, fallback, retry, similarity ranking
├── hooks/useEmbedding.ts         # React hook around the service
└── App.tsx                       # Query, document list and results UI
```

## Author

**Doğukan Öztürk** · [dogukanozturk.net](https://www.dogukanozturk.net) · [LinkedIn](https://www.linkedin.com/in/dogukan-ozturk-862497221/)
