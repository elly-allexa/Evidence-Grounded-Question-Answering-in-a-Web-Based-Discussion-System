# MakeSense AI Forum

**A full-stack discussion platform with evidence-grounded AI question answering.**

MakeSense AI Forum combines traditional online discussions with retrieval-augmented generation (RAG), enabling users to ask questions about uploaded documents and receive AI-generated answers supported by references to their source material.

Developed as a bachelor's thesis at the **Faculty of Electrical Engineering and Computing (FER), University of Zagreb**.

## Overview

Traditional discussion forums make it easy to exchange ideas, but finding reliable information within discussions and their supporting documents can be challenging.

MakeSense explores how large language models can assist users while keeping their responses connected to available evidence.

Rather than relying solely on an LLM's internal knowledge, the application retrieves relevant passages from uploaded documents and provides them as context for answer generation. Source references help users trace generated answers back to the underlying material.

## Key Features

- **Discussion platform:** Discussion threads, nested comments, and user interactions.
- **Document management:** Upload PDF documents to provide supporting information for discussions.
- **Evidence-grounded AI answers:** Generate answers using relevant excerpts retrieved from uploaded documents.
- **Source references:** Connect AI-generated answers to supporting document passages.
- **Asynchronous processing:** Process AI-related tasks using Redis and BullMQ.
- **User authentication:** Google OAuth 2.0 and JWT-based authentication.
- **User management:** Profiles, role-based authorization, and administrative functionality.
- **Additional features:** Notifications, moderation functionality, and answer history.

## AI Question-Answering Pipeline

The core of MakeSense is its evidence-grounded question-answering workflow:

1. **Document upload:** A user attaches a PDF document to a discussion.
2. **Text extraction:** The backend extracts textual content and divides it into manageable chunks.
3. **Evidence retrieval:** PostgreSQL full-text search identifies passages relevant to the user's question.
4. **Context construction:** Retrieved passages are supplied to the language model as supporting context.
5. **Answer generation:** A Llama model accessed through the Groq API generates a response.
6. **Source attribution:** The application stores the response and its supporting source references.
7. **Asynchronous execution:** Background jobs support AI processing and related notifications.

### Retrieval Approach

The current implementation uses **PostgreSQL full-text search and relevance ranking** to retrieve evidence.

This is a lexical retrieval approach rather than an embedding-based vector search system. It provides a foundation for exploring document-grounded answer generation and comparing alternative retrieval strategies in future work.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, React Router |
| Backend | NestJS, Node.js, TypeScript |
| Database | PostgreSQL, Prisma ORM |
| AI Integration | Groq API, Llama models |
| Information Retrieval | PostgreSQL Full-Text Search |
| Background Jobs | Redis, BullMQ |
| Authentication | Google OAuth 2.0, JWT |
| Infrastructure | Docker, Docker Compose |

## Project Structure

```text
.
├── backend/       # NestJS API, database access and AI integration
├── frontend/      # React web application
├── infra/         # Docker Compose infrastructure
├── worker/        # Background-processing components
├── .gitignore
└── README.md
```

For additional technical information:

- [Backend documentation](backend/README.md)
- [Frontend documentation](frontend/README.md)

## Local Development

### Prerequisites

- Node.js and npm
- Docker and Docker Compose
- PostgreSQL and Redis
- Credentials for the required authentication and AI services

### 1. Start the infrastructure

```bash
cd infra
docker compose up -d
```

Configure the required environment variables locally before starting the services. Do not commit credentials or local `.env` files.

### 2. Start the backend

In a separate terminal:

```bash
cd backend
npm install
npx prisma generate
npm run start:dev
```

Database migrations and service-specific configuration may be required before the application can run.

### 3. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

See the component-specific documentation for configuration and development details.

## Academic Context

**Bachelor's thesis:** *Evidence-Grounded Question Answering in a Web-Based Discussion System*

**Institution:** University of Zagreb, Faculty of Electrical Engineering and Computing (FER)

**Author:** Oleksandra Piankova

The project investigates the integration of retrieval-based methods and large language models into a web-based discussion system, with particular attention to grounding generated responses in external documents and making supporting evidence traceable.

## Future Improvements

Potential directions for extending the project include:

- Semantic retrieval using embeddings and vector search
- Hybrid lexical and semantic retrieval
- Systematic evaluation of answer quality and source attribution
- Retrieval performance benchmarking
- Improved AI moderation and summarization
- Additional deployment and monitoring capabilities

## Author

**Oleksandra Piankova**

Computing graduate and Master's student at the University of Zagreb, FER.

Interested in AI Engineering, Machine Learning, and Software Engineering.
