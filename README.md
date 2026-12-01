# Evidence-Grounded Career Intelligence

**Career advice that is backed by proof, not guesses.**

[Live Demo](https://evidence-grounded-career-intelligen.vercel.app)

![Node.js](https://img.shields.io/badge/Node.js-20+-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=flat-square&logo=google&logoColor=white)

A career intelligence platform that turns a resume into an evidence-grounded **competency knowledge graph**, enriches it with public GitHub data, answers questions through an **agentic RAG copilot**, and tests the candidate with **stateful, multi-turn interview simulations**. It also includes a full AI resume studio with ATS-friendly PDF export.

## What Makes It Different

Most resume tools make claims about your skills. This project ties every skill to evidence.

| Idea | What it means |
| :-- | :-- |
| **Evidence-grounded** | Each competency in the graph links back to something concrete: a resume statement, a GitHub repository, or a verified simulation result. |
| **Verifiable growth** | Interview simulation outcomes can be synced into the graph as verified evidence. |
| **Advice, not silent edits** | The chat copilot suggests changes. It never rewrites your saved resume on its own. |
| **Ownership by design** | Every resume, graph, and simulation is readable only by the user who created it. |

## Core Modules

### 1. Resume Studio

- Upload a text-based PDF and optionally add a target job description.
- Gemini extracts structured sections and returns feedback, skill alignment, ATS heuristic findings, and interview question outlines.
- Edit contact details, summary, skills, experience, projects, education, certifications, and the job description.
- Export an A4, ATS-conscious PDF.

### 2. Competency Knowledge Graph

- Builds a graph of skills and competencies extracted from the resume, with the evidence behind each node.
- Reports graph traversal results, evidence quality, and competency gaps.
- Enriches the graph with public GitHub repository metadata, with caching.
- Offers link prediction through a GNN, with a fallback baseline when the GNN is unavailable.

### 3. Agentic RAG Copilot

- Retrieves the most relevant chunks from the saved resume and job description before answering.
- Keeps conversation history across turns.
- Retrieval is lightweight and uses lexical overlap, not a vector database.

### 4. Simulation Studio

- Generates a tailored scenario with constraints and an explicit scoring rubric.
- Scores each answer against the rubric, injects new constraints, and advances turn by turn.
- Provides contextual diagnostic hints on request.
- Produces a final report and can sync results back into the knowledge graph as verified evidence.

## Architecture

```mermaid
flowchart TD
    UI["React 19 + Vite frontend"] -->|"REST, cookie auth"| API["Express 5 API"]

    API --> Auth["Auth: JWT + blacklist"]
    API --> Resume["Resume service: parse, analyze, export"]
    API --> Graph["Knowledge graph service"]
    API --> Sim["Simulation service"]
    API --> Chat["RAG copilot"]

    Resume --> PDF["pdf-parse / Puppeteer"]
    Resume --> Gemini["Google Gemini"]
    Graph --> Gemini
    Graph --> GH["GitHub public API"]
    Sim --> Gemini
    Chat --> Gemini

    Auth --> DB[("MongoDB")]
    Resume --> DB
    Graph --> DB
    Sim --> DB
    Sim -->|"sync verified evidence"| Graph
```

## Tech Stack

| Layer | Technology |
| :-- | :-- |
| Frontend | React 19, Vite, React Router, Axios, Lucide icons, plain CSS |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| AI | Google Gemini via `@google/genai` |
| Auth | JWT, bcryptjs |
| Files and PDF | Multer, pdf-parse, Puppeteer |
| Deployment | Vercel |

## Repository Structure

```
Evidence-Grounded-Career-Intelligence/
|-- backend/                 # Express API, models, services
|-- frontend/                # React + Vite client
|-- agentic-rag-fixed/       # Agentic RAG module
|-- dev-runner.js            # Runs backend and frontend together
|-- powershell.bat           # Windows helper script
|-- vercel.json              # Vercel deployment config
|-- .env.example             # Environment template
|-- PROJECT_REPORT.md        # Project report
|-- RESEARCH_EVALUATION.md   # Research evaluation notes
|-- package.json
+-- README.md
```

## Getting Started

### Prerequisites

- Node.js 20 or higher
- MongoDB (local instance or a connection string)
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/harinaathb/Evidence-Grounded-Career-Intelligence.git
cd Evidence-Grounded-Career-Intelligence
```

### 2. Configure the environment

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env`:

```ini
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=a_unique_secret_of_at_least_32_characters
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=optional_model_name
CLIENT_URL=http://localhost:5173
```

### 3. Install dependencies

```bash
npm install
npm --prefix backend install
npm --prefix frontend install
```

### 4. Start the app

```bash
npm run dev
```

| Service | URL |
| :-- | :-- |
| Frontend | `http://localhost:5173` |
| API | `http://localhost:3001/api` |
| Health check | `http://localhost:3001/api/health` |

Create an account, upload a text-selectable PDF, and optionally paste a job description.

### Useful commands

| Command | Description |
| :-- | :-- |
| `npm run dev` | Run backend and frontend together |
| `npm run build` | Build the frontend for production |
| `npm --prefix backend start` | Start the API only |
| `npm --prefix frontend run lint` | Lint the frontend |

## Environment Variables

| Variable | Required | Description |
| :-- | :-: | :-- |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | JWT signing secret, at least 32 characters |
| `GEMINI_API_KEY` | Yes | Gemini API key (server-side only) |
| `GEMINI_MODEL` | No | Gemini model to use |
| `CLIENT_URL` | Yes | Exact frontend origin, used for CORS |

## API Reference

All routes except health, register, and login require authentication.

### Core

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Sign in |
| `GET` | `/api/auth/me` | Get the current user |
| `POST` | `/api/auth/logout` | Revoke the current JWT and clear the cookie |
| `POST` | `/api/chat` | Ask the copilot: `{ "resumeId", "question", "history" }` |

### Resumes

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `GET` | `/api/resumes` | List your resumes |
| `POST` | `/api/resumes` | Create an empty resume |
| `POST` | `/api/resumes/analyze` | Upload a `resume` PDF with an optional `jobDescription` |
| `GET` | `/api/resumes/:id` | Get a resume |
| `PUT` | `/api/resumes/:id` | Save title, content, or job description |
| `POST` | `/api/resumes/:id/analyze` | Re-run analysis on saved content |
| `GET` | `/api/resumes/:id/export.pdf` | Export as PDF |
| `DELETE` | `/api/resumes/:id` | Delete a resume |

### Knowledge Graph

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `GET` | `/api/graph/resume/:id` | Get the evidence-grounded knowledge graph |
| `POST` | `/api/graph/resume/:id/rebuild` | Re-extract and normalize the graph from the resume |
| `GET` | `/api/graph/resume/:id/analysis` | Traversal, evidence quality, and competency gap report |
| `POST` | `/api/graph/resume/:id/enrich-github` | Enrich with public GitHub repository metadata (cached) |
| `GET` | `/api/graph/resume/:id/gnn-predict` | GNN link prediction, or fallback baseline |

### Simulation Studio

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `GET` | `/api/simulations` | List your simulation sessions |
| `POST` | `/api/simulations/start` | Generate a scenario, constraints, and rubric |
| `GET` | `/api/simulations/:id` | Get simulation state and conversation timeline |
| `POST` | `/api/simulations/:id/turn` | Submit an answer, score it, and advance the turn |
| `POST` | `/api/simulations/:id/hint` | Request a contextual hint |
| `POST` | `/api/simulations/:id/complete` | Finish the session and generate the report |
| `POST` | `/api/simulations/:id/sync-to-graph` | Add the outcome to the graph as verified evidence |

## Security Notes

- **Authentication:** JWTs are stored in an HttpOnly cookie and verified on protected routes.
- **Logout:** Logging out stores a SHA-256 digest of the token (never the raw token) in a blacklist with MongoDB TTL expiry that follows the token's expiration.
- **Access control:** Users can only read, update, export, or delete their own records.
- **Secrets:** Keep `JWT_SECRET` long and unique, keep the Gemini key on the server only, and never commit `.env`.
- **Cross-site deployment:** Configure `SameSite`, `Secure`, and CSRF protection to match your setup.
- **Uploads:** Files are held in memory with an 8 MB default limit. For high volume, move to private object storage and add rate limiting.
- **Exports:** Generated PDFs are never hosted publicly. They are streamed only after an ownership check.

## Limitations

- Only selectable-text PDFs are supported. Scanned or image-only PDFs need OCR, which is not included.
- The ATS score is an AI-generated heuristic and does not guarantee passing any employer's ATS.
- Gemini output can be wrong. Verify every suggested fact and never add untrue metrics or credentials.
- RAG uses lexical chunk retrieval, not embeddings or a vector database. Large corpora would need vector search and access controls.
- GNN link prediction falls back to a baseline when the GNN is not available.

## Troubleshooting

| Problem | Solution |
| :-- | :-- |
| MongoDB connection error | Confirm MongoDB is running and `MONGODB_URI` is correct. |
| AI features not working | Set `GEMINI_API_KEY` in `backend/.env` and restart the API. |
| No text found in PDF | Use a text-selectable PDF, or add OCR support. |
| Puppeteer fails to launch | Use a deployment image with Chromium dependencies and the required sandbox configuration. |
| Browser cannot reach the API | Confirm the API runs on port 3001 and `CLIENT_URL` matches the frontend origin exactly. |

## Further Reading

- [`PROJECT_REPORT.md`](PROJECT_REPORT.md): project overview and design report
- [`RESEARCH_EVALUATION.md`](RESEARCH_EVALUATION.md): research evaluation of the knowledge graph and simulation features

## License

No license file is currently included. Add one (for example MIT or Apache-2.0) before sharing the project publicly.
