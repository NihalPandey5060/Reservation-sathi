# Reservation Sathi: Fast, Fair Railway Booking

> Your travel companion for railway booking. A booking and reservation system built for speed, fairness and zero double bookings, with a live seat map and AI assistance.

**Status:** planning, stage 0
**Name:** Reservation Sathi (repo name: `reservation-sathi`). "Sathi" means companion in Hindi.
**Team:** 5 people working as a relay with overlap (see [Team workflow](#6-team-workflow)).

---

## Table of contents

1. [What we are building](#1-what-we-are-building)
2. [Problems we solve](#2-problems-we-solve)
3. [Features](#3-features)
4. [Architecture](#4-architecture)
5. [Tech stack](#5-tech-stack)
6. [Team workflow](#6-team-workflow)
7. [Build plan (step by step)](#7-build-plan-step-by-step)
8. [Data model](#8-data-model)
9. [API overview](#9-api-overview)
10. [Booking flow](#10-booking-flow)
11. [Seat map UI](#11-seat-map-ui)
12. [AI features](#12-ai-features)
13. [Testing and proof](#13-testing-and-proof)
14. [Repository structure](#14-repository-structure)
15. [Running the project](#15-running-the-project)
16. [Rules for working with AI tools](#16-rules-for-working-with-ai-tools)
17. [Future scope](#17-future-scope)

---

## 1. What we are building

A web application for searching trains and booking specific seats or berths, designed to stay fast and correct under heavy load (think Tatkal-style rushes). Users see a live seat map, pick a seat, pay, and get an e-ticket. Behind the scenes, the system guarantees that two people can never hold the same seat.

## 2. Problems we solve

| Typical problem | Our approach |
| --- | --- |
| Crashes during rush hours | Virtual waiting room: users get a queue position and ETA instead of an error |
| Double booking or seat conflicts | Redis seat holds with expiry, plus a database constraint as the final safeguard |
| Money deducted but no ticket | Idempotency keys, a payment state machine, automatic refund job |
| Captcha frustration | Behavior-based bot detection, OTP/passkey login, rate limiting |
| Slow search | Cached results, read-friendly indexes, precomputed routes |
| Confusing waitlist status | Plain-language status with a confirmation probability |

## 3. Features

### Core (must have)

- [ ] Registration and login (OTP), saved passenger profiles
- [ ] Train search by route, date and class, with filters and sorting
- [ ] Live seat/berth map with real-time availability
- [ ] Seat hold with countdown, booking, and payment
- [ ] E-ticket with QR code
- [ ] Cancellation with automatic refund calculation
- [ ] Booking history and PNR status
- [ ] Admin panel for trains, routes, schedules and pricing

### Differentiators (we build these)

- [ ] Virtual waiting room with live queue position
- [ ] Payment safety net with guaranteed auto-refund
- [ ] Waitlist confirmation predictor
- [ ] Split-journey finder (combine two trips when the direct train is full)
- [ ] Natural language booking assistant (including Hinglish)
- [ ] Behavior-based bot detection

### Stretch (only if time remains)

- [ ] Auto-snipe: auto-book when a seat on a full train opens up
- [ ] Group booking room with split payment
- [ ] Trip companion (delay alerts and alternatives)
- [ ] Price and availability heatmap calendar
- [ ] Verified ticket transfer
- [ ] Policy chatbot (RAG over refund and cancellation rules)
- [ ] Low-bandwidth PWA mode
- [ ] Agent-safe booking API (spending caps, human confirmation, audit log)
- [ ] Flying-train confirmation animation

## 4. Architecture

```
        Web app / PWA (React)  <-- WebSocket: live seat updates
                 |
                 | HTTPS
                 v
        API gateway: auth, rate limit, bot score
           |                         |
           v                         v
   Waiting room              Core backend
   (queue + tokens)          Auth | Search | Booking | Payment | Notify
                                |        |         |
                                v        v         v
                          PostgreSQL   Redis    Message queue
                          (truth)      (locks,   (async jobs)
                                       cache)        |
                                                     v
                                          AI service (Python / FastAPI)
                                          predictor | NL parser | bot scorer

   Observability: Prometheus + Grafana, load tests with k6
```

Key decisions:

- **Modular monolith** for the core backend, with a separate AI service. This avoids microservice overhead for a small team while keeping clean module boundaries.
- **PostgreSQL is the source of truth.** Constraints in the database make double booking impossible even if application code has a bug.
- **Redis holds temporary seat locks** that expire automatically.
- **The message queue** handles slow work (emails, SMS, refunds, PDF tickets) so booking responses stay fast.
- **The AI never decides who gets a seat or touches money.** Classical ML handles predictions, an LLM only converts language to structured data, and the booking path stays deterministic.

## 5. Tech stack

Default choices (change them in `DECISIONS.md` before Stage 1 ends, never later):

| Layer | Choice |
| --- | --- |
| Frontend | React (Vite), SVG seat map, Framer Motion for animations |
| Backend | Node.js with Express (TypeScript recommended) |
| Database | PostgreSQL |
| Cache and locks | Redis |
| Queue | RabbitMQ |
| AI service | Python with FastAPI, scikit-learn / XGBoost |
| LLM | Any API-based LLM with tool calling (confirm which one in `DECISIONS.md`) |
| Realtime | WebSocket (Socket.IO or ws) |
| Infra | Docker Compose |
| Monitoring | Prometheus and Grafana |
| Load testing | k6 or Locust |

If the team is more comfortable with Java and Spring Boot, use that for the backend instead. Decide once, write it down, and do not switch mid-project.

## 6. Team workflow

We work as a **relay with overlap**: ownership passes from person to person in order, while the next person prepares in parallel (reads the contract, writes tests, builds screens against mock data). Every person uses their own AI chat, and those chats do not share memory, so **the files in this repository are the team's memory**.

### Shared files

| File | Purpose | Updated by |
| --- | --- | --- |
| `PROJECT_CONTEXT.md` | Stack, versions, folder structure, naming rules | Integrator (P1) |
| `API_CONTRACT.md` | Every endpoint with request and response JSON | Anyone, after telling the team |
| `HANDOFF.md` | Done, left, how to run, known bugs, next steps | Each person when they finish |
| `DECISIONS.md` | Why we chose things, so nobody undoes them | Whoever decides |

### Handoff routine

**Person finishing:**

1. The project runs with one command (`docker compose up`) and tests pass.
2. Ask your AI: "Update HANDOFF.md based on what we did: done, left, how to run, bugs, next steps." Read it and fix mistakes.
3. Commit, push your branch, open a pull request.

**Person starting:**

1. Pull the code and run it. If it does not run, the previous person fixes it first.
2. Open a new AI chat and paste `PROJECT_CONTEXT.md`, `API_CONTRACT.md`, `HANDOFF.md` and the files you will touch.
3. Start with: "Here is the project context and handoff. Read it, summarize your understanding, and tell me what you will build next. Do not change existing interfaces."

### Git rules

- One branch per person (`p1-foundation`, `p2-auth-search`, ...), merged by the integrator (P1) through pull requests.
- Never push directly to `main`.
- Never change `API_CONTRACT.md` alone: change it, tell everyone, then write the code.

### Definition of done (for every stage)

- It runs with one command.
- It has at least basic tests.
- `HANDOFF.md` is updated.
- The owner can explain every part of their code (viva ready).

## 7. Build plan (step by step)

Tick the boxes as you go. Each stage ends with a handoff.

### Stage 0: Setup (whole team, short)

- [ ] Create the GitHub repo and add all 5 members
- [ ] Add this README
- [ ] Create `PROJECT_CONTEXT.md`, `API_CONTRACT.md` (empty skeleton), `HANDOFF.md`, `DECISIONS.md`
- [ ] Confirm the tech stack and write it in `DECISIONS.md`
- [x] Final project name chosen: Reservation Sathi
- [ ] Agree on the submission deadline and a mid-point check date

### Stage 1: Foundation (P1)

- [ ] Repo structure and `docker-compose.yml` (Postgres, Redis, RabbitMQ)
- [ ] DB schema and migrations
- [ ] Seed data: stations, trains, routes, coaches, seats
- [ ] API contract for all core endpoints
- [ ] Base UI layout and routing
- [ ] Seat map component using mock JSON data
- [ ] Update `HANDOFF.md`

### Stage 2: Auth and Search (P2)

- [ ] Registration, OTP login, session handling
- [ ] Passenger profiles
- [ ] Station autocomplete and train search APIs
- [ ] Availability by class and date
- [ ] Search results UI with filters and sorting
- [ ] Update `HANDOFF.md`

### Stage 3: Booking core (P3)

- [ ] Redis seat lock with expiry
- [ ] Booking transaction (lock to permanent booking)
- [ ] Database constraint against double booking
- [ ] WebSocket live seat updates
- [ ] Connect the seat map to real data
- [ ] Concurrency test: many parallel requests for the same seat, exactly one wins
- [ ] Update `HANDOFF.md`

### Stage 4: Payment and reliability (P4)

- [ ] Payment state machine and idempotency keys (use a mock payment gateway)
- [ ] Automatic refund job and cancellation rules
- [ ] Message queue workers (notifications, tickets)
- [ ] Waiting room with queue tokens
- [ ] E-ticket with QR code and PNR status
- [ ] Update `HANDOFF.md`

### Stage 5: AI and proof (P5)

- [ ] Synthetic data generator and waitlist predictor
- [ ] Natural language booking (LLM to structured search, user confirms)
- [ ] Bot detection (anomaly scoring on request patterns)
- [ ] Split-journey finder
- [ ] Load test and Grafana dashboard
- [ ] Final polish, animations, demo script, report
- [ ] Update `HANDOFF.md`

### Overlap rule

While person N builds, person N+1 reads the API contract, writes tests, and builds UI against mock responses. When the handoff arrives, they plug in the real backend.

### Mid-point check

At the halfway point of the timeline, compare what is actually done with this plan. Cut scope (move items to Stretch) instead of letting the last person absorb the delay.

## 8. Data model

Main tables (final column details live in the migrations):

| Table | Purpose |
| --- | --- |
| `users` | Accounts and login info |
| `passengers` | Saved traveller profiles linked to a user |
| `stations` | Station code, name, city |
| `trains` | Train number, name, type |
| `train_stops` | Ordered stops per train with arrival and departure times |
| `coaches` | Coach number and class (Sleeper, 3AC, 2AC, ...) per train |
| `seats` | Seat or berth number, type (lower, middle, upper, side) per coach |
| `trips` | A train running on a specific date |
| `seat_bookings` | Which seat is booked on which trip, for which part of the journey |
| `bookings` | A booking (PNR), status, total fare |
| `booking_passengers` | Passengers on a booking and their seats |
| `payments` | Payment attempts, status, idempotency key |
| `refunds` | Refund records and status |
| `waitlist` | Waitlisted requests with position |

### Double-booking protection

A seat can be sold for different parts of the same journey (for example A to B, then B to C), so a plain unique constraint is not enough. Store each booking with a stop range and let PostgreSQL reject overlapping ranges:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- seat_bookings has: trip_id, seat_id, from_seq, to_seq
ALTER TABLE seat_bookings
  ADD CONSTRAINT no_overlapping_seat_booking
  EXCLUDE USING gist (
    trip_id WITH =,
    seat_id WITH =,
    int4range(from_seq, to_seq) WITH &&
  );
```

If the team wants a simpler first version, book seats for the full journey only and upgrade to segment-based booking later (the split-journey feature needs it).

## 9. API overview

Final request and response shapes live in `API_CONTRACT.md`. Planned endpoints:

| Area | Endpoint (planned) |
| --- | --- |
| Auth | `POST /auth/otp/request`, `POST /auth/otp/verify`, `POST /auth/logout` |
| Passengers | `GET/POST/PUT/DELETE /passengers` |
| Search | `GET /stations?q=`, `GET /trains/search?from=&to=&date=&class=` |
| Seats | `GET /trips/:id/coaches/:coachId/seats` |
| Hold | `POST /trips/:id/hold`, `DELETE /holds/:id` |
| Booking | `POST /bookings`, `GET /bookings`, `GET /bookings/:pnr` |
| Payment | `POST /payments`, `POST /payments/webhook` |
| Cancel | `POST /bookings/:pnr/cancel` |
| Waiting room | `POST /queue/join`, `GET /queue/status` |
| AI | `POST /ai/parse-query`, `GET /ai/waitlist-probability` |
| Admin | `/admin/trains`, `/admin/trips`, `/admin/pricing` |
| Realtime | WebSocket channel per trip for seat state changes |

## 10. Booking flow

1. User joins the waiting room during rush hours and is admitted in controlled batches.
2. Search runs against cached data and returns availability.
3. User selects a seat. The system places a Redis lock with a timer (for example 10 minutes).
4. User enters passenger details. A payment attempt is created with an idempotency key.
5. On payment success, one database transaction confirms the booking and turns the lock into a permanent record.
6. The queue generates the ticket and sends notifications.
7. If payment fails or times out, the lock is released. If money was taken without a confirmed booking, the refund job runs automatically.

## 11. Seat map UI

- Each coach is an SVG or CSS grid with numbered seats. Layouts differ per class (Sleeper 72 berths, 3AC 64, 2AC 48).
- Seat states: **Available**, **Selected** (by you), **Held** (by someone else, with countdown), **Booked**.
- The WebSocket pushes state changes so a seat turns grey the moment another user holds it.
- Build it first with mock JSON, then connect real data in Stage 3.
- After a confirmed booking, play the flying-train animation (cosmetic, done last).

## 12. AI features

Rule: **machine learning for predictions, an LLM only for language, and the booking path stays deterministic.**

| Feature | Type | What it does |
| --- | --- | --- |
| Waitlist predictor | ML (logistic regression or XGBoost) | Predicts the chance a waitlisted ticket confirms. Uses days to departure, waitlist position, route, day of week, season, class. |
| Natural language booking | LLM with tool calling | Turns "Pune to Delhi next Friday, cheapest AC, lower berth" into a structured search. Backend validates it, user confirms before anything is booked. |
| Bot detection | Anomaly detection | Scores request patterns (speed, retries, many accounts per device) instead of showing captchas. |
| Option ranking | Scoring function | Ranks results by price, duration, confirmation probability and layover, with user-adjustable weights. |

Note on data: we will not have real railway data, so the predictor trains on a **synthetic data generator** with realistic patterns (more cancellations near festivals, more last-day cancellations). State this openly in the report and demo, and report accuracy and calibration.

## 13. Testing and proof

The strongest proof is a load test that shows the system holds up.

- **Concurrency test:** many parallel requests for the same seat, exactly one succeeds.
- **Load test (k6 or Locust):** thousands of simulated users competing for a limited number of seats.
- **Targets to report:** zero double bookings, stable response times, queue draining correctly, no lost payments.
- **Dashboard:** Grafana showing bookings per second, latency and error rate during the test.
- **Unit and integration tests** for the booking, payment and refund logic.

Record the actual numbers in the final report. Do not claim numbers we did not measure.

## 14. Repository structure

```
reservation-sathi/
├── README.md
├── PROJECT_CONTEXT.md
├── API_CONTRACT.md
├── HANDOFF.md
├── DECISIONS.md
├── docker-compose.yml
├── frontend/          # React app, seat map component
├── backend/           # API: auth, search, booking, payment, queue
│   ├── src/
│   ├── migrations/
│   └── tests/
├── ai-service/        # FastAPI: predictor, NL parser, bot scorer
├── load-tests/        # k6 or Locust scripts
├── monitoring/        # Prometheus and Grafana config
└── docs/              # diagrams, report, demo script
```

## 15. Running the project

To be filled in by P1 at the end of Stage 1. Target experience:

```bash
git clone <repo-url>
cd reservation-sathi
cp .env.example .env
docker compose up
```

Then open the frontend at `http://localhost:3000` (port to be confirmed).

## 16. Rules for working with AI tools

Everyone on the team uses AI assistants. These rules keep the pieces compatible:

1. **Start every new AI chat** by pasting `PROJECT_CONTEXT.md`, `API_CONTRACT.md`, `HANDOFF.md` and only the files you will touch.
2. **Tell the AI not to change existing interfaces.** If an interface must change, update the contract first and inform the team.
3. **Run and test everything.** AI-written code can look correct and still be wrong, especially concurrency logic. Do not trust it until it passes your tests.
4. **Check libraries and versions.** AI tools sometimes use functions that do not exist or have changed. Pin versions in `PROJECT_CONTEXT.md`.
5. **Paste real errors.** Give the AI the actual error message and the relevant code, not a loose description.
6. **Understand before merging.** Ask the AI to explain your code line by line. You will be asked about it in the viva.
7. **Keep prompts focused.** Pasting the whole project gives worse answers than pasting the relevant files.
8. **Never paste secrets** (API keys, passwords) into any AI chat. Use `.env` files and keep them out of Git.

## 17. Future scope

Ideas beyond this project: auto-snipe for full trains, group booking with split payment, trip companion with delay alerts, price heatmap calendar, verified ticket transfer, policy chatbot, low-bandwidth PWA mode, accessibility and safety seat preferences, carbon footprint labels, and an agent-safe booking API with spending caps and human confirmation.

---

*Update this README whenever a decision changes. If this file and reality disagree, fix this file.*
