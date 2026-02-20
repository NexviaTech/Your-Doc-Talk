<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=10D5qKSJfCnR6aaFYMebMDg3uTJpxnNxA" alt="Nexviatech" width="320"/>
</p>

<h1 align="center">📄 AI PDF Chat — Ask Anything From Any Document</h1>

<p align="center">
  <strong>Built by <a href="https://nexviatech.online">Nexviatech</a></strong> · A client needed their team to stop wasting hours reading through long PDFs. We built a chat interface that answers instantly.
</p>

<p align="center">
  <a href="https://nexviatech.online"><strong>→ Want this built for your business? nexviatech.online</strong></a>
</p>

---

## The Problem We Solved

A client's team was spending hours manually searching through contracts, reports, and research documents to find specific information.

> *"We have hundreds of PDFs. Finding anything takes forever. We just want to ask a question and get the answer."*

So we built it. Upload any PDF, ask questions in plain English, and get accurate answers pulled directly from the document — in seconds. Supports multiple PDFs at once, with separate chat sessions for each.

**Result:** Document research that took hours now takes seconds. No more ctrl+F, no more manual skimming.

---

## What It Does

- Upload one or multiple PDFs
- Ask questions in plain English about any document
- AI answers using only what's in the document — no hallucinations
- Switch between multiple PDFs, each with its own chat history
- Delete PDFs and their data when done

**Built for:** Legal teams reviewing contracts, analysts reading reports, operations teams referencing manuals, researchers working through papers.

---

## How It Works

```
User uploads PDF
         │
         ▼
  Text extracted → split into chunks
  Embedded via HuggingFace MiniLM
  Stored in Pinecone (per session)
         │
         ▼
  User asks a question
         │
         ▼
  Relevant chunks retrieved
  from Pinecone vector store
         │
         ▼
  Perplexity AI (Sonar)
  answers from context only
         │
         ▼
  Answer returned to chat UI
```

**Stack:** FastAPI · React + Vite · Pinecone · HuggingFace Embeddings · Perplexity AI · Cloudinary · Docker · Google Cloud Run

---

## Setup

### Backend

```bash
cd backend
pip install -r requirements.txt
```

Create a `.env` file:

```env
PINECONE_API_KEY=your_key
PPLX_API_KEY=your_perplexity_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
```

```bash
uvicorn main:app --reload
# → http://localhost:8000
```

### Frontend

```bash
cd frontend
npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://127.0.0.1:8000
```

```bash
npm run dev
# → http://localhost:5173
```

### Docker (Production)

```bash
# Backend
docker build -t pdf-chat-backend ./backend
docker run -p 8080:8080 pdf-chat-backend

# Frontend
docker build --build-arg VITE_API_URL=https://your-backend-url -t pdf-chat-frontend ./frontend
docker run -p 8080:8080 pdf-chat-frontend
```

---

## This Is One of Many

This app is one example of what Nexviatech delivers. We've also built:

- **AI research agents** that answer complex business questions in seconds
- **Lead scrapers** triggered by a Telegram message, outputting to Google Sheets
- **Tech stack identifiers** that enrich prospect lists automatically
- **Email inbox assistants** that triage and respond without human input

Every project starts with a client problem. We build the solution.

---

## Work With Us

If your team is reading documents manually when AI could do it for them, let's talk.

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=10D5qKSJfCnR6aaFYMebMDg3uTJpxnNxA" alt="Nexviatech" width="200"/>
</p>

<p align="center">
  <strong><a href="https://nexviatech.online">nexviatech.online</a> · info@nexviatech.online</strong>
</p>

---

*Built by Nexviatech · We turn client problems into working AI systems.*
