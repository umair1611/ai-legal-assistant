# Architecture

## Overview

```mermaid
flowchart TB
  subgraph PC[User's computer]
    App[Desktop app<br/>Electron, React, MUI, Redux]
  end
  subgraph Server[Project's server]
    API[API<br/>NestJS]
    DB[(PostgreSQL<br/>with pgvector)]
    Files[(Encrypted files)]
    AI[Ollama<br/>Qwen 2.5 and BGE-M3]
  end
  Clerk[Clerk<br/>accounts]
  App -->|requests and live answers| API
  App -->|sign-in| Clerk
  API -->|verifies the session| Clerk
  API --> DB
  API --> Files
  API --> AI
```

The language model and the embedding model both run on the project's server. Moving the answers to OpenAI, Anthropic or Google is a change of settings, with automatic retries and an optional second provider.

## From an uploaded file to searchable text

```mermaid
flowchart LR
  U([Upload]) --> E[Encrypt and store]
  E --> T[Extract the text<br/>PDF, Word, text]
  T --> O{Scan or photo?}
  O -->|yes| C[OCR]
  O -->|no| H
  C --> H[Split by title, section<br/>and article]
  H --> V[Embed and index]
  V --> D([Ready])
```

- The splitter follows the structure of the document, so a passage belongs to one article or clause. Passages hold up to 500 tokens.
- Each passage remembers the section it came from, which is what later allows the whole section to be given to the model.
- The file is processed in the background and the app shows its state.

## Answering a question

1. **Two searches.** The question is embedded and compared with every passage through an HNSW index. The same question runs as a Spanish full-text search.
2. **Fusion.** Reciprocal rank fusion merges both lists, so a passage that ranks well in either one can win.
3. **Reserved places.** 60% of the places are held for the user's own documents when there are any. The rest goes to the law library.
4. **Whole sections.** Each match is widened to its section, up to 1,200 tokens.
5. **Prompt.** Each mode has its own instructions. The most recent messages are added as far as the model's reading limit allows.
6. **Live answer.** Progress, text and sources travel over one server-sent events stream. If another answer is being written, the app shows how many are ahead.
7. **Record.** What was searched and which passages were cited is kept for 30 days, so a wrong answer can be traced to its cause.

## Drafting

The editor takes only the document out of an answer, without the introduction and the closing questions. When the user asks for a change, the model proposes exact replacements of existing text. The app checks that each one is really in the document, and the user accepts or skips it. Saving over an original Word file rewrites only the paragraphs that changed, so its layout and tables stay.

## Data

| Area | What is stored |
|---|---|
| Work | Users, projects, conversations, messages, ratings |
| Documents | Files, their passages and embeddings |
| Templates | Word templates, their fields and the generated documents |
| Law library | Pages, passages, embeddings, publication dates |
| Credits | A ledger of movements. The balance is their sum, so nothing is ever overwritten |
| Records | Requests and searches, kept for 30 days |

Database changes are versioned and applied when the server starts.

## Security

- Accounts and sessions are handled by Clerk. The server verifies every request and checks that the project belongs to the user.
- Stored files are encrypted with AES-256-GCM. Each user has a separate key, derived from a master key.
- Requests are limited per internet address, with stricter limits for uploads and for anything that calls the model.
- The desktop window runs in a sandbox with context isolation and a strict content security policy. Outside links open in the user's browser.
- The database, the files and the law library are backed up on a schedule, and a script test-restores the backups.

## Testing

1,025 automated tests cover the server. The search, the splitter and the prompts also have tests built from real questions that once went wrong.
