# Investo Demo (Backend + Frontend snippets + Postman)

This is a ready-to-run demo package for **Investo** showing an end-to-end order flow scaffold
using **Kite Connect placeholders** and **SQLite** for local testing.

## What is included
- backend/ (Node.js + Express) using SQLite (better for local testing)
- frontend/ (React snippet and simple HTML snippet)
- postman_collection.json (to test endpoints)
- .env.example

## Quick start (local)
1. Install Node.js (v18+ recommended) and npm.
2. Extract the ZIP and `cd backend`.
3. `npm install`
4. Copy `.env.example` -> `.env` and set values. For demo, you can leave KITE keys blank and the adapter will run in mock mode.
5. `npm run dev`
6. Open a browser to `http://localhost:5000` to see the simple frontend index page and use the demo buttons.

## Notes
- This demo uses a mock Kite adapter if KITE_API_KEY is not provided.
- For a real Kite integration: fill KITE_API_KEY, KITE_API_SECRET, and set KITE_REDIRECT_URL to `http://localhost:5000/api/kite/callback`.
- The package is for development and demo purposes only. Do NOT use as-is in production.
