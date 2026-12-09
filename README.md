# EVPilot: EV Trip Planning Agent

A chatbot that plans trips for electric-vehicle drivers. Tell it where you're going and it finds the route, checks whether your battery is enough, and if not, finds charging stations and builds a charging plan: where to stop, how long to charge, and the total travel time.

> "I want to drive from Pune to Mumbai." → route and distance → battery check → charging stops → a Google Maps link with the stops added.

## Features

- **Guided chat**: the agent collects trip details, confirms them, and only then moves on, so you never get a plan built on a wrong guess.
- **Real routes and stations**: routing and geocoding from OpenRouteService, charging stations along the route from OpenChargeMap.
- **Exact charging plans**: stops, arrival and target battery, charge times and total time come from tested code, not from the LLM.
- **One-way and round trips**: a round trip reuses the same stations on the way back.
- **Google Maps link**: the route opens with charging stops as waypoints, with no Maps API key needed.
- **Change anything later**: update the battery, range or trip and everything after that step is planned again.
- **Accounts and saved chats**: sign up, reopen, end or delete past chats; dark mode.
- **Fast replies**: clear answers like "yes" or "20% and 50 km" are parsed by rules, so most turns make no LLM call.

## How it works

The conversation is a [LangGraph](https://langchain-ai.github.io/langgraph/) state machine. Each chat message runs the graph once, resumes from wherever the conversation was, and returns the next reply.

```
trip details → confirm trip → route (distance/time) → confirm route
   → battery & range → enough range? ── yes ──────────────────────┐
                              │                                     │
                              no → offer station search → find stations
                                     → offer charging plan → plan   │
                                                              ↓     ↓
                                     offer Google Maps link → link with stops as waypoints
                                                              → follow-up Q&A
```

**The LLM only handles language; code handles the numbers.**

- **Gemini** extracts structured data from what the user says (origin, destination, battery %, yes/no) and writes friendly replies.
- **Plain Python** does the real work. The charging plan in `backend/planner.py` is pure functions with no LLM or network, so it is deterministic and unit tested.
- **Server-side state**: each conversation's graph state is saved per user in SQLite. The browser sends only `{conversation_id, message}`, so the client cannot alter the route or the plan.

### Planning assumptions

The planner is a greedy algorithm: it always drives to the furthest station it can reach while keeping a safety reserve.

| Assumption | Value |
|---|---|
| Arrival reserve | never below 10% of full range |
| Charge target | 80% (fast charging slows down above that) |
| Max detour from the route | 5 km |
| Charge time, 0–100% | about 48 minutes (~50 kW charger, ~40 kWh pack) |
| Station search | one lookup about every 8 km along the route |
| Google Maps waypoints | up to 9 stops |

If no station is reachable somewhere on the route, the agent says exactly which stretch (km from–to) has the gap instead of inventing a plan.

## Tests

88 checks cover the planner (stop selection, round trips, charge times, message text, Maps links) and the rule-based reply parsing. They need no API keys.

```bash
cd backend
python test_planner.py     # 26 checks
python test_intent.py      # 62 checks
```

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS |
| Backend | Python, FastAPI, Uvicorn, SQLite, JWT auth |
| Agent | LangGraph, LangChain, Google Gemini (`gemini-3.1-flash-lite`) |
| External APIs | [OpenRouteService](https://openrouteservice.org/) (geocoding, routing), [OpenChargeMap](https://openchargemap.org/) (stations) |

## Quick start

You need Python 3.10+, Node.js 20+ and free API keys for [Google Gemini](https://aistudio.google.com/apikey), [OpenRouteService](https://openrouteservice.org/) and [OpenChargeMap](https://openchargemap.org/).

**1. Backend**

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.sample .env            # then fill in your keys (see Configuration)
uvicorn main:app --reload      # http://localhost:8000
```

**2. Frontend** (second terminal)

```bash
cd frontend
npm install
npm run dev                    # http://localhost:5173
```

Open http://localhost:5173, create an account and start chatting.

## Configuration

Backend variables in `backend/.env`:

| Variable | What it does |
|---|---|
| `GEMINI_API_KEY` | Google Gemini key (language understanding and replies) |
| `OPENROUTESERVICE_KEY` | Geocoding and routing |
| `OPENCHARGEMAP_KEY` | Charging station lookup |
| `JWT_SECRET` | Any long random string, e.g. `python -c "import secrets; print(secrets.token_urlsafe(32))"`. If empty, a random one is used and everyone is logged out on each restart |
| `CORS_ORIGINS` | Frontend origins allowed to call the API (default `http://localhost:5173`) |

Accounts and chats are stored in `backend/users.db` (SQLite, created automatically). The frontend calls `http://localhost:8000` unless `VITE_API_URL` is set.

## API

| Endpoint | Purpose |
|---|---|
| `POST /chat` | Send `{conversation_id, message}`, get the next reply (and an `input_request` telling the UI which options or sliders to show) |
| `GET /conversations`, `GET /conversations/{id}` | List chats, reopen one |
| `POST /conversations/{id}/end`, `DELETE /conversations/{id}` | End a chat (no more messages) or delete it |
| `POST /auth/signup`, `/auth/login`, `GET /auth/me` | Accounts; also profile, password and account deletion (which deletes the user's chats) |

## Project structure

```
backend/
├── main.py           LangGraph nodes and routers, /chat endpoint, API clients
├── planner.py        charging plan logic (stops, charge times, Maps link)
├── intent.py         rule-based yes/no and battery/range parsing
├── auth.py           signup, login, profile (SQLite, scrypt, JWT)
├── conversations.py  saved chats
└── test_*.py         unit tests
frontend/src/
├── pages/            Landing, Login, Signup
├── components/       chat view, sidebar, plan card, trip info bar, settings
└── App.jsx           chat page
```

## Limitations and roadmap

- Charging times assume one typical fast charger (~50 kW) and a ~40 kWh pack. Per-vehicle and per-charger power are not modelled yet.
- Station data comes from OpenChargeMap, which can be incomplete or out of date. Live availability is not checked.
- Range is what the user tells the agent. It does not adjust for speed, load, temperature or terrain.
- The agent has no end-to-end evaluation of its language understanding yet. Only the planner and the reply parser are tested.
- Meant for local use. Not deployed.
