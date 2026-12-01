# MakeSense AI Forum — Backend

Backend service for **MakeSense AI Forum**, a web-based discussion platform developed as a bachelor's thesis at the University of Zagreb, Faculty of Electrical Engineering and Computing (FER).

The application combines traditional discussion features with **evidence-grounded AI question answering**, allowing users to ask questions about attached documents and receive LLM-generated responses supported by source references.

## Technology Stack

- **Backend:** NestJS, TypeScript, Node.js
- **Database:** PostgreSQL, Prisma ORM
- **AI Integration:** Groq API, Llama models
- **Information Retrieval:** PostgreSQL Full-Text Search, document chunking, relevance ranking
- **Background Processing:** Redis, BullMQ
- **Authentication:** Google OAuth 2.0, JWT
- **Infrastructure:** Docker, Docker Compose

## Main Features

- Discussion threads and nested comments
- Google authentication and user profiles
- Role-based authorization and administrative tools
- Source document uploads and PDF text extraction
- Evidence retrieval using PostgreSQL full-text search
- AI-generated answers grounded in retrieved document excerpts
- Source citations and answer history
- Background AI processing with Redis and BullMQ
- User notifications and moderation features

## Architecture

The backend is organized into independent NestJS modules for authentication, discussions, comments, source management, retrieval, AI processing, users, notifications, and administration.

The evidence-grounded question-answering pipeline follows these steps:

1. A user attaches a document to a discussion thread.
2. The system extracts and divides its text into chunks.
3. PostgreSQL full-text search retrieves relevant chunks for a question.
4. The retrieved evidence is passed to the LLM through the Groq API.
5. The generated answer and its source references are stored.
6. Background processing and notifications manage asynchronous requests.

## Development

Install dependencies:

```bash
npm install
```

Generate the Prisma client:

```bash
npx prisma generate
```

Start the backend in development mode:

```bash
npm run start:dev
```

The application requires a locally configured PostgreSQL database, Redis service, and environment variables for authentication and AI integration.

Do not commit API keys, passwords, or other credentials.

## Academic Context

Developed as part of the bachelor's thesis **Evidence-Grounded Question Answering in a Web-Based Discussion System** at FER, University of Zagreb.

The project explores how retrieval-based approaches can improve the traceability of AI-generated responses in online discussion environments.
