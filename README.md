# Mirova

Mirova is a simple RAG project built with Miro and Gemini. It helps teams turn board ideas and research into cited answers and project plans.

## What does it do?

Mirova imports text from Miro boards and research documents, indexes it, then retrieves relevant passages to ground Gemini’s answers. Teams can explore findings, discuss them, and prepare plans for review.

## Main features

- Import and sync text from authorized Miro boards.
- Upload PDF, DOCX, TXT, Markdown, and CSV files.
- Ask questions and inspect clickable source citations.
- Explore research themes, gaps, and possible conflicts.
- Save chats and collaborate through shared workspaces, comments, and tasks.
- Draft roadmaps with owners and deadlines; approve them before publishing sticky notes and connectors to Miro.

## Tech stack

- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, custom CSS.
- **Backend:** Python 3.12, FastAPI, Uvicorn.
- **AI:** Gemini for answers and embeddings.
- **Data and authentication:** Supabase Auth, PostgreSQL, pgvector.
- **Integrations and documents:** Miro REST API, pypdf, defusedxml.

## Architecture

Next.js serves the interface and proxies `/api` requests to FastAPI. Supabase Auth signs users in; FastAPI verifies their token and accesses workspace data under Supabase’s row-level security policies.

```mermaid
flowchart LR
    U[User browser] -->|Workspace UI| N[Next.js frontend]
    U -->|Sign in| A[Supabase Auth]
    N -->|/api proxy| F[FastAPI backend]
    F -->|User token and row-level security| D[(Supabase PostgreSQL and pgvector)]
    F -->|Embeddings and cited answers| G[Gemini API]
    F -->|Read boards and publish approved plans| M[Miro API]
```

## Use cases

Mirova is useful when teams need to connect visual brainstorming with research and move from evidence to action. For example, teams can:

- Summarize a workshop or meeting.
- Find themes and unanswered questions across research.
- Answer product discovery questions with source citations.
- Coordinate work with shared comments, tasks, owners, and deadlines.
- Publish an approved roadmap to a Miro board.

## How to run it

You need Node.js 24 and Python 3.12.

1. Install dependencies:

   ```powershell
   npm ci
   python -m venv backend/.venv
   backend/.venv/Scripts/python -m pip install -r backend/requirements-lock.txt
   ```

2. Put provider settings in the repo-root `.env` or `backend/.env`; backend settings override matching root values. For authenticated live mode, configure Supabase and Gemini. For a local demo with Gemini answers and plans, only `GEMINI_API_KEY` is required. Gemini receives retrieved source excerpts and prompts; local demo storage stays on this computer.

3. For a new Supabase project, apply `supabase/schema.sql` and `supabase/collaboration.sql`. Set the authorized Miro user and board allowlists in `backend/.env`.

4. Start the app:

   ```powershell
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000). For the isolated demo, run `npm run dev:demo` and open [http://localhost:3001](http://localhost:3001).

## Production deployment (Vercel)

The root `vercel.json` deploys the Next.js frontend and FastAPI backend together as Vercel Services. It sends `/api/*` to FastAPI and all other paths to Next.js. Vercel Services are currently in beta. The backend service uses the Python entrypoint in `backend/index.py` and dependencies from `backend/pyproject.toml`.

1. Import `prajwal-io/mirova` into Vercel with the repository root as the project root. Keep the Services configuration in `vercel.json`.
2. Add these server-side project variables for Production and Preview: `APP_MODE=live`, `APP_ENV=production`, `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `GEMINI_API_KEY`, and `ALLOWED_ORIGINS`. Set `ALLOWED_ORIGINS` to the exact HTTPS origins used by the site. Never name the Gemini key with a `NEXT_PUBLIC_` prefix.
3. Apply `supabase/schema.sql` and `supabase/collaboration.sql` to your Supabase project, then set the production site URL and redirect URLs in Supabase Auth.
4. Add `MIRO_ACCESS_TOKEN`, `MIRO_ALLOWED_USER_IDS`, and `MIRO_ALLOWED_BOARD_IDS` only when enabling Miro. Keep these values server-side.
5. Deploy a Preview first. Check `/api/health`, then sign in, import a source, ask a question, confirm a cited Gemini answer, and generate a roadmap. The health response only checks that the Gemini key is configured; the chat test confirms Gemini can answer.
6. After Preview works, deploy the Production branch and repeat the AI check on the production domain. Configure the Vercel Firewall rate limit for `/api/*`; the backend also enforces per-user limits through Supabase.

The backend stores publication recovery journals in the user's Supabase workspace record with compare-and-swap writes, so concurrent Vercel instances cannot blindly publish the same plan twice. Uncertain Miro write outcomes remain blocked for manual reconciliation.

For self-hosting, use the existing Docker Compose setup. Its backend must remain a single replica unless the deployment uses the same shared Supabase coordination configured for Vercel.
