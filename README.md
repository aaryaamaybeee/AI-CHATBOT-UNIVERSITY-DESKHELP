# KIET Skyline

Tap a building. Get your answer. Next.js + local JSON database + multi-agent query engine.

## Run
```
npm install
npm run dev
```
Open http://localhost:3000

## Optional Gemini
Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY`. Without a key the local answer engine is used.

## Structure
- `src/data/*.json`: demo database (regenerate buildings/docs with `python3 scripts/make-data.py`)
- `src/lib/agents.ts`: router, specialist agents, retrieval, verifier
- `src/app/api/chat/route.ts`: chat endpoint (keys stay on the server)
- `src/components/`: skyline, chat, modal

All facts are demo data. Replace the text in `src/data/docs.json` with verified KIET content.
