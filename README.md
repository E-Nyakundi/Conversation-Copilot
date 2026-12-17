# Conversation Copilot

Conversation Copilot is a live conversational assistant for interviews and spoken interactions. It streams PCM16 microphone audio from a Flutter app or browser to a Django/Channels server, performs VAD and transcription, identifies speakers, extracts conversation intent, and generates answer suggestions grounded in the user's profile and knowledge documents.

The repository includes a Django ASGI backend, Flutter client, Next.js staff administration UI, browser test pages, Docker Compose deployment files, and Caddy configuration.

## Executive overview

```mermaid
flowchart LR
    A[Flutter app or browser] -->|16 kHz mono PCM16 WebSocket| B[AudioStreamConsumer]
    B --> C[Silero VAD]
    C -->|finalized segment| D[Groq Whisper or faster-whisper]
    D --> E[Speaker assignment]
    E --> F[Turn persistence]
    F --> G[Intent extraction]
    G -->|question| H[Answer and level routing]
    H --> I[Profile, recent turns, knowledge retrieval]
    I --> J[Groq LLM or local GGUF]
    J --> K[Suggestion persistence and WebSocket message]
    F --> L[(SQLite)]
    G --> L
    K --> L
```

The server is the source of truth. The clients capture audio and display session data; speech recognition and LLM inference run on the server. Redis backs Channels, SQLite stores application records, and a persisted FAISS index stores knowledge embeddings.

## Problem and motivation

The project is intended to reduce the cognitive load of an interview or live conversation by presenting a candidate-specific answer after a question or imperative prompt is spoken. The implementation also keeps a transcript and generated suggestions for later review.

This is a practical assistant, not a guarantee of correctness. Extracted items and generated answers can be wrong.

## Intended users and use cases

- Individual users practicing interviews or other spoken conversations.
- Coding and non-coding interview sessions.
- Users uploading a CV, LinkedIn/GitHub profile PDF, or plain-text notes.
- Staff administrators inviting users and controlling session counts and account access.
- Sibling backend services using the stateless external transcription API.
- Developers testing WebSocket latency and audio streaming in a browser.

## Implemented features

### Live audio

- Native capture at 16 kHz, mono, PCM16 using `package:record`.
- Browser capture through `web/audio_capture.js`.
- WebSocket audio sessions, optional session resume, and bearer-token authentication.
- Server-side Silero VAD and adaptive trailing-silence finalization.
- Groq Whisper or local faster-whisper transcription.
- Trailing-silence trimming, minimum-segment filtering, and bounded audio backlogs.
- A one-shot warning at 90 minutes and a 120-minute hard stop for normal sessions.

### Speaker identification

Three modes are implemented:

1. **Embedding** — session-persistent Pyannote voice embeddings, supporting more than two speakers.
2. **Pyannote full** — legacy segment-level labeling.
3. **Naive** — a configurable silence-gap A/B-style fallback.

Embedding/full models can fail or time out; both routes fall back to the naive labeler. Very short segments skip embeddings.

### Conversation extraction

- A rule-based regex/keyword extractor finds questions, decisions, requests, objections, action items, and topic changes.
- Optional LLM extraction can run for every turn.
- Hybrid mode runs rule-based extraction first and calls Groq only when it finds no items.
- LLM failures fall back to the rule-based result.
- Multiple questions in one finalized turn are merged into one combined suggestion call, while extraction rows remain separate.

### Answer generation

- Quick, medium, and detailed answer levels.
- Rule-based prose/code/code-and-prose format classification.
- A code-only answer is converted to code plus a spoken prose companion in the live pipeline.
- Groq is primary for suggestions; a local llama.cpp/GGUF model is the fallback.
- Prompts contain recent-turn context, user identity/persona context, and relevant knowledge chunks.
- Suggestions are persisted with model name, latency, level, format, and extraction confidence.

### Knowledge and personalization

- PDF and plain-text owner-scoped documents.
- PDF text extraction through `pypdf`.
- Paragraph-aware character chunks with configurable overlap.
- `sentence-transformers` embeddings and a persisted FAISS flat inner-product index.
- Retrieval overfetching followed by owner filtering in the database.
- Optional cached persona summary generated from knowledge content.

### Accounts and administration

- Custom email-based Django user model.
- Hand-issued bearer tokens shared across REST and WebSockets.
- Invite/temporary-password/password-change flow.
- Session-count quotas, active/revoked state, usage events, and manual quota adjustments.
- Next.js staff dashboard for users and quota management.
- Django admin for ORM inspection.

## Current implementation status

