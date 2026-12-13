# AI Legal Assistant

A Windows desktop app for lawyers: ask a legal question, review a contract or draft a document. Every answer lists the laws, rulings and articles it came from. The AI model runs on the project's own server, so questions and documents are never sent to an outside AI service.

I built it between June and October 2026 for a client in Peru: the desktop app, the server, the search and the deployment.

![A legal answer with its sources](images/answer-with-sources.png)

## What it does

- **Answers with sources.** It searches a library of 62,571 pages of Peruvian law and the user's own files, then links every source it used.
- **Reads the user's documents.** PDF, Word, text, and scans or photos through OCR.
- **Works the way the task needs.** Five modes: general questions, contract analysis, legal consultation, case-law search and drafting.
- **Drafts documents in an editor.** Ask for a change in plain words, see each proposed edit, and accept or skip it. Export to Word or PDF.
- **Fills Word templates.** It finds the fields in an uploaded template, asks for the values and generates the document, with an option to remove personal data.
- **Adapts to the lawyer.** A short interview teaches it the user's tone, length and way of citing.
- **Speaks English and Spanish**, in the app and in the answers.

| Drafting next to the conversation | Filling in a Word template |
|---|---|
| ![Document editor](images/document-editor.png) | ![Template form](images/template.png) |

## How an answer is made

```mermaid
flowchart LR
  Q([Question]) --> M[Search by meaning<br/>embeddings, pgvector]
  Q --> W[Search by words<br/>Spanish full text]
  M --> F[Merge both rankings]
  W --> F
  F --> R[Keep places for the<br/>user's own documents]
  R --> S[Widen each match to<br/>its whole section]
  S --> L[Language model]
  L --> A([Answer, live,<br/>with its sources])
```

[Architecture in more detail](docs/ARCHITECTURE.md)

## Problems I solved

**The model was losing half of the question without any error.** The model server reads 2,048 tokens unless told otherwise and silently drops the start of anything longer. I measured what it really read: 2,050 of 5,387 tokens, and the missing part was the uploaded contract. I set the right size and made the conversation history fit in the space that is left.

**Search by meaning misses exact references.** It is weak at law numbers and case numbers, which is what lawyers type. I combined it with Spanish full-text search and merged the two rankings (reciprocal rank fusion).

**The library drowned out the user's own files.** Next to 305,381 library passages, an uploaded contract rarely made the top results. Part of the places is now reserved for the user's documents.

**Half an article can say the opposite of the whole.** A rule and its exception often end up in different passages. The app finds matches with small passages, then gives the model the whole section.

**An answer takes one and a half to two minutes on a server without a graphics card.** The app shows live progress, the sources found and the place in the queue, then writes the answer as it is produced.

## How I built it

1. **Core first.** Sign-in, projects, conversations, upload a file and ask about it. A working app early, then improvements on top.
2. **The law library.** Pages split by title, chapter and article, then indexed on the server in runs that can stop and resume.
3. **Features.** Templates, credits, the document editor, writing style, scanned documents.
4. **Testing with a lawyer.** The client's lawyer tested real cases in rounds. I reproduced each finding, fixed it and added tests.
5. **Running it.** Deployment on a Linux server, nightly backups, a script that test-restores them, and request and search records that show why an answer came out the way it did.

Features came with automated tests and, where one was needed, a versioned database change. I worked with AI coding agents and checked the result in the real app.

## Technology

| Part | Built with |
|---|---|
| Desktop app | Electron, React, TypeScript, MUI, Redux Toolkit, i18next |
| Server | NestJS, TypeScript, Sequelize, server-sent events |
| Database and search | PostgreSQL, pgvector (HNSW), full-text search |
| AI | LangChain; Ollama with Qwen 2.5 and BGE-M3; can switch to OpenAI, Anthropic or Google in the settings |
| Documents | Tesseract OCR, docxtemplater, Word and PDF export |
| Security | Clerk sign-in, AES-256-GCM file encryption with a key per user, rate limits, sandboxed desktop window |
| Operations | Linux, PM2, scheduled backups |

## In numbers

| | |
|---|---|
| Pages in the law library | 62,571 |
| Searchable passages | 305,381 |
| Automated tests | 1,025 |
| Lines of TypeScript, without tests | about 24,600 |

## About this repository

This was client work, so the repository shows the product, its design and how it was built, not the source code. The client's name is replaced in the pictures, and the people and companies in them are made up. I am happy to show the app and walk through the code in a call.

## Contact

I build AI assistants, desktop and web apps, and trading software.

- Fiverr: [umair1611](https://www.fiverr.com/umair1611)
- Telegram: [@umair1611](https://t.me/umair1611)
- Portfolio: [umair1611.github.io](https://umair1611.github.io)
