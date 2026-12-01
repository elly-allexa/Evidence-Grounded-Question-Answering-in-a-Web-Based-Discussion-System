# MakeSense AI Forum — Frontend

The frontend application for **MakeSense AI Forum**, a web-based discussion platform that integrates traditional forum interactions with evidence-grounded AI question answering.

The application provides the user interface for discussions, document-based questions, AI-generated answers, and related user interactions.

## Technology Stack

- **React 19** — User interface development
- **TypeScript** — Type-safe application code
- **Vite** — Development server and production builds
- **React Router** — Client-side routing
- **React Markdown** — Rendering Markdown content
- **rehype-sanitize** — Sanitization of rendered Markdown HTML
- **ESLint and Prettier** — Code quality and formatting

## Application Features

The frontend is designed to support:

- Browsing and participating in discussion threads
- Viewing nested comments and replies
- User authentication and account interactions
- Uploading and accessing supporting documents
- Submitting questions for AI-assisted answering
- Displaying AI-generated responses and source references
- User notifications and related application interactions

## Development

### Prerequisites

- Node.js
- npm
- A configured MakeSense backend

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Vite will display the local development URL in the terminal.

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

### Code Quality

```bash
npm run lint
npm run format:check
```

To format the code:

```bash
npm run format
```

## Backend Integration

The frontend communicates with the MakeSense backend to access discussions, user information, documents, and AI-powered functionality.

For API implementation and backend configuration, see the [Backend README](../backend/README.md).

## Project Context

This frontend is part of the bachelor's thesis *Evidence-Grounded Question Answering in a Web-Based Discussion System*, developed at the University of Zagreb, Faculty of Electrical Engineering and Computing (FER).

For an overview of the complete system, see the [Main README](../README.md).
