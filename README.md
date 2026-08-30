# Nauti

Voice agent for logistics: capture the client mandate, quote with carriers, negotiate, and close the commitment.

This repo is the project index. The code lives in three repositories.

```
                    ┌─────────────────────┐
                    │   nauti-frontend    │
                    │   Dashboard (UI)    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   nauti-backend     │
                    │   API + Firestore   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   nauti-engine      │
                    │   Prompts + agents  │
                    └─────────────────────┘
```

## Repositories

| Repo | What it is | Stack | Link |
|---|---|---|---|
| **nauti-frontend** | Command deck: mandate, call arena, trail, and commitment | Angular 21, Tailwind 4, DaisyUI | [karenurrea-dapta/nauti-frontend](https://github.com/karenurrea-dapta/nauti-frontend) |
| **nauti-backend** | Orchestration API, webhooks, and persistence | FastAPI, Firestore, Cloud Run | [karenurrea-dapta/nauti-backend](https://github.com/karenurrea-dapta/nauti-backend) |
| **nauti-engine** | Composes the system prompts for the 3 voice agents | OpenCode, Node 22 | [juanceledon/nauti-engine](https://github.com/juanceledon/nauti-engine) |

### [nauti-frontend](https://github.com/karenurrea-dapta/nauti-frontend)

Command deck dashboard. Shows the operation mandate, each carrier's status in The Arena, the auditable trail, and the commitment.

```bash
npm install
npm start          # http://localhost:4200
```

### [nauti-backend](https://github.com/karenurrea-dapta/nauti-backend)

FastAPI: clients, carriers, operations, calls, quotes, commitments, and voice-agent tools (`save-quote`, `commit-agreement`, `escalate`). Persistence in Firestore. Docs at `/docs`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m app.main   # http://localhost:8000/docs
```

### [nauti-engine](https://github.com/juanceledon/nauti-engine)

Generates the system prompts for the three voice agents, per transport mode (`terrestre` | `maritimo`):

- **Nauti Principal** — captures the mandate, fires quotes, picks the winner, and reports the commitment
- **Nauti Negociador** — negotiates price with each carrier (anti-ratchet, never closes)
- **Nauti Confirmador** — confirms the winning quote exactly as quoted, no negotiation

```bash
echo "OPENAI_API_KEY=sk-..." > .env
make run      # chat with Nauti Builder
make serve    # HTTP on :4096
make test
```

## Flow

1. The client sets origin, destination, max price, and date (mandate).
2. Nauti calls carriers, negotiates, and saves quotes through the backend.
3. It picks the best offer within the mandate and confirms the commitment.
4. The dashboard reflects live status: arena, logs, and agreement.

## Clone all three

```bash
git clone https://github.com/karenurrea-dapta/nauti-frontend.git
git clone https://github.com/karenurrea-dapta/nauti-backend.git
git clone https://github.com/juanceledon/nauti-engine.git
```
