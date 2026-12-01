# DocuMind 📄

An AI document assistant. Chat with an AI about your documentation work, analyze documents for summaries and key points, and generate new documents in Markdown. A Next.js frontend talks to a Flask REST API with JWT authentication and an OpenAI-powered service layer.

<!-- Add screenshots or a GIF here: ![DocuMind chat](docs/chat.png) -->

**Live demo:** _coming soon_

## Features and current status

| Feature | Backend | Frontend |
| --- | --- | --- |
| AI chat assistant | Done (`POST /api/chat`) | Working end to end |
| User registration, login, token refresh (JWT) | Done | Not built yet |
| Document upload, list, search, update, delete, download | Done | UI built, not yet connected to the API |
| AI document analysis (summary, key points, themes, action items) | Done, plain text files only | Analyze flow not yet connected |
| AI document generation (Markdown) | Done (`POST /api/generate`) | Page built, not yet connected |

The backend is the most complete part. Connecting the remaining pages to it is the current work (see the roadmap).

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui (Radix UI), Vercel AI SDK |
| Backend | Python, Flask, Flask-JWT-Extended, Flask-SQLAlchemy, Flask-CORS |
| Database | SQLite (SQLAlchemy models, swappable through `DATABASE_URL`) |
| AI | OpenAI API (`gpt-4-turbo`) |

## Architecture

```
Next.js UI  --REST + JWT-->  Flask API  -->  SQLAlchemy / SQLite
                               |
                          service layer  -->  OpenAI API
```

- Routes are split into blueprints: `auth`, `chat`, `documents`, `generate`.
- Every document query is scoped to the logged-in user (`user_id` from the JWT).
- Passwords are hashed with Werkzeug, and uploads are saved under a per-user folder with sanitized, unique filenames (10 MB limit).
- AI calls live in `services/ai_service.py`, separate from the HTTP layer.

## Getting started

**Prerequisites:** Node.js 18 or newer, Python 3.10 or newer, and an [OpenAI API key](https://platform.openai.com).

```bash
git clone https://github.com/itzsuryastark/DocuMind.git
cd DocuMind
```

**Backend** (runs on port 5000)

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:

```
OPENAI_API_KEY=your_key_here
SECRET_KEY=change-me
JWT_SECRET_KEY=change-me-too
```

```bash
python app.py
```

Check it is up: `http://localhost:5000/api/health` returns `{"status": "healthy"}`.

**Frontend** (runs on port 3000)

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:5000/api
OPENAI_API_KEY=your_key_here
```

```bash
npm run dev
```

## API reference

All routes are under `/api`. Routes marked 🔒 need an `Authorization: Bearer <token>` header.

| Method | Route | Description |
| --- | --- | --- |
| POST | `/auth/register` | Create a user, returns access and refresh tokens |
| POST | `/auth/login` | Log in, returns tokens |
| POST | `/auth/refresh` | Get a new access token (refresh token required) |
| GET | `/auth/me` 🔒 | Current user |
| GET | `/documents` 🔒 | List documents, with `?status=` and `?search=` filters |
| POST | `/documents` 🔒 | Create a document from JSON, or upload a file (optionally analyze it) |
| GET / PUT / DELETE | `/documents/<id>` 🔒 | Read, update or delete a document |
| GET | `/documents/<id>/download` 🔒 | Download the uploaded file |
| POST | `/documents/<id>/analyze` 🔒 | AI analysis of a document |
| POST | `/generate` 🔒 | Generate a Markdown document from type, title and description |
| POST | `/chat` | Chat with the DocuMind assistant |
| GET | `/health` | Health check |

## Project structure

```
backend/
  app.py              # app factory, extensions, blueprints
  config.py           # env based configuration
  models/             # User, Document
  routes/             # auth, chat, documents, generate
  services/           # ai_service, document_service, user_service
frontend/
  app/                # Next.js pages: chat, documents, generate, upload
  components/         # chat message, document card, shadcn/ui
  lib/                # api-client.ts, ai-utils.ts
```

## Roadmap

- [ ] Login and register pages, and connect the documents, upload and generate pages to the API
- [ ] Require JWT on `/api/chat` and add rate limiting
- [ ] Parse PDF and DOCX files (analysis currently reads plain text only)
- [ ] Document Q&A with retrieval: split text into chunks, embed them, and answer questions from the most relevant chunks
- [ ] Streaming chat responses
- [ ] Tests with pytest, and Docker setup
- [ ] Deploy (frontend on Vercel, backend on Render or Railway)

## Author

**Surya Sashank** · [LinkedIn](https://www.linkedin.com/in/suryasashank/) · [GitHub](https://github.com/itzsuryastark)
