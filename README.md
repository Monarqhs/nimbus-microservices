# Nimbus — Weather Microservices

A mini weather application project built with Go to learn **microservices architecture** step by step. Every service uses the same *layered architecture* (Controller → Service → Repository → Model), while the actual learning focus sits on what happens **between** services: data ownership, synchronous communication, asynchronous events, partial failure, and observability.

> **Purpose note.** This repo is deliberately built as a *learning project* with a clear phased order. It's not a product. But every pattern used here is the same pattern you'll use in a production project.

---

## Table of Contents

- [Why a Weather App](#why-a-weather-app)
- [Architecture](#architecture)
- [Service Map](#service-map)
- [Architectural Principles](#architectural-principles)
- [Repository Structure](#repository-structure)
- [Anatomy of One Service](#anatomy-of-one-service)
- [API Contract](#api-contract)
- [Event Contract](#event-contract)
- [Tech Stack](#tech-stack)
- [Learning Roadmap](#learning-roadmap)
- [Running Locally](#running-locally)
- [Deployment to a VPS](#deployment-to-a-vps)
- [Code Conventions](#code-conventions)
- [Testing](#testing)
- [References](#references)

---

## Why a Weather App

A weather app looks trivial, but it has properties that are just right for learning microservices:

| Property | Why it matters |
|---|---|
| Has an external dependency that can be slow/down | Circuit breaker, retry, timeout, and fallback get a real reason to exist — not just theory |
| Data has a natural TTL | Caching strategy makes sense instead of being premature optimization |
| Has per-user state (favorites, alerts) | Requires auth and separate data ownership |
| Has an event that's naturally asynchronous | Weather notifications are an honest async use case, not a forced one |
| The domain is easy to understand | Mental energy goes into learning architecture, not into understanding the business domain |

---

## Architecture

```
                       ┌──────────────────────┐
                       │  Web / Mobile Client │
                       └──────────┬───────────┘
                                  │ HTTPS
                       ┌──────────▼───────────┐
                       │     API Gateway      │  :8080
                       │  routing, JWT check, │
                       │  rate limit, CORS    │
                       └──┬────────┬────────┬─┘
                          │        │        │
          ┌───────────────┘        │        └────────────────┐
          │                        │                         │
   ┌──────▼──────┐         ┌───────▼───────┐         ┌───────▼────────┐
   │Auth Service │         │Location Svc   │◄────────┤ Weather Svc    │
   │   :8081     │         │    :8082      │  REST   │    :8083       │
   │             │         │               │  (sync) │                │
   │users, JWT,  │         │geocoding,     │         │forecast, cache,│
   │favorites    │         │city lookup    │         │provider adapter│
   └──────┬──────┘         └───────┬───────┘         └───────┬────────┘
          │                        │                         │
     ┌────▼────┐              ┌────▼────┐               ┌────▼────┐    ┌──────────────┐
     │auth-db  │              │loc-db   │               │weather- │    │ Open-Meteo   │
     │postgres │              │postgres │               │db       │    │ (primary)    │
     └─────────┘              └─────────┘               └─────────┘    │ OpenWeather  │
          │                                                  │         │ (fallback)   │
          │ publish                                          │ publish └──────────────┘
          │ user.registered                                  │ weather.updated
          │                                                  │
          └──────────────────┬───────────────────────────────┘
                             │
                    ┌────────▼─────────┐
                    │  NATS JetStream  │  :4222
                    └────────┬─────────┘
                             │ subscribe (durable)
                    ┌────────▼─────────┐      ┌──────────┐
                    │ Notification Svc │──────┤ notif-db │
                    │      :8084       │      │ postgres │
                    │ alert rules,     │      └──────────┘
                    │ email dispatch   │
                    └──────────────────┘
```

**Supporting infrastructure:** Redis (cache + rate limit), Jaeger (tracing), Prometheus + Grafana (metrics), MailHog (fake SMTP for dev).

---

## Service Map

| Service | Port | Data Ownership | Reason to Exist Separately |
|---|---|---|---|
| **gateway** | 8080 | — (stateless) | The single public entry point. Holds *cross-cutting concerns* so they aren't duplicated in every service. |
| **auth** | 8081 | `users`, `favorite_locations` | Owner of identity. Issues JWTs. The only one allowed to touch user data. |
| **location** | 8082 | `locations` (geocoding cache) | Shared by Weather and Gateway. Has a different data lifecycle (locations rarely change, weather changes hourly). |
| **weather** | 8083 | `observations` | The only one that talks to the external provider. The failure isolation point. |
| **notification** | 8084 | `alert_rules`, `notification_log` | Works asynchronously and can be slow (sending emails). Must not block the user request. |

### Why not fewer?

Each service above answers one learning question that no other service can answer:

- **Location** → "How does one service call another synchronously, and what happens when the callee is down?"
- **Weather** → "How do I isolate an external dependency I don't control?"
- **Notification** → "How do I separate slow work from the request path, and what are the consequences?"

Remove any one of them, and one core lesson disappears.

### Why not more?

Because every additional service adds operational cost (one more Dockerfile, one more DB, one more migration, one more deploy) without adding a new concept. Five is enough to surface **all** the classic microservices problems at a scale one person can still hold in their head.

---

## Architectural Principles

### 1. Database per service — no compromise

Every service has its own PostgreSQL instance. **No** shared database, **no** shared schema, **no** cross-service JOIN.

```
✅ weather-service → HTTP GET location-service/internal/v1/geocode
❌ weather-service → SELECT * FROM location_db.locations
```

This feels inconvenient, and that's the point. That friction is exactly what teaches you why service boundaries need to be chosen carefully. If two services keep calling each other for the same piece of data, that's a signal the boundary is wrong.

### 2. Dependencies flow inward

```
Controller → Service → Repository → Model
                    ↘ Client (outbound)
```

`Service` may call `Repository` and `Client`. `Repository` **must not** call `Service`. `Model` knows nothing about HTTP.

### 3. Client is a first-class citizen

This is the only structural addition compared to layered architecture in a monolith. The `internal/client/` layer sits alongside `internal/repository/` — both are *outbound adapters*, the only difference being one talks to a database and the other talks over the network.

```
internal/
├── repository/   ← outbound to the database (owned by this service)
└── client/       ← outbound to other services / external APIs
```

Both are declared as **interfaces** at the service layer, so they can be mocked in tests.

### 4. No synchronous call chains longer than one hop

`gateway → weather → location` is already two hops, and that's the limit. If you need a third hop, that's a sign the data should be cached or moved through an event instead.

### 5. Every request has an identity

`X-Correlation-ID` is generated at the gateway and forwarded to every service, landing in every log line and every trace span. Without this, debugging a distributed system is just guessing.

### 6. Degrade rather than die

If Location Service goes down, Weather Service still serves requests that use coordinates directly (`?lat=&lon=`) and only rejects city-name-based requests. If Redis goes down, everything still works — just slower.

---

## Repository Structure

```
nimbus/
├── go.work                          # Go workspace — binds all modules together
├── Makefile
├── docker-compose.yml               # full development stack
├── docker-compose.prod.yml          # override for VPS
├── .env.example
├── .golangci.yml
│
├── services/
│   ├── gateway/
│   ├── auth/
│   ├── location/
│   ├── weather/
│   └── notification/                # identical internal structure, see next section
│
├── pkg/                             # shared Go module: nimbus/pkg
│   ├── config/
│   │   └── config.go                # env loader based on APP_ENV
│   ├── logger/
│   │   └── logger.go                # zap, structured, auto-injects correlation_id
│   ├── response/
│   │   └── response.go              # standard response envelope
│   ├── apperror/
│   │   └── error.go                 # domain error types + mapping to HTTP status
│   ├── httpclient/
│   │   ├── client.go                # HTTP client with timeout & header propagation
│   │   ├── retry.go                 # exponential backoff + jitter
│   │   └── breaker.go               # circuit breaker (sony/gobreaker)
│   ├── broker/
│   │   ├── broker.go                # Publisher & Subscriber interfaces
│   │   ├── nats.go                  # NATS JetStream adapter
│   │   └── event.go                 # standard event envelope
│   ├── middleware/
│   │   ├── correlation.go
│   │   ├── logging.go
│   │   ├── recovery.go
│   │   └── metrics.go
│   ├── jwt/
│   ├── crypto/
│   ├── validator/
│   └── telemetry/
│       └── tracer.go                # OpenTelemetry → Jaeger setup
│
├── deploy/
│   ├── caddy/
│   │   └── Caddyfile                # reverse proxy + automatic TLS
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   └── dashboards/
│   └── vps/
│       ├── bootstrap.sh             # initial VPS setup
│       └── deploy.sh                # pull image + restart
│
├── docs/
│   ├── adr/                         # Architecture Decision Records
│   │   ├── 0001-database-per-service.md
│   │   ├── 0002-rest-over-grpc.md
│   │   └── 0003-nats-over-kafka.md
│   ├── api/
│   │   └── openapi.yaml
│   └── learning/
│       ├── phase-1-notes.md         # per-phase learning notes
│       └── ...
│
├── scripts/
│   ├── migrate.sh
│   └── seed.sh
│
└── .github/
    └── workflows/
        ├── ci.yml                   # lint + test + build
        └── deploy.yml               # build image → GHCR → SSH to VPS
```

### Why a monorepo

For learning purposes, a polyrepo only adds friction without adding knowledge: five repos, five CI pipelines, painful shared-library versioning. A monorepo with `go.work` gives you service isolation (each service has its own `go.mod`, separate dependencies, separate image build) without the coordination overhead.

```go
// go.work
go 1.22

use (
    ./pkg
    ./services/gateway
    ./services/auth
    ./services/location
    ./services/weather
    ./services/notification
)
```

---

## Anatomy of One Service

Every service in `services/` follows the **exact same** structure. This consistency is intentional — once you understand one service, you understand all of them.

```
services/weather/
├── cmd/
│   └── api/
│       └── main.go                  # dependency wiring, the only place that calls `new`
├── internal/
│   ├── config/
│   │   └── config.go                # config specific to this service
│   ├── controller/
│   │   └── weather_controller.go    # HTTP handler, parsing, shape validation
│   ├── dto/
│   │   ├── request/
│   │   │   └── weather_request.go
│   │   └── response/
│   │       └── weather_response.go
│   ├── service/
│   │   └── weather_service.go       # business logic
│   ├── repository/
│   │   └── observation_repository.go
│   ├── client/
│   │   ├── location_client.go       # → location-service (internal)
│   │   ├── openmeteo_client.go      # → external provider (primary)
│   │   └── openweather_client.go    # → external provider (fallback)
│   ├── model/
│   │   └── observation.go
│   ├── middleware/
│   └── router/
│       └── router.go
├── migrations/
│   └── 001_create_observations.sql
├── tests/
│   ├── unit/
│   └── integration/
├── Dockerfile
├── go.mod
└── go.sum
```

### Example: how the client layer is used

```go
// internal/service/weather_service.go

type WeatherService interface {
    GetCurrentByCity(ctx context.Context, city string) (*response.WeatherResponse, error)
}

type weatherService struct {
    repo        repository.ObservationRepository
    locationCli client.LocationClient     // interface, not a concrete struct
    providers   []client.WeatherProvider  // primary + fallback
    cache       cache.Cache
    log         logger.Logger
}

func (s *weatherService) GetCurrentByCity(ctx context.Context, city string) (*response.WeatherResponse, error) {
    // 1. Synchronous call to another service — can fail, must be handled
    coord, err := s.locationCli.Geocode(ctx, city)
    if err != nil {
        if errors.Is(err, apperror.ErrUpstreamUnavailable) {
            // Degrade: tell the client to use coordinates directly instead
            return nil, apperror.ErrServiceDegraded.
                WithHint("location service unavailable, use ?lat=&lon= instead")
        }
        return nil, err
    }

    // 2. Check the cache before going out to the internet
    if cached, ok := s.cache.Get(ctx, cacheKey(coord)); ok {
        return cached, nil
    }

    // 3. External provider with sequential fallback
    obs, err := s.fetchWithFallback(ctx, coord)
    if err != nil {
        return nil, err
    }

    // 4. Persist + publish an event for async consumers
    _ = s.repo.Save(ctx, obs)
    s.publishWeatherUpdated(ctx, obs)

    return mapToResponse(obs), nil
}
```

Notice: `weatherService` has no idea that `locationCli` talks over HTTP. If it were replaced with gRPC someday, or even merged into the same process, the business logic wouldn't change by a single line. That's the value of putting an interface at the layer boundary.

---

## API Contract

### Public (through the gateway, prefix `/api/v1`)

| Method | Endpoint | Auth | Notes |
|---|---|---|---|
| `POST` | `/auth/register` | — | Register a new user |
| `POST` | `/auth/login` | — | Issues access + refresh tokens |
| `POST` | `/auth/refresh` | — | Exchange a refresh token |
| `GET` | `/auth/me` | ✅ | Current user profile |
| `GET` | `/favorites` | ✅ | List favorite locations |
| `POST` | `/favorites` | ✅ | Add a favorite location |
| `DELETE` | `/favorites/:id` | ✅ | Remove a favorite |
| `GET` | `/locations/search?q=` | ✅ | Search for a city (geocoding) |
| `GET` | `/weather/current?city=` | ✅ | Current weather (or `?lat=&lon=`) |
| `GET` | `/weather/forecast?city=&days=` | ✅ | Forecast up to 7 days |
| `GET` | `/alerts` | ✅ | List alert rules |
| `POST` | `/alerts` | ✅ | Create an alert rule |
| `DELETE` | `/alerts/:id` | ✅ | Remove an alert rule |

### Internal (between services, prefix `/internal/v1`, not exposed by the gateway)

| Service | Endpoint | Called by |
|---|---|---|
| location | `GET /internal/v1/geocode?q=` | weather |
| location | `GET /internal/v1/reverse?lat=&lon=` | weather |
| weather | `GET /internal/v1/current?lat=&lon=` | notification |

Internal endpoints are secured with an `X-Internal-Token` header (shared secret) and only listen on the internal Docker network.

### Standard response envelope

Every service, without exception, returns the same shape:

```json
{
  "success": true,
  "message": "weather retrieved",
  "data": { "...": "..." },
  "meta": { "correlation_id": "01J8X...", "cached": true }
}
```

```json
{
  "success": false,
  "message": "location service unavailable",
  "error": {
    "code": "UPSTREAM_UNAVAILABLE",
    "hint": "use ?lat=&lon= instead"
  },
  "meta": { "correlation_id": "01J8X..." }
}
```

---

## Event Contract

All events use the same envelope and are published to NATS JetStream.

```json
{
  "event_id": "01J8XQZ...",
  "event_type": "weather.updated",
  "version": 1,
  "occurred_at": "2026-07-29T10:15:00Z",
  "correlation_id": "01J8X...",
  "payload": { "...": "..." }
}
```

| Subject | Publisher | Consumer | Payload |
|---|---|---|---|
| `user.registered` | auth | notification | `user_id`, `email`, `full_name` |
| `weather.updated` | weather | notification | `location_id`, `lat`, `lon`, `temp_c`, `condition`, `precipitation_mm` |
| `notification.sent` | notification | — (audit) | `notification_id`, `user_id`, `channel`, `status` |

### Consumer rules

1. **Durable subscription.** The consumer has a fixed name so messages aren't lost when the service restarts.
2. **Idempotency is mandatory.** `event_id` is stored in a `processed_events` table. The same message processed twice must produce the same effect. NATS guarantees *at-least-once*, not *exactly-once* — so duplicates **will** happen.
3. **Ack after finishing, not before.** If processing fails, call `Nak()` so it gets redelivered.
4. **Max delivery + DLQ.** After 5 failures, the message goes into `weather.updated.dlq` for manual inspection.

---

## Tech Stack

| Category | Choice | Reason |
|---|---|---|
| Language | Go 1.22+ | Workspaces, small binaries, container-friendly |
| HTTP framework | Gin | Consistent with the base project |
| ORM | GORM | Consistent with the base project |
| Database | PostgreSQL 16 (one instance per service) | Genuine data isolation |
| Cache | Redis 7 | Weather cache + gateway rate limiting |
| Message broker | NATS JetStream | ~15MB, persistence, far lighter than Kafka |
| Logging | zap (structured JSON) | Mandatory for a distributed system |
| Tracing | OpenTelemetry → Jaeger | See one request cross five services |
| Metrics | Prometheus + Grafana | RED metrics per service |
| Migration | golang-migrate | Migrations per service, kept separate |
| Validation | go-playground/validator | Consistent with the base project |
| Circuit breaker | sony/gobreaker | Simple, sufficient |
| Weather provider | Open-Meteo (primary), OpenWeatherMap (fallback) | Open-Meteo is free with no API key — anyone can clone and run it immediately |
| Reverse proxy | Caddy | Automatic TLS, five-line config |

### Why REST, not gRPC

See `docs/adr/0002-rest-over-grpc.md`. In short: gRPC adds protobuf, code generation, and new debugging tooling — all complexity that **doesn't** teach microservices concepts, it only teaches gRPC. Once the foundation is solid, swapping the transport is a great follow-up exercise, precisely because the `client/` layer is already an interface.

### Why NATS, not Kafka

See `docs/adr/0003-nats-over-kafka.md`. Kafka needs Zookeeper/KRaft, partition configuration, and ~1GB of RAM before it's useful. To understand the *concepts* of publish/subscribe, durable consumers, and at-least-once delivery, NATS JetStream delivers 100% of the lesson at 10% of the cost.

---

## Learning Roadmap

Work through these in order. Each phase has a *checkpoint* — a question you should be able to answer before moving on. If you can't answer it yet, don't move on.

### Phase 0 — Foundation
Monorepo, `go.work`, shared `pkg/`, Makefile, an empty `docker-compose.yml` with Postgres + Redis, a health check endpoint on every service.

**Checkpoint:** Why is `pkg/` a separate module instead of a regular folder inside one of the services?

---

### Phase 1 — Gateway + Auth
Register, login, JWT, refresh token. The gateway validates the JWT locally (instead of calling auth-service on every request) and forwards `X-User-ID` downstream. Redis-based rate limiting.

**What you learn:** Single entry point, cross-cutting concerns, stateless authentication.

**Checkpoint:** Why does the gateway validate the JWT itself instead of calling auth-service? What do you give up with that choice? *(Hint: token revocation.)*

---

### Phase 2 — Location + Weather
The first synchronous call between services. External provider adapter. Redis cache with a TTL.

**What you learn:** Service-to-service calls, the adapter pattern, cache strategy.

**Checkpoint:** Stop location-service (`docker compose stop location`), then call `/weather/current?city=Cirebon`. What happens? How long does the request hang? Is that the behavior you want?

---

### Phase 3 — Resilience
Explicit timeouts on every outbound call. Retry with exponential backoff + jitter. Circuit breaker. Graceful degradation. A correlation ID flowing through every log line.

**What you learn:** Partial failure — the most distinctive microservices problem, one that never shows up in a monolith.

**Checkpoint:** Make location-service respond after a 10-second delay (add `time.Sleep`). Confirm weather-service gives up after 2 seconds, opens the circuit after 5 consecutive failures, and retries after 30 seconds. Prove it from the logs.

---

### Phase 4 — Async
NATS JetStream. Start with the `user.registered` event (welcome email) — the simple one. Then `weather.updated` (alert evaluation) — the one with a real payload. Notification-service with a `processed_events` table for idempotency and a DLQ.

**What you learn:** Event-driven design, eventual consistency, at-least-once delivery, idempotency.

**Checkpoint:** Publish the same `weather.updated` event twice with an identical `event_id`. Confirm the email is sent only once. Then stop notification-service, publish 10 events, start it back up — confirm all 10 get processed.

---

### Phase 5 — Observability
OpenTelemetry across all services, exported to Jaeger. A `/metrics` endpoint with RED metrics (Rate, Errors, Duration). A Grafana dashboard. `/health` vs `/ready` endpoints properly distinguished.

**What you learn:** Actually *seeing* a distributed system. This is the phase most people skip, and the one that changes how you think the most.

**Checkpoint:** Open a single trace in Jaeger for the request `/weather/current?city=Bandung`. You should be able to see the spans: gateway → weather → location → Open-Meteo, each with its own duration. Which part is the slowest?

---

### Phase 6 — Deploy to a VPS
GitHub Actions builds images and pushes them to GHCR. Caddy as a reverse proxy with automatic TLS. `docker-compose.prod.yml`. Secret management. Database backups.

**What you learn:** The real difference between dev and prod configuration.

**Checkpoint:** Restart the VPS. Do all services come back up in the right order without manual intervention?

---

## Running Locally

### Prerequisites

```bash
go version              # 1.22+
docker --version        # 24+
docker compose version  # v2
```

### Setup

```bash
git clone https://github.com/<username>/nimbus.git
cd nimbus

cp .env.example .env
# Open .env — nothing is required for development.
# OPENWEATHER_API_KEY is optional (fallback provider). Without it, Open-Meteo still works.

make up          # start the whole stack
make migrate     # run migrations across all services
make seed        # sample data (optional)
```

### Verify

```bash
make health      # check /health on every service

curl -s localhost:8080/api/v1/weather/current?city=Cirebon | jq
```

### Supporting interfaces

| Service | URL |
|---|---|
| API Gateway | http://localhost:8080 |
| Jaeger (tracing) | http://localhost:16686 |
| Grafana | http://localhost:3000 (admin/admin) |
| Prometheus | http://localhost:9090 |
| NATS monitoring | http://localhost:8222 |
| MailHog (fake inbox) | http://localhost:8025 |

### Everyday commands

```bash
make up                    # start everything
make down                  # stop everything
make logs                  # tail logs for all services
make logs SVC=weather      # logs for one service
make restart SVC=weather   # restart one service
make dev SVC=weather       # run one service with hot reload (air), rest stays in Docker

make test                  # all tests
make test-unit
make test-integration
make lint
make fmt

make migrate               # migrate all services
make migrate-up SVC=auth
make migrate-down SVC=auth
make migration SVC=auth NAME=add_phone_column   # create a new migration file
```

### Recommended development flow

Run everything in Docker except the service you're actively working on:

```bash
make up
make dev SVC=weather     # weather runs on the host with hot reload
```

This gives you a 1–2 second iteration loop instead of rebuilding the image on every change.

---

## Deployment to a VPS

Target: one small VPS (2 vCPU / 4GB RAM is plenty for the whole stack) running `docker compose` behind Caddy.

### Topology

```
Internet
   │ :443 (automatic TLS via Let's Encrypt)
   ▼
┌──────────┐
│  Caddy   │  ← the only port exposed to the public
└────┬─────┘
     │ internal Docker network
     ▼
┌──────────┐
│ Gateway  │  ← other services do NOT publish ports to the host
└────┬─────┘
     ▼
 auth, location, weather, notification, postgres ×4, redis, nats
```

**Security rule:** only Caddy publishes a port to the host. Every other service communicates over the internal Docker network. No Postgres instance is exposed to the internet.

### Bootstrap the VPS (one time)

```bash
scp deploy/vps/bootstrap.sh user@vps:~
ssh user@vps 'bash bootstrap.sh'
```

This script installs Docker, creates a non-root user, configures UFW (only 22, 80, 443), and enables unattended-upgrades.

### Configuration

```bash
ssh user@vps
mkdir -p ~/nimbus && cd ~/nimbus
# copy .env.prod — NEVER commit this file
nano .env.prod
```

Values that **must** differ from dev:

```bash
APP_ENV=prod
JWT_SECRET=<32+ random characters>
INTERNAL_TOKEN=<32+ random characters>
POSTGRES_PASSWORD=<strong>
GIN_MODE=release
LOG_LEVEL=info          # not debug
CORS_ALLOWED_ORIGINS=https://nimbus.yourdomain.com
```

### Caddyfile

```
nimbus.yourdomain.com {
    reverse_proxy gateway:8080
    encode gzip
    log {
        output file /var/log/caddy/access.log
    }
}
```

TLS is handled automatically. No certbot, no renewal cron job.

### Deploy

```bash
git push origin main
```

GitHub Actions will:
1. Run lint and tests
2. Build five images and push them to GHCR tagged with the commit SHA
3. SSH into the VPS, `docker compose pull`, then `docker compose up -d`
4. Wait for health checks and roll back on failure

Manual deploy if needed:

```bash
ssh user@vps 'cd ~/nimbus && ./deploy.sh'
```

### Backups

```bash
# daily cron, installed by bootstrap.sh
0 2 * * * cd ~/nimbus && ./scripts/backup.sh
```

Runs `pg_dump` on all four databases, compresses the output, and keeps the last 7 days.

### Estimated cost

| Component | Cost |
|---|---|
| VPS 2 vCPU / 4GB (Contabo, DigitalOcean, Biznet) | ~$5–10/month |
| Domain | ~$10–15/year |
| Open-Meteo | Free |
| **Total** | **under $15/month** |

---

## Code Conventions

### Layer rules

| Layer | Allowed | Forbidden |
|---|---|---|
| `controller` | Parse the request, validate shape, call the service, format the response | Business logic, DB access, calling other services |
| `service` | Business logic, orchestration, transactions, model↔DTO mapping | Touching `gin.Context`, writing SQL, returning a `model` to the controller |
| `repository` | Query this service's own database | Business logic, calling a service, accessing another service's DB |
| `client` | Outbound HTTP calls, mapping external responses → internal DTOs | Business logic, DB access |
| `model` | Table structure + GORM tags | JSON tags for the API, business logic, anything HTTP-related |
| `dto` | Validation tags, request/response shape | GORM tags, business logic |

### Naming

```go
// Interface: a noun, no "I" prefix
type WeatherService interface { ... }
type LocationClient interface { ... }

// Implementation: lowercase, unexported
type weatherService struct { ... }

// Constructor: New + interface name, returns the interface
func NewWeatherService(...) WeatherService { ... }
```

### Errors

Every error that crosses a layer boundary must be an `*apperror.AppError`:

```go
var (
    ErrNotFound            = New("NOT_FOUND", 404, "resource not found")
    ErrUnauthorized        = New("UNAUTHORIZED", 401, "unauthorized")
    ErrInvalidInput        = New("INVALID_INPUT", 422, "invalid input")
    ErrUpstreamUnavailable = New("UPSTREAM_UNAVAILABLE", 503, "upstream service unavailable")
    ErrUpstreamTimeout     = New("UPSTREAM_TIMEOUT", 504, "upstream service timed out")
    ErrServiceDegraded     = New("SERVICE_DEGRADED", 503, "service running in degraded mode")
)
```

The last three don't exist in a monolith. They're new vocabulary you need to master.

### Context

`context.Context` is the **first** parameter in every function that crosses a process boundary. No `context.Background()` inside the service layer — always derive it from the request.

```go
func (s *weatherService) GetCurrent(ctx context.Context, ...) // ✅
func (s *weatherService) GetCurrent(city string)              // ❌
```

### Logging

```go
// ✅ Structured, with a correlation ID (automatic from ctx)
s.log.Info(ctx, "weather fetched",
    zap.String("city", city),
    zap.String("provider", "open-meteo"),
    zap.Duration("latency", elapsed),
    zap.Bool("cache_hit", false),
)

// ❌ Not queryable, not correlatable
log.Printf("got weather for %s", city)
```

### Outbound calls

Every outbound HTTP call **must** have an explicit timeout. No exceptions.

```go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()
```

---

## Testing

```
Pyramid:
  Integration (few)   → full flow through the gateway, using testcontainers
  Service     (many)  → business logic, repository & client mocked
  Client      (some)  → response parsing, retry & breaker behavior
```

What's **mandatory** to test in this project, because this is the whole point of the lesson:

- `client` behavior when the upstream returns a 500
- `client` behavior when the upstream times out
- Circuit breaker: opens after N failures, half-opens after cooldown
- Event consumer: idempotency when the same `event_id` arrives twice
- Degradation: weather-service still serves `?lat=&lon=` when location-service is down

```bash
make test
make test-unit
make test-integration      # requires Docker
make coverage
```

---

## References

- [Go Project Layout](https://github.com/golang-standards/project-layout)
- [Twelve-Factor App](https://12factor.net/)
- [Open-Meteo API](https://open-meteo.com/en/docs) — free, no API key
- [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream)
- [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)
- [Caddy](https://caddyserver.com/docs/)

---

## License

MIT
