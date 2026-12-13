# Sentinel API Gateway

[![CI](https://github.com/lithincg/sentinel-api-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/lithincg/sentinel-api-gateway/actions/workflows/ci.yml)

**Live Demo:** https://sentinel.lithincg.in *(allow ~30s for cold start)*

A Spring Boot 3.4 API gateway pairing dual stateless authentication (JWT user sessions and hashed API keys) with Redis-backed sliding-window rate limiting, graceful in-memory/DB failover during Redis outages, Prometheus/Grafana observability, and load-tested performance (**96.6% latency reduction**, **24x throughput**).

---

## Performance

Offloading API key verification from per-request BCrypt to Redis SHA-256 lookups reduced stress latency by **96.6%** and increased throughput **24x** in k6 load tests ([full methodology & results](./LOAD_TESTING.md)):

| Test | VUs | Avg Latency | P95 Latency | Throughput | Failure Rate |
|---|---|---|---|---|---|
| Pre-cache baseline | 20 | 61.59ms | 68.85ms | 42.46 req/s | 24.25% (429) |
| Pre-cache stress | 50 | 439.4ms | 761.29ms | 111.94 req/s | 16.07% (401) |
| Post-cache baseline | 20 | 3.7ms | 4.67ms | 47.09 req/s | 30.74% (429) |
| Post-cache stress | 50 | 15.15ms | 27.34ms | 2,744 req/s | 1.80% (401) |

- Higher `429` share at post-cache baseline occurs because ~2ms cached auth hits the `100 req/min` sliding window faster than ~60ms BCrypt verification.
- Pre-cache stress `401`s were caused by BCrypt thread contention under 50 concurrent users (eliminated by Redis caching).

---

## Architecture & Design Decisions

```
Request
  │
  ▼
RateLimiterFilter   ──► Redis Sorted Set + atomic Lua script (100 req / 60s)
  │                     Falls back to ConcurrentHashMap if Redis is down
  ▼
JwtAuthFilter       ──► Validates Bearer JWT; skips when X-API-KEY is present
  │
  ▼
ApiKeyAuthFilter    ──► SHA-256 lookup in Redis (5-min TTL)
  │                     Cache miss: PostgreSQL + BCrypt verify -> populate cache
  ▼
Controller
```

- **Sliding window + atomic Lua script:** Tracks per-key timestamps in a Redis sorted set and executes check + insert atomically via Lua (`ZREMRANGEBYSCORE` / `ZCARD` / `ZADD`), preventing boundary bursts and race conditions (`429` + `Retry-After: 60`).
- **SHA-256 lookup hash + instant revocation:** Raw API keys are never stored. Persisting a deterministic SHA-256 lookup hash alongside the BCrypt hash lets `DELETE /api/keys/{id}` deactivate the DB row *and* evict the Redis cache entry immediately (returning `404` on unauthorized ownership checks).
- **Graceful Redis outage fallback:** Falls back to atomic per-instance `ConcurrentHashMap` rate tracking and PostgreSQL/BCrypt key verification when Redis is unreachable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Java 21, Spring Boot 3.4 |
| Security | Spring Security (stateless JWT + API key filter chains) |
| Rate Limiting | Redis 7.2 (sorted sets + Lua), atomic in-memory fallback |
| Database | PostgreSQL 16, Flyway (`V1`–`V2`) |
| Observability & Load | Micrometer, Prometheus, Grafana, k6 |
| CI & Deployment | GitHub Actions, Docker, Render, Neon, Upstash |

---

## API Overview

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/register`, `/api/auth/login` | Public | Register user and issue JWT |
| `POST` | `/api/keys` | JWT | Generate API key (returned once) |
| `GET` | `/api/keys` | JWT | List user's active/revoked key metadata |
| `DELETE` | `/api/keys/{id}` | JWT | Revoke key + evict Redis cache (`404` if not owner) |
| `GET` | `/api/dummy` | JWT / API Key | Authenticated load-test endpoint |
| `GET` | `/health`, `/actuator/prometheus` | Public | Health check and Prometheus metrics |

---

## Run & Test

```bash
docker compose up --build   # Gateway (:8080), Prometheus (:9090), Grafana (:3000)
./mvnw test                 # Unit, 1,000-thread concurrency, and Testcontainers PostgreSQL ITs
```

- **`RateLimiterTest`:** 1,000-thread `CountDownLatch` concurrency test verifying exact `100` allowed / `900` blocked isolation.
- **`UserServiceTest` & `ApiKeyAuthFilterTest`:** SHA-256 lookup generation, ownership-enforced revocation, Redis cache eviction, and outage DB/BCrypt fallback.
- **`AuthControllerIT` & `SentinelGatewayApplicationTests`:** Testcontainers integration checks against PostgreSQL 16 (run in GitHub Actions CI alongside `docker build`).
