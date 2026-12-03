# 🤖 AI Telegram RAG Bot (n8n Workflow)

An intelligent, production-deployed Telegram assistant built with **n8n workflow automation**, combining **dual AI agents, Qdrant RAG retrieval, and real-time human-in-the-loop takeover**.

- **Try the Live Bot:** [`https://t.me/aadhi_isherebot`](https://t.me/aadhi_isherebot)
- **RAG Backend Repo:** [`adhin08/FastAPI-Wrapper`](https://github.com/adhin08/FastAPI-Wrapper)

---

## 🚀 Overview

This project implements a **40-node automation workflow** that pairs LLM-powered intent classification and Retrieval-Augmented Generation (RAG) with a stateful human-handoff state machine for real-time Telegram conversations.

---

## 🧠 Architecture & Key Features

* 🔹 **Custom RAG Backend Integration (`FastAPI-Wrapper` + Qdrant)**
  Queries [`FastAPI-Wrapper`](https://github.com/adhin08/FastAPI-Wrapper) (`POST /query`, hosted on an Oracle Cloud VPS behind HTTPS) to retrieve top-$k$ semantic chunks from **Qdrant Cloud** (`1536`-dim OpenRouter embeddings) before generating grounded answers.

* 🔹 **Dual AI-Agent Pipeline**
  1. **Intent Classifier (`AI Agent1`):** Evaluates whether the user is requesting a human agent (`YES` / `NO` / `UNKNOWN`).
  2. **RAG Responder (`AI Agent`):** Uses sliding-window conversation memory (`Simple Memory`) + the `knowledge_search` HTTP tool to answer with retrieved context.

* 🔹 **Stateful Human-in-the-Loop Takeover**
  * Tracks per-user mode (`ai` vs. `human`) and forwarded `message_id` mappings in persistent **n8n Data Tables** (`tg` & `mapping`) backed by **PostgreSQL**.
  * Supports user-requested escalation (inline approval with timeout) as well as direct admin reply commands (`\takeover` and `\release`) from Telegram.

* 🔹 **Production Deployment**
  * Hosted with **Docker** on Render backed by **Neon Serverless PostgreSQL** for persistent workflow/state storage and **NVIDIA NIM** (`nemotron-3.5-lightning-30b-a3b`) for fast inference.

---

## 🛠 Tech Stack

* **n8n** – 40-node workflow orchestration & Data Tables
* **FastAPI-Wrapper + Qdrant Cloud** – Semantic vector retrieval (`https://github.com/adhin08/FastAPI-Wrapper`)
* **PostgreSQL (Neon)** – Persistent workflow & state storage
* **NVIDIA NIM / OpenRouter** – LLM inference
* **Telegram Bot API** – Real-time messaging & admin reply routing
* **Docker** – Containerized deployment

---

## 📸 Workflow Architecture

![Workflow](./workflow.png)

---

## 📂 Files in this Repository

* `workflow.json` – Exported 40-node n8n workflow blueprint
* `workflow.png` – Visual workflow architecture diagram
