# Nimbus — Weather Microservices

Mini project weather application yang dibangun dengan Go untuk mempelajari **arsitektur microservices** secara bertahap. Setiap service memakai *layered architecture* yang sama (Controller → Service → Repository → Model), lalu fokus belajarnya diletakkan pada apa yang terjadi **di antara** service: kepemilikan data, komunikasi sinkron, event asinkron, kegagalan parsial, dan observability.

> **Catatan tujuan.** Repo ini sengaja dibangun sebagai *learning project* dengan urutan fase yang jelas. Bukan produk. Tapi semua pola yang dipakai di sini adalah pola yang sama yang akan kamu pakai di project produksi.

---

## Daftar Isi

- [Kenapa Weather App](#kenapa-weather-app)
- [Arsitektur](#arsitektur)
- [Peta Service](#peta-service)
- [Prinsip Arsitektur](#prinsip-arsitektur)
- [Struktur Repository](#struktur-repository)
- [Anatomi Satu Service](#anatomi-satu-service)
- [Kontrak API](#kontrak-api)
- [Event Contract](#event-contract)
- [Tech Stack](#tech-stack)
- [Roadmap Belajar](#roadmap-belajar)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Deployment ke VPS](#deployment-ke-vps)
- [Konvensi Kode](#konvensi-kode)
- [Testing](#testing)
- [Referensi](#referensi)

---

## Kenapa Weather App

Weather app terlihat sepele, tapi punya properti yang pas untuk belajar microservices:

| Properti | Kenapa penting |
|---|---|
| Ada dependency eksternal yang bisa lambat/mati | Circuit breaker, retry, timeout, dan fallback jadi punya alasan nyata — bukan teori |
| Data punya TTL alami | Caching strategy jadi masuk akal, bukan optimasi prematur |
| Ada state per-user (favorit, alert) | Butuh auth dan kepemilikan data yang terpisah |
| Ada event yang wajar terjadi asinkron | Notifikasi cuaca adalah use case async yang jujur, bukan dipaksakan |
| Domainnya mudah dipahami | Energi otak habis untuk belajar arsitektur, bukan untuk memahami business domain |

---

## Arsitektur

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

**Infrastruktur pendukung:** Redis (cache + rate limit), Jaeger (tracing), Prometheus + Grafana (metrics), MailHog (SMTP palsu untuk dev).

---

## Peta Service

| Service | Port | Kepemilikan Data | Alasan Berdiri Sendiri |
|---|---|---|---|
| **gateway** | 8080 | — (stateless) | Satu-satunya pintu publik. Menampung *cross-cutting concerns* agar tidak diduplikasi di setiap service. |
| **auth** | 8081 | `users`, `favorite_locations` | Pemilik identitas. Penerbit JWT. Satu-satunya yang boleh menyentuh data user. |
| **location** | 8082 | `locations` (cache geocoding) | Dipakai bersama oleh Weather dan Gateway. Punya siklus hidup data yang berbeda (lokasi jarang berubah, cuaca berubah tiap jam). |
| **weather** | 8083 | `observations` | Satu-satunya yang bicara ke provider eksternal. Titik isolasi kegagalan. |
| **notification** | 8084 | `alert_rules`, `notification_log` | Bekerja secara asinkron dan bisa lambat (kirim email). Tidak boleh menahan request user. |

### Kenapa bukan lebih sedikit?

Setiap service di atas menjawab satu pertanyaan pembelajaran yang tidak bisa dijawab service lain:

- **Location** → "Bagaimana satu service memanggil service lain secara sinkron, dan apa yang terjadi kalau yang dipanggil mati?"
- **Weather** → "Bagaimana mengisolasi dependency eksternal yang tidak bisa saya kontrol?"
- **Notification** → "Bagaimana memisahkan pekerjaan yang lambat dari jalur request, dan apa konsekuensinya?"

Hapus salah satunya, hilang satu pelajaran inti.

### Kenapa bukan lebih banyak?

Karena tiap service tambahan menambah biaya operasional (satu Dockerfile, satu DB, satu migrasi, satu deploy) tanpa menambah konsep baru. Lima sudah cukup untuk memunculkan **semua** masalah khas microservices dalam skala yang masih bisa dipegang satu orang.

---

## Prinsip Arsitektur

### 1. Database per service — tanpa kompromi

Setiap service punya instance PostgreSQL sendiri. **Tidak ada** shared database, **tidak ada** shared schema, **tidak ada** cross-service JOIN.

```
✅ weather-service → HTTP GET location-service/internal/v1/geocode
❌ weather-service → SELECT * FROM location_db.locations
```

Ini terasa merepotkan, dan memang itu intinya. Rasa repot itulah yang mengajarkan kenapa batas service harus dipilih dengan hati-hati. Kalau dua service terus-menerus saling memanggil untuk data yang sama, itu sinyal bahwa batasnya salah.

### 2. Dependency mengalir ke dalam

```
Controller → Service → Repository → Model
                    ↘ Client (outbound)
```

`Service` boleh memanggil `Repository` dan `Client`. `Repository` **tidak boleh** memanggil `Service`. `Model` tidak tahu apa-apa tentang HTTP.

### 3. Client adalah warga kelas satu

Ini satu-satunya penambahan struktural dibanding layered architecture pada monolit. Layer `internal/client/` sejajar dengan `internal/repository/` — keduanya adalah *outbound adapter*, bedanya hanya satu bicara ke database dan satu bicara ke jaringan.

```
internal/
├── repository/   ← keluar ke database (milik sendiri)
└── client/       ← keluar ke service lain / API eksternal
```

Keduanya dideklarasikan sebagai **interface** di layer service, sehingga bisa di-mock saat testing.

### 4. Tidak ada panggilan sinkron berantai lebih dari satu hop

`gateway → weather → location` sudah dua hop dan itu batasnya. Kalau butuh tiga hop, pertanda datanya harus di-cache atau dipindah lewat event.

### 5. Setiap request punya identitas

`X-Correlation-ID` dibuat di gateway dan diteruskan ke semua service, masuk ke setiap baris log dan setiap span trace. Tanpa ini, debugging di sistem terdistribusi adalah menebak-nebak.

### 6. Degradasi lebih baik daripada mati

Kalau Location Service mati, Weather Service tetap melayani request yang memakai koordinat langsung (`?lat=&lon=`) dan hanya menolak request berbasis nama kota. Kalau Redis mati, semua tetap jalan — hanya lebih lambat.

---

## Struktur Repository

```
nimbus/
├── go.work                          # Go workspace — mengikat semua module
├── Makefile
├── docker-compose.yml               # stack development lengkap
├── docker-compose.prod.yml          # override untuk VPS
├── .env.example
├── .golangci.yml
│
├── services/
│   ├── gateway/
│   ├── auth/
│   ├── location/
│   ├── weather/
│   └── notification/                # struktur internal identik, lihat bagian berikutnya
│
├── pkg/                             # Go module bersama: nimbus/pkg
│   ├── config/
│   │   └── config.go                # loader env berbasis APP_ENV
│   ├── logger/
│   │   └── logger.go                # zap, structured, otomatis inject correlation_id
│   ├── response/
│   │   └── response.go              # envelope response standar
│   ├── apperror/
│   │   └── error.go                 # tipe error domain + mapping ke HTTP status
│   ├── httpclient/
│   │   ├── client.go                # HTTP client dengan timeout & propagasi header
│   │   ├── retry.go                 # exponential backoff + jitter
│   │   └── breaker.go               # circuit breaker (sony/gobreaker)
│   ├── broker/
│   │   ├── broker.go                # interface Publisher & Subscriber
│   │   ├── nats.go                  # adapter NATS JetStream
│   │   └── event.go                 # envelope event standar
│   ├── middleware/
│   │   ├── correlation.go
│   │   ├── logging.go
│   │   ├── recovery.go
│   │   └── metrics.go
│   ├── jwt/
│   ├── crypto/
│   ├── validator/
│   └── telemetry/
│       └── tracer.go                # setup OpenTelemetry → Jaeger
│
├── deploy/
│   ├── caddy/
│   │   └── Caddyfile                # reverse proxy + TLS otomatis
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   └── dashboards/
│   └── vps/
│       ├── bootstrap.sh             # setup awal VPS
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
│       ├── phase-1-notes.md         # catatan belajar per fase
│       └── ...
│
├── scripts/
│   ├── migrate.sh
│   └── seed.sh
│
└── .github/
    └── workflows/
        ├── ci.yml                   # lint + test + build
        └── deploy.yml               # build image → GHCR → SSH ke VPS
```

### Kenapa monorepo

Untuk belajar, polyrepo hanya menambah gesekan tanpa menambah ilmu: lima repo, lima CI pipeline, versioning shared library yang menyakitkan. Monorepo dengan `go.work` memberi kamu isolasi service (setiap service punya `go.mod` sendiri, dependency terpisah, build image terpisah) tanpa biaya koordinasi.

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

## Anatomi Satu Service

Setiap service di `services/` mengikuti struktur yang **persis sama**. Konsistensi ini disengaja — begitu kamu paham satu service, kamu paham semuanya.

```
services/weather/
├── cmd/
│   └── api/
│       └── main.go                  # wiring dependency, satu-satunya tempat `new`
├── internal/
│   ├── config/
│   │   └── config.go                # config spesifik service ini
│   ├── controller/
│   │   └── weather_controller.go    # HTTP handler, parsing, validasi bentuk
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
│   │   ├── openmeteo_client.go      # → provider eksternal (primary)
│   │   └── openweather_client.go    # → provider eksternal (fallback)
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

### Contoh: bagaimana layer client dipakai

```go
// internal/service/weather_service.go

type WeatherService interface {
    GetCurrentByCity(ctx context.Context, city string) (*response.WeatherResponse, error)
}

type weatherService struct {
    repo        repository.ObservationRepository
    locationCli client.LocationClient     // interface, bukan struct konkret
    providers   []client.WeatherProvider  // primary + fallback
    cache       cache.Cache
    log         logger.Logger
}

func (s *weatherService) GetCurrentByCity(ctx context.Context, city string) (*response.WeatherResponse, error) {
    // 1. Panggilan sinkron ke service lain — bisa gagal, harus ditangani
    coord, err := s.locationCli.Geocode(ctx, city)
    if err != nil {
        if errors.Is(err, apperror.ErrUpstreamUnavailable) {
            // Degradasi: beri tahu client agar memakai koordinat langsung
            return nil, apperror.ErrServiceDegraded.
                WithHint("location service unavailable, use ?lat=&lon= instead")
        }
        return nil, err
    }

    // 2. Cache dulu sebelum keluar ke internet
    if cached, ok := s.cache.Get(ctx, cacheKey(coord)); ok {
        return cached, nil
    }

    // 3. Provider eksternal dengan fallback berurutan
    obs, err := s.fetchWithFallback(ctx, coord)
    if err != nil {
        return nil, err
    }

    // 4. Simpan + terbitkan event untuk konsumer asinkron
    _ = s.repo.Save(ctx, obs)
    s.publishWeatherUpdated(ctx, obs)

    return mapToResponse(obs), nil
}
```

Perhatikan: `weatherService` tidak tahu bahwa `locationCli` bicara lewat HTTP. Kalau suatu hari diganti gRPC atau bahkan digabung ke dalam proses yang sama, business logic tidak berubah sebaris pun. Itulah nilai dari interface di batas layer.

---

## Kontrak API

### Publik (lewat gateway, prefix `/api/v1`)

| Method | Endpoint | Auth | Keterangan |
|---|---|---|---|
| `POST` | `/auth/register` | — | Registrasi user baru |
| `POST` | `/auth/login` | — | Menerbitkan access + refresh token |
| `POST` | `/auth/refresh` | — | Tukar refresh token |
| `GET` | `/auth/me` | ✅ | Profil user saat ini |
| `GET` | `/favorites` | ✅ | Daftar lokasi favorit |
| `POST` | `/favorites` | ✅ | Tambah lokasi favorit |
| `DELETE` | `/favorites/:id` | ✅ | Hapus favorit |
| `GET` | `/locations/search?q=` | ✅ | Cari kota (geocoding) |
| `GET` | `/weather/current?city=` | ✅ | Cuaca saat ini (atau `?lat=&lon=`) |
| `GET` | `/weather/forecast?city=&days=` | ✅ | Prakiraan hingga 7 hari |
| `GET` | `/alerts` | ✅ | Daftar aturan alert |
| `POST` | `/alerts` | ✅ | Buat aturan alert |
| `DELETE` | `/alerts/:id` | ✅ | Hapus aturan alert |

### Internal (antar service, prefix `/internal/v1`, tidak diekspos gateway)

| Service | Endpoint | Dipanggil oleh |
|---|---|---|
| location | `GET /internal/v1/geocode?q=` | weather |
| location | `GET /internal/v1/reverse?lat=&lon=` | weather |
| weather | `GET /internal/v1/current?lat=&lon=` | notification |

Endpoint internal diamankan dengan header `X-Internal-Token` (shared secret) dan hanya dengarkan di network Docker internal.

### Envelope response standar

Semua service, tanpa kecuali, mengembalikan bentuk yang sama:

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

Semua event memakai envelope yang sama dan dipublish ke NATS JetStream.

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

### Aturan konsumer

1. **Durable subscription.** Consumer punya nama tetap agar pesan tidak hilang saat service restart.
2. **Idempotency wajib.** `event_id` disimpan di tabel `processed_events`. Pesan yang sama diproses dua kali harus menghasilkan efek yang sama. NATS menjamin *at-least-once*, bukan *exactly-once* — jadi duplikat **akan** terjadi.
3. **Ack setelah selesai, bukan sebelum.** Kalau proses gagal, `Nak()` agar dikirim ulang.
4. **Max delivery + DLQ.** Setelah 5 kali gagal, pesan masuk `weather.updated.dlq` untuk diperiksa manual.

---

## Tech Stack

| Kategori | Pilihan | Alasan |
|---|---|---|
| Bahasa | Go 1.22+ | Workspace, binary kecil, cocok untuk container |
| HTTP framework | Gin | Konsisten dengan project base |
| ORM | GORM | Konsisten dengan project base |
| Database | PostgreSQL 16 (satu instance per service) | Isolasi data yang sungguhan |
| Cache | Redis 7 | Cache cuaca + rate limit gateway |
| Message broker | NATS JetStream | ~15MB, persistence, jauh lebih ringan dari Kafka |
| Logging | zap (structured JSON) | Wajib untuk sistem terdistribusi |
| Tracing | OpenTelemetry → Jaeger | Melihat satu request melintasi lima service |
| Metrics | Prometheus + Grafana | RED metrics per service |
| Migration | golang-migrate | Migrasi per service, terpisah |
| Validation | go-playground/validator | Konsisten dengan project base |
| Circuit breaker | sony/gobreaker | Sederhana, cukup |
| Provider cuaca | Open-Meteo (primary), OpenWeatherMap (fallback) | Open-Meteo gratis tanpa API key — siapa pun bisa clone dan langsung jalan |
| Reverse proxy | Caddy | TLS otomatis, konfigurasi lima baris |

### Kenapa REST, bukan gRPC

Lihat `docs/adr/0002-rest-over-grpc.md`. Ringkasnya: gRPC menambah protobuf, code generation, dan tooling debugging baru — semuanya kompleksitas yang **tidak** mengajarkan konsep microservices, hanya mengajarkan gRPC. Setelah fondasi kuat, mengganti transport adalah latihan tersendiri yang bagus justru karena layer `client/` sudah berupa interface.

### Kenapa NATS, bukan Kafka

Lihat `docs/adr/0003-nats-over-kafka.md`. Kafka butuh Zookeeper/KRaft, konfigurasi partisi, dan ~1GB RAM sebelum berguna. Untuk memahami *konsep* publish/subscribe, durable consumer, dan at-least-once delivery, NATS JetStream memberikan 100% pelajarannya dengan 10% biayanya.

---

## Roadmap Belajar

Kerjakan berurutan. Setiap fase punya *checkpoint* — pertanyaan yang harus bisa kamu jawab sebelum lanjut. Kalau belum bisa menjawabnya, jangan lanjut.

### Fase 0 — Fondasi
Monorepo, `go.work`, shared `pkg/`, Makefile, `docker-compose.yml` kosong dengan Postgres + Redis, health check endpoint di setiap service.

**Checkpoint:** Kenapa `pkg/` jadi module terpisah, bukan folder biasa di dalam salah satu service?

---

### Fase 1 — Gateway + Auth
Register, login, JWT, refresh token. Gateway memvalidasi JWT secara lokal (bukan memanggil auth-service tiap request) dan meneruskan `X-User-ID` ke hilir. Rate limit berbasis Redis.

**Yang dipelajari:** Titik masuk tunggal, cross-cutting concern, stateless authentication.

**Checkpoint:** Kenapa gateway memvalidasi JWT sendiri alih-alih memanggil auth-service? Apa yang kamu korbankan dengan pilihan itu? *(Petunjuk: revokasi token.)*

---

### Fase 2 — Location + Weather
Panggilan sinkron pertama antar service. Adapter provider eksternal. Cache Redis dengan TTL.

**Yang dipelajari:** Service-to-service call, adapter pattern, cache strategy.

**Checkpoint:** Matikan location-service (`docker compose stop location`), lalu panggil `/weather/current?city=Cirebon`. Apa yang terjadi? Berapa lama request menggantung? Apakah itu perilaku yang kamu inginkan?

---

### Fase 3 — Resilience
Timeout eksplisit di setiap panggilan keluar. Retry dengan exponential backoff + jitter. Circuit breaker. Graceful degradation. Correlation ID yang mengalir ke semua log.

**Yang dipelajari:** Kegagalan parsial — masalah paling khas microservices yang tidak pernah muncul di monolit.

**Checkpoint:** Buat location-service merespons dalam 10 detik (tambahkan `time.Sleep`). Pastikan weather-service menyerah dalam 2 detik, membuka circuit setelah 5 kegagalan berturut-turut, lalu mencoba lagi setelah 30 detik. Buktikan lewat log.

---

### Fase 4 — Async
NATS JetStream. Event `user.registered` (welcome email) dulu — yang sederhana. Lalu `weather.updated` (evaluasi alert) — yang punya payload nyata. Notification-service dengan tabel `processed_events` untuk idempotency dan DLQ.

**Yang dipelajari:** Event-driven, eventual consistency, at-least-once delivery, idempotency.

**Checkpoint:** Publish event `weather.updated` yang sama dua kali dengan `event_id` identik. Pastikan email hanya terkirim sekali. Lalu matikan notification-service, publish 10 event, nyalakan lagi — pastikan kesepuluhnya terproses.

---

### Fase 5 — Observability
OpenTelemetry di semua service, ekspor ke Jaeger. Endpoint `/metrics` dengan RED metrics (Rate, Errors, Duration). Dashboard Grafana. Endpoint `/health` vs `/ready` yang dibedakan dengan benar.

**Yang dipelajari:** Melihat sistem terdistribusi. Ini fase yang paling sering dilewati orang, dan justru yang paling mengubah cara berpikir.

**Checkpoint:** Buka satu trace di Jaeger untuk request `/weather/current?city=Bandung`. Kamu harus bisa melihat span: gateway → weather → location → Open-Meteo, lengkap dengan durasi masing-masing. Bagian mana yang paling lambat?

---

### Fase 6 — Deploy ke VPS
GitHub Actions membangun image ke GHCR. Caddy sebagai reverse proxy dengan TLS otomatis. `docker-compose.prod.yml`. Manajemen secret. Backup database.

**Yang dipelajari:** Perbedaan nyata antara konfigurasi dev dan prod.

**Checkpoint:** Restart VPS. Apakah semua service naik kembali dengan urutan yang benar tanpa intervensi manual?

---

## Menjalankan Secara Lokal

### Prasyarat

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
# Buka .env — untuk development tidak ada yang wajib diisi.
# OPENWEATHER_API_KEY opsional (fallback provider). Tanpa itu, Open-Meteo tetap jalan.

make up          # menyalakan seluruh stack
make migrate     # menjalankan migrasi di semua service
make seed        # data contoh (opsional)
```

### Verifikasi

```bash
make health      # cek /health semua service

curl -s localhost:8080/api/v1/weather/current?city=Cirebon | jq
```

### Antarmuka pendukung

| Layanan | URL |
|---|---|
| API Gateway | http://localhost:8080 |
| Jaeger (tracing) | http://localhost:16686 |
| Grafana | http://localhost:3000 (admin/admin) |
| Prometheus | http://localhost:9090 |
| NATS monitoring | http://localhost:8222 |
| MailHog (inbox palsu) | http://localhost:8025 |

### Perintah harian

```bash
make up                    # nyalakan semua
make down                  # matikan semua
make logs                  # ikuti log semua service
make logs SVC=weather      # log satu service
make restart SVC=weather   # restart satu service
make dev SVC=weather       # jalankan satu service dengan hot reload (air), sisanya di Docker

make test                  # semua test
make test-unit
make test-integration
make lint
make fmt

make migrate               # migrasi semua service
make migrate-up SVC=auth
make migrate-down SVC=auth
make migration SVC=auth NAME=add_phone_column   # buat file migrasi baru
```

### Alur pengembangan yang direkomendasikan

Jalankan semua di Docker, kecuali service yang sedang kamu kerjakan:

```bash
make up
make dev SVC=weather     # weather jalan di host dengan hot reload
```

Ini memberi kamu loop iterasi 1–2 detik alih-alih rebuild image tiap perubahan.

---

## Deployment ke VPS

Target: satu VPS kecil (2 vCPU / 4GB RAM sudah cukup lapang untuk seluruh stack) yang menjalankan `docker compose` di belakang Caddy.

### Topologi

```
Internet
   │ :443 (TLS otomatis via Let's Encrypt)
   ▼
┌──────────┐
│  Caddy   │  ← satu-satunya port yang terbuka ke publik
└────┬─────┘
     │ internal Docker network
     ▼
┌──────────┐
│ Gateway  │  ← service lain TIDAK memublikasikan port ke host
└────┬─────┘
     ▼
 auth, location, weather, notification, postgres ×4, redis, nats
```

**Aturan keamanan:** hanya Caddy yang mem-publish port ke host. Semua service lain berkomunikasi lewat Docker network internal. Tidak ada Postgres yang terekspos ke internet.

### Bootstrap VPS (sekali saja)

```bash
scp deploy/vps/bootstrap.sh user@vps:~
ssh user@vps 'bash bootstrap.sh'
```

Script ini memasang Docker, membuat user non-root, mengatur UFW (hanya 22, 80, 443), dan menyalakan unattended-upgrades.

### Konfigurasi

```bash
ssh user@vps
mkdir -p ~/nimbus && cd ~/nimbus
# salin .env.prod — JANGAN pernah commit file ini
nano .env.prod
```

Nilai yang **wajib** berbeda dari dev:

```bash
APP_ENV=prod
JWT_SECRET=<32+ karakter acak>
INTERNAL_TOKEN=<32+ karakter acak>
POSTGRES_PASSWORD=<kuat>
GIN_MODE=release
LOG_LEVEL=info          # bukan debug
CORS_ALLOWED_ORIGINS=https://nimbus.domainmu.com
```

### Caddyfile

```
nimbus.domainmu.com {
    reverse_proxy gateway:8080
    encode gzip
    log {
        output file /var/log/caddy/access.log
    }
}
```

TLS diurus otomatis. Tidak ada certbot, tidak ada cron renewal.

### Deploy

```bash
git push origin main
```

GitHub Actions akan:
1. Menjalankan lint dan test
2. Membangun lima image dan mendorongnya ke GHCR dengan tag SHA commit
3. SSH ke VPS, `docker compose pull`, lalu `docker compose up -d`
4. Menunggu health check dan melakukan rollback jika gagal

Deploy manual jika perlu:

```bash
ssh user@vps 'cd ~/nimbus && ./deploy.sh'
```

### Backup

```bash
# cron harian, dipasang oleh bootstrap.sh
0 2 * * * cd ~/nimbus && ./scripts/backup.sh
```

Melakukan `pg_dump` keempat database, mengompresnya, dan menyimpan 7 hari terakhir.

### Perkiraan biaya

| Komponen | Biaya |
|---|---|
| VPS 2 vCPU / 4GB (Contabo, DigitalOcean, Biznet) | ~Rp 80.000–150.000/bulan |
| Domain | ~Rp 150.000/tahun |
| Open-Meteo | Gratis |
| **Total** | **di bawah Rp 200.000/bulan** |

---

## Konvensi Kode

### Aturan layer

| Layer | Boleh | Dilarang |
|---|---|---|
| `controller` | Parsing request, validasi bentuk, panggil service, format response | Business logic, akses DB, panggil service lain |
| `service` | Business logic, orkestrasi, transaksi, mapping model↔DTO | Menyentuh `gin.Context`, menulis SQL, mengembalikan `model` ke controller |
| `repository` | Query database milik sendiri | Business logic, memanggil service, mengakses DB service lain |
| `client` | HTTP call keluar, mapping response eksternal → DTO internal | Business logic, akses DB |
| `model` | Struktur tabel + tag GORM | Tag JSON untuk API, business logic, apa pun soal HTTP |
| `dto` | Tag validasi, bentuk request/response | Tag GORM, business logic |

### Penamaan

```go
// Interface: nama benda, tanpa awalan I
type WeatherService interface { ... }
type LocationClient interface { ... }

// Implementasi: huruf kecil, tidak diekspor
type weatherService struct { ... }

// Konstruktor: New + nama interface, mengembalikan interface
func NewWeatherService(...) WeatherService { ... }
```

### Error

Setiap error yang menyeberangi batas layer harus berupa `*apperror.AppError`:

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

Tiga error terakhir tidak ada di monolit. Mereka adalah bahasa baru yang harus kamu kuasai.

### Context

`context.Context` adalah parameter **pertama** di setiap fungsi yang menyeberangi batas proses. Tidak ada `context.Background()` di dalam layer service — selalu turunkan dari request.

```go
func (s *weatherService) GetCurrent(ctx context.Context, ...) // ✅
func (s *weatherService) GetCurrent(city string)              // ❌
```

### Logging

```go
// ✅ Terstruktur, dengan correlation ID (otomatis dari ctx)
s.log.Info(ctx, "weather fetched",
    zap.String("city", city),
    zap.String("provider", "open-meteo"),
    zap.Duration("latency", elapsed),
    zap.Bool("cache_hit", false),
)

// ❌ Tidak bisa di-query, tidak bisa dikorelasikan
log.Printf("got weather for %s", city)
```

### Panggilan keluar

Setiap panggilan HTTP keluar **wajib** punya timeout eksplisit. Tidak ada pengecualian.

```go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()
```

---

## Testing

```
Piramida:
  Integration (sedikit)  → alur lengkap lewat gateway, pakai testcontainers
  Service     (banyak)   → business logic, repository & client di-mock
  Client      (sedang)   → parsing response, perilaku retry & breaker
```

Yang **wajib** ditest di project ini, karena inilah inti pelajarannya:

- Perilaku `client` saat upstream mengembalikan 500
- Perilaku `client` saat upstream timeout
- Circuit breaker: membuka setelah N kegagalan, setengah-terbuka setelah cooldown
- Konsumer event: idempotency saat `event_id` yang sama datang dua kali
- Degradasi: weather-service tetap melayani `?lat=&lon=` saat location-service mati

```bash
make test
make test-unit
make test-integration      # butuh Docker
make coverage
```

---

## Referensi

- [Go Project Layout](https://github.com/golang-standards/project-layout)
- [Twelve-Factor App](https://12factor.net/)
- [Open-Meteo API](https://open-meteo.com/en/docs) — gratis, tanpa API key
- [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream)
- [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)
- [Caddy](https://caddyserver.com/docs/)

---

## Lisensi

MIT