| Area | Status |
|---|---|
| Flutter audio capture | Implemented for native/web adapters |
| Django WebSocket pipeline | Implemented |
| Final-turn persistence | Implemented |
| Rule-based extraction | Implemented |
| LLM/hybrid extraction | Implemented, opt-in |
| Groq/local suggestion routing | Implemented |
| Personal knowledge RAG | Implemented |
| Multi-tenancy and auth | Implemented |
| Staff administration UI | Implemented |
| External transcription API | Implemented |
| Docker production stack | Implemented |
| Floating overlay teleprompter | Not present in the Flutter source |
| Streaming incremental STT | Not implemented |
| Postgres | SQLite is the only configured database |
| GitHub Actions deployment workflow | No workflow is present |

The build-plan documents contain historical and aspirational phases that are not all implemented. This README is based on executable source and configuration.

## Technology stack

| Layer | Choice |
|---|---|
| Backend | Python 3.11, Django 5.0, Channels, Daphne |
| Messaging | Redis 7, `channels_redis` |
| Database | SQLite |
| Mobile/client | Flutter/Dart; `record`, `web_socket_channel`, `http`, secure storage |
| Staff UI | Next.js 14, React 18 |
| VAD | Silero VAD, ONNX Runtime |
| STT | Groq Whisper API or faster-whisper |
| Speaker identity | pyannote.audio or naive gap labeler |
| LLM | Groq OpenAI-compatible API or llama.cpp GGUF |
| Embeddings | `sentence-transformers` |
| Vector index | FAISS CPU |
| PDF | `pypdf` |
| Deployment | Docker Compose and Caddy |

## Architecture

### Data flow

1. The client opens an authenticated audio WebSocket.
2. The server creates or resumes an owned session.
3. PCM16 frames are split into fixed VAD windows.
4. Speech is segmented, and trailing silence is trimmed.
5. STT produces the finalized text.
6. Speaker identity is assigned.
7. A `Turn` is persisted and emitted.
8. Extraction creates persisted `Extraction` rows.
9. Question rows trigger an asynchronous suggestion task.
10. Profile, recent turns, and knowledge chunks are passed to the suggestion router.
11. The generated `Suggestion` is persisted and emitted.

```mermaid
flowchart TB
    subgraph Clients
        F[Flutter app]
        B[Browser test UI]
        A[Next.js admin UI]
    end
    subgraph Edge
        C[Caddy TLS reverse proxy]
    end
    subgraph Django ASGI
        H[HTTP views]
        W[Channels WebSocket]
    end
    subgraph Processing
        V[Silero VAD]
        S[STT]
        D[Speaker assignment]
        X[Intent extraction]
        L[Suggestion generation]
        R[Knowledge retrieval]
    end
    subgraph Persistence
        DB[(SQLite)]
        RD[(Redis)]
        FX[(FAISS)]
    end
    F --> C
    B --> C
    A --> C
    C --> H
    C --> W
    W --> V --> S --> D --> X
    X --> L --> R --> FX
    H --> DB
    W --> RD
    X --> DB
    L --> DB
```

## Repository structure

```text
server/
├── accounts/        custom users, bearer tokens, quotas, staff APIs
├── ai/              prompts, answer formats, local/cloud routing
├── api/             session/profile REST and external transcription
├── audio/           WebSocket consumer, VAD, speakers, completion
├── conversation/    session/turn/extraction/suggestion models and usage
├── knowledge/       documents, chunking, embeddings, PDF and FAISS
├── stt/             local and cloud transcription
└── copilot/         settings, ASGI, URLs and routing
flutter_app/
├── lib/screens/     application screens
├── lib/audio/       native/web microphone capture
├── lib/auth/        login and token storage
├── lib/data/        REST repositories
└── lib/ws/          WebSocket protocol wrapper
admin-ui/            Next.js staff dashboard
design/mockups/      static HTML interface mockups
infra/                production Compose and Caddy snippet
docker-compose.yml    local Redis/backend stack
index.html            Django-served browser audio UI
Makefile              environment-specific container commands
```

## Database design

**Account domain**

- `accounts.User`: custom email-based Django user.
- `AuthToken`: one live bearer token per user.
- `TenantQuota`: active status plus maximum/used session count.
- `UsageEvent`: session usage or manual quota adjustments.

**Conversation domain**

- `Session`: owner, title, mode, timestamps, and bonus status.
- `Turn`: speaker, text, timestamps, and transcription confidence.
- `Extraction`: extracted type/text/confidence/subtype linked to a session and turn.
- `Suggestion`: generated answer, format, level, model, latency, and source turn.
- `UserProfile`: owner, name, role, biography, and persona summary.

**Knowledge domain**

- `Document`: owner, title, and original text.
- `Chunk`: document, text, order, and FAISS vector ID.

SQLite stores ORM state and chunk text. FAISS stores vectors only. The index and chunk IDs must remain in sync.
