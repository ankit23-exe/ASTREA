# 🌌 ASTREA

**An open retrieval and knowledge-graph engine over NASA space biology literature.**

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)
[![Status: alpha](https://img.shields.io/badge/status-alpha-orange.svg)](#-status--roadmap)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> **Alpha.** One maintainer supports this project. The API may change. Read [Status & Roadmap](#-status--roadmap) before depending on it.

🥇 **1st Place — NASA International Space Apps Challenge 2025 (Ghaziabad local event).** Built by Team Andromeda.

---

## 🚀 Problem Statement

NASA’s space biology research produces vast amounts of unstructured and semi-structured data—research papers, experimental reports, tables, and images.
However:

* Relevant insights are scattered across thousands of documents
* Cross-paper relationships are difficult to identify
* Traditional keyword search fails to capture semantic meaning

As a result, valuable connections remain hidden, slowing scientific discovery.

---

## 💡 Solution Overview

ASTREA introduces a **hybrid retrieval and reasoning system** that:

* Scrapes and ingests bioscience documents
* Extracts structured knowledge (entities & relationships)
* Stores information in **both**:

  * a **Vector Database** (semantic similarity)
  * a **Knowledge Graph** (explicit relationships)
* Generates answers from retrieved passages and returns related graph data alongside them

This allows ASTREA to go beyond simple document retrieval and generate **context-aware, insight-driven responses**.

---

## 🧠 System Architecture

### High-level flow:

1. **Document Ingestion**

   * Web scraping (HTML pages)
   * PDF document loading
2. **Chunking & Preprocessing**

   * Intelligent text chunking with overlap
   * Metadata enrichment (source, timestamp, type)
3. **Dual Storage Pipeline**

   * **Vector DB (Pinecone)**
     Stores embeddings for semantic retrieval
   * **Knowledge Graph (Neo4j)**
     Stores extracted entities and relationships as graph triples
4. **Query Processing**

   * User query is embedded and matched against vector DB
   * Related entities and edges fetched from Neo4j
5. **LLM Reasoning Layer**

   * The model receives the retrieved passages
   * After generation, ASTREA looks up related entities in Neo4j

> This hybrid approach enables both **semantic similarity** and **relational reasoning**.

---

## ✨ Key Features

* 🔍 **Semantic Search** across 600+ NASA bioscience studies
* 🧠 **Retrieval and graph exploration** (Vector + Knowledge Graph)
* 🕸️ **Entity & Relationship Extraction** using LLMs
* 📊 **Neo4j Knowledge Graph** for relational exploration
* 📦 **Pinecone Vector Store** for scalable similarity search
* 🧩 **Intelligent Chunking** for high-quality retrieval
* 📄 **PDF + Web Content Support**
* 🚀 **Multiple Interfaces**: REST API, CLI, and programmatic usage

---

## 🛠️ Tech Stack

* **Backend**: Node.js, Express.js
* **Web Scraping**: Axios, Cheerio
* **LLMs & Embeddings**: OpenRouter for chat and extraction, Gemini for embeddings
* **Vector Database**: Pinecone
* **Knowledge Graph**: Neo4j
* **Document Processing**: Custom chunking pipeline
* **APIs**: RESTful endpoints

---

## 📦 Installation & Setup

### Prerequisites

Install Node.js and npm, then run this from the repository root.

```bash
cp .env.example .env
```

Fill in the credentials in `.env` using [.env.example](.env.example) as a guide. Use an **OpenRouter** key for `OPENAI_API_KEY`. Configure Gemini, a Pinecone index and Neo4j. The repository does not include a populated index.

### Install dependencies

```bash
npm install
```

---

## ▶️ Usage

### Start the server

```bash
npm start
# or
npm run dev
```

---

### REST API Endpoints

#### Scrape a single URL

```http
POST /scrape/url
```

```json
{
  "url": "https://example.com/research-paper"
}
```

#### Scrape multiple URLs

```http
POST /scrape/urls
```

```json
{
  "urls": ["https://site1.com", "https://site2.com"]
}
```

#### Ask a question

```http
POST /chat
```

```json
{
  "question": "How does microgravity affect gene expression in mice?"
}
```

---

### CLI Tool

```bash
npm run scraper-cli
```

The CLI supports:

* Single / multiple URL ingestion
* Progress tracking
* Error diagnostics

---

## 🧪 How ASTREA answers a question

1. Rewrite the question and embed it with Gemini.
2. Retrieve up to ten matching passages from Pinecone.
3. Generate an answer using those passages as context.
4. Look up related entities in Neo4j and return graph data alongside the answer.

---

## 🏆 Achievements

* 🥇 **Winner (1st Place)** — NASA International Space Apps Challenge 2025
  *Ghaziabad Local Hackathon*
* Built by **Team Andromeda**

**Team Members**:

* Anchita Jain
* Ankit Gupta
* Ashutosh Kumar Singh
* Ananya Patel
* Akhand Pratap Singh
* Lakshya Pratap Singh

---

## 🎥 Demo & Presentation

* 📽️ **Demo Video**:
  [https://drive.google.com/file/d/1sU4GM5Dd47xY-x1pKavkodyNyzcAPI7h/view](https://drive.google.com/file/d/1sU4GM5Dd47xY-x1pKavkodyNyzcAPI7h/view)
* [System architecture](#-system-architecture)

---

## 👥 Who this is for

- University and lab researchers working with NASA bioscience data who need cross-paper relationships, not document lists
- Student teams building on NTRS or GeneLab who don't want to rebuild a scraper
- Developers exploring how to present vector search results alongside graph relationships

The API is still changing. Avoid production use for now.

## 🗺️ Status & Roadmap

Shipped: HTML + PDF ingestion, overlap-aware chunking, dual Pinecone + Neo4j storage, vector retrieval with related graph results, REST API, CLI.

Next, roughly in order:

- [ ] Resumable, deduplicated, rate-limited ingestion against the full NTRS + GeneLab corpus
- [ ] Retrieval eval harness — gold question set, precision/recall per path, so graph-vs-vector contribution is measured not assumed
- [ ] Citation grounding — every answer sentence traced to a chunk id and DOI, plus an explicit "insufficient evidence" path
- [ ] Publishable npm package with Docker Compose (Neo4j + vector store) for self-hosting
- [ ] Free-tier demo so people can try it without keys

## 📚 Data sources

The project uses NASA space biology literature. Check the source page and reuse terms for each publication, especially third-party material. Re-run ingestion to refresh your local dataset.

---

## 📜 License

ISC — see [LICENSE](LICENSE).

---

## 🙌 Acknowledgements

Special thanks to:

* **NASA Space Apps Challenge**
* **Innogeeks & KIET Group of Institutions**
* Judges and mentors for valuable feedback and guidance
