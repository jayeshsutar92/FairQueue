# FairQueue

A fairness-first, high-concurrency ticket booking prototype inspired by IRCTC Tatkal. Instead of letting thousands of users hammer the database in a fastest-click-wins race, FairQueue absorbs traffic spikes in a Redis FIFO waiting room, admits users in bounded batches, and confirms seats atomically in PostgreSQL.

**Live Deployment:** [Frontend (Vercel)](https://fair-queue.vercel.app/) · [Backend API & Swagger (Render)](https://fairqueue.onrender.com/docs)

---

## 1. The "Why"

Traditional Tatkal-style booking drops expose inventory directly to every concurrent client at once. Success rewards whoever clicks fastest or has the lowest network latency, while stampeding requests overwhelm database connections and trigger lock contention.

FairQueue shifts from **fastest-click-wins** to **fairness-first traffic shaping**:
- **Protects the database:** All incoming demand lands in Redis first; only a bounded cohort enters seat selection at a time.
- **Enforces arrival order:** Users are queued by server-assigned millisecond timestamps rather than client retry speed.
- **Prevents double booking:** Short-lived distributed locks decouple seat selection from final PostgreSQL confirmation.

---

## 2. Requirements Gathering

Initial scope was derived from high-concurrency Tatkal failure modes and captured in [`fairqueue-stack/README.md`](./fairqueue-stack/README.md) and [`fairqueue-stack/API.md`](./fairqueue-stack/API.md):
- **Core Flow:** Authenticated users browse seeded trains (3 routes, 4 coaches × 12 seats each), join a per-train FIFO queue, watch live queue updates, lock an available seat with a countdown TTL, and complete mock payment.
- **Concurrency & Abuse Controls:** Bounded batch admission (`ADMISSION_BATCH`, `MAX_ADMITTED_PER_TRAIN`), automatic lock expiration (`LOCK_TTL_SECONDS=90`), and per-IP/path sliding-window rate limiting (`RATE_LIMIT_MAX=30` per `10s`).
- **Auth & Ops:** Email/password signup and login, 6-digit OTP login, 3-step password reset, plus an admin dashboard (`admin@fairqueue.local`) for live Redis/Postgres metrics, demo resets, and user management.
- **Explicit Demo Boundaries:** Mock payment simulation (`1499` INR) and dev OTP flags replace external payment gateways and SMTP delivery; schema creation and seed data run automatically at startup rather than via separate migration scripts.

---

## 3. Approach & Architectural Decisions

| Layer | Choice | Why / Trade-off |
|---|---|---|
| **Queueing** | Redis 7 Sorted Sets (`q:waiting:{train_id}`) + Sets (`q:admitted:{train_id}`) | Millisecond-scored `ZADD` and atomic `ZPOPMIN` in a background `admission_loop` guarantee strict FIFO ordering and cap active shoppers without touching Postgres. |
| **Seat Locking** | Redis `SET NX EX` (90s TTL) + atomic SQL `UPDATE` | Keeps seat holds fast and self-expiring in Redis, while `UPDATE seats SET status='booked' WHERE id=$1 AND status='available'` in Postgres acts as the final source of truth if a lock expires mid-checkout. |
| **Realtime UX** | WebSocket (`/ws/queue`, 1.5s push) + HTTP polling fallback | Streams live queue rank, depth, and ETA without client polling storms; seat maps (2.5s) and admin stats (2.0s) use simple interval fetches to keep server state stateless. |
| **Backend** | FastAPI + SQLAlchemy 2.0 Async (`asyncpg`) + custom PBKDF2/HS256 JWT | Single async event loop handles HTTP, WebSocket streams, and the `admission_loop` background task with zero heavy auth/ORM middleware overhead. |
| **Frontend** | Next.js 14 (App Router) + React 18 + Tailwind/CSS tokens | Lightweight SPA using local React hooks, `localStorage` JWT caching, and bespoke zero-dependency auth/booking components (`lib/api.js`, `components/auth/ui.jsx`). |
| **Load Testing** | Locust (`locust/locustfile.py`) | Simulates Tatkal traffic bursts (`TatkalUser`) to verify bounded admission, `409` seat-lock conflicts, and `429` rate limits under contention. |

---

## 4. Challenges Solved

- **Production Config & Environment Alignment:** Resolved mismatches between `backend/app/config.py`, `.env.example`, and deployed environment variables—restoring queue tuning settings (`ADMISSION_INTERVAL_MS`, `MAX_ADMITTED_PER_TRAIN`, `LOCK_TTL_SECONDS`) and updating `frontend/app/lib/api.js` to dynamically target `localhost:8000` locally and `https://fairqueue.onrender.com` in production.
- **CORS Failures on Error Responses:** Replaced wildcard CORS settings (incompatible with `allow_credentials=True`) with explicit Vercel/local origin allowlists, and updated `global_exception_handler` in `main.py` to attach CORS headers on HTTP `500` responses so browser clients surface real errors instead of opaque CORS blocks.
- **OTP & Password Reset Flow Wiring:** Standardized OTP hashing on salted PBKDF2-HMAC-SHA256 (`verify_otp`), added a dedicated `/auth/password/verify` endpoint issuing a one-time `reset_token` before `/auth/password/reset`, and aligned frontend state transitions across `OtpScreen.jsx` and `ForgotPasswordScreen.jsx`.
- **Database & Redis Coordination:** Added `psycopg2-binary` alongside `asyncpg` in `requirements.txt`, automated idempotent schema/seed initialization in `seed.py:init_db_and_seed()`, and paired Redis lock re-verification with an atomic conditional SQL update in `/payment/process` to prevent race-condition bookings.

---

## 5. Feedback & Iteration Loop

**Observed Engineering Iterations:**
- **Production Auth & API Audits:** Verified live OpenAPI contracts (`openapi_live.json`) and auth endpoints (`audit_auth2.log`), leading directly to the CORS, dev-OTP flag (`SHOW_DEV_OTP` / `RETURN_DEV_OTP`), and password-reset token fixes.
- **Contention Verification:** Built the Locust suite (`fairqueue-stack/locust/locustfile.py`) to stress-test queue admission rates, `409` lock conflicts, and `429` rate limiting.

**User Feedback (Placeholder):**
- *No external user feedback or usability notes are recorded in the repository yet. Real user test findings and conversion/drop-off observations will be logged here as sessions are conducted.*

---

## Quick Start

```bash
cd fairqueue-stack
docker compose up --build
```

- **Frontend:** http://localhost:3000
- **Backend Swagger:** http://localhost:8000/docs
- **Locust UI:** http://localhost:8089
- **Full API & Env Reference:** [`fairqueue-stack/README.md`](./fairqueue-stack/README.md) · [`fairqueue-stack/API.md`](./fairqueue-stack/API.md)
