# URL Shortner

A URL shortener built as Node.js microservices. Create short links (random or custom), redirect through them, and see click stats for each one.

**Stack:** Node.js, Fastify, Express, PostgreSQL, Prisma, Redis, React (Vite), Docker, Kubernetes

## Features

- Shorten a URL with a random 7-character code or your own custom code
- Fast redirects served from a Redis cache
- Per-link stats: total clicks, clicks by day, top referrers
- Redirects and basic stats keep working when the analytics service is down
- Click events are queued in a Redis Stream, so they are saved when analytics comes back

## Architecture

```mermaid
flowchart LR
    FE[React frontend] -->|HTTP| GW[API gateway<br/>Fastify :4000]
    GW -->|create, list, cache miss| URL[url-service<br/>Express :4001]
    GW -->|stats| AN[analytics-service<br/>Express :4002]
    GW -->|cached redirect, click event| R[(Redis)]
    URL -->|cache, click event| R
    R -->|stream:clicks| AN
    URL --> DB1[(url_service DB)]
    AN --> DB2[(analytics_service DB)]
```

| Component | Responsibility |
|---|---|
| `api-gateway` | The only public backend. Serves cached redirects and forwards everything else. |
| `url-service` | Creates and resolves short codes. Owns the `url_service` database. |
| `analytics-service` | Reads click events and answers stats queries. Owns the `analytics_service` database. |
| `frontend` | Pages to create links, list them, and view stats. |

### How a redirect works

1. The gateway looks up `url:{code}` in Redis.
2. On a hit, it redirects straight away. On a miss, it asks `url-service`, which reads PostgreSQL and caches the result for an hour.
3. The click is counted with a Redis `INCR` and added to `stream:clicks`. The redirect doesn't wait for either.
4. `url-service` writes the counts to PostgreSQL in batches. `analytics-service` reads the stream and saves each click.

## Quick start

You need Docker.

```bash
git clone https://github.com/krishna306/URLShortner.git
cd URLShortner
docker compose up --build
```

- Frontend: http://localhost:5173
- API: http://localhost:4000

Database migrations run automatically when the services start.

## API

All requests go through the gateway.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/shorten` | Create a short link |
| `GET` | `/api/urls` | List all links, newest first |
| `GET` | `/api/urls/:code/stats` | Stats for one link |
| `GET` | `/:code` | Redirect to the long URL (302) |
| `GET` | `/health` | Health check |

```bash
curl -X POST http://localhost:4000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"longUrl": "https://example.com", "customCode": "demo"}'

curl -i http://localhost:4000/demo
curl http://localhost:4000/api/urls/demo/stats
```

`customCode` is optional. Errors: `400` if `longUrl` is missing, `404` for an unknown code, `409` if the custom code is taken, `502` if `url-service` is unavailable.

## Performance

Cached redirects, load-tested with autocannon at 500 concurrent connections on one laptop running local Kubernetes:

| Stage | Requests/sec |
|---|---|
| Baseline | 1,347 |
| Redis cache for lookups | 1,885 |
| Click counts in Redis | 2,267 |
| Batched analytics writes | 3,671 |
| Scaled out on Kubernetes | 4,910 |
| Cached redirects served by the gateway | 9,117 |
| Gateway moved from Express to Fastify | **17,262** (p50 23 ms, p99 108 ms, 0 errors) |

These runs were made when click events used Redis pub/sub. They have since moved to Redis Streams, and the test hasn't been repeated.

## Run without Docker

You need Node.js 20.19+, PostgreSQL and Redis. Create two databases, `url_service` and `analytics_service`, then add a `.env` file to each folder:

| File | Contents |
|---|---|
| `url-services/url-service/.env` | `DATABASE_URL`, `REDIS_URL`, `PORT=4001` |
| `url-services/analytics-service/.env` | `DATABASE_URL`, `REDIS_URL`, `PORT=4002` |
| `url-services/api-gateway/.env` | `URL_SERVICE_URL=http://localhost:4001`, `ANALYTICS_SERVICE_URL=http://localhost:4002`, `REDIS_URL`, `PORT=4000` |
| `frontend/.env` | `VITE_API_BASE_URL=http://localhost:4000` |

Example values: `DATABASE_URL="postgresql://user:password@localhost:5432/url_service?schema=public"` and `REDIS_URL="redis://localhost:6379"`.

In `url-service` and `analytics-service`, set up the database once:

```bash
npm install
npx prisma generate
npx prisma migrate deploy
```

Run `npm install` in `api-gateway` and `frontend` too, then start all four with `npm run dev`, each in its own terminal.

Set `INTERNAL_TOKEN` to the same value in `url-service` and `api-gateway` if `url-service` can be reached publicly. It protects the `/internal` routes, which are open when it isn't set.

## Run on Kubernetes

The manifests in `k8s/` use locally built images, so they are meant for Docker Desktop's built-in cluster.

```bash
docker compose build
kubectl apply -f k8s/
kubectl get pods,hpa -n urlshortener
```

The gateway scales between 2 and 5 pods and `url-service` between 1 and 5, targeting 60% CPU. Autoscaling needs [metrics-server](https://github.com/kubernetes-sigs/metrics-server) in the cluster.

## Deploy

[DEPLOY.md](DEPLOY.md) explains how to host it for free on Render, Neon and Upstash, using the included `render.yaml`.

## Project structure

```
├── url-services/
│   ├── api-gateway/
│   ├── url-service/
│   └── analytics-service/
├── frontend/
├── infra/postgres/       # creates the second database
├── k8s/                  # Kubernetes manifests
├── docker-compose.yml
├── render.yaml
└── DEPLOY.md
```

## Known limitations

- No user accounts or rate limiting. Anyone who can reach the API can create links and see all of them.
- `longUrl` is only checked for being present, not for being a valid URL.
- `analytics-service` runs as a single instance.
- A click can occasionally be recorded twice in analytics if a service fails between saving it and acknowledging it.
