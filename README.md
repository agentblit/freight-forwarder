# HarborLane Freight Forwarder

Sample Next.js freight-forwarder workspace with:

- Sidebar: **Dashboard**, **Book order**, **Customs**
- Book order form (air / ocean) with embedded AgentBlit chat
- Dangerous-goods heuristics that update required upload documents
- Postgres persistence via Drizzle ORM

## Setup

```bash
pnpm install
# .env already points at staging DATABASE_URL
pnpm db:migrate
pnpm dev
```

App runs at [http://localhost:3083](http://localhost:3083).

## Pages

| Route | Description |
| --- | --- |
| `/dashboard` | Orders summary counts + recent bookings table |
| `/book-order` | Full booking form (left) + agent iframe (right) |
| `/customs` | Clearance queue of submitted shipments |

## Database

Set `DATABASE_URL` in `.env`:

- **Staging:** host `db-91onphe542.agentblit.com:31437`
- **Prod:** `freight-forwarder-postgres.internal.svc.cluster.local:5432` (k8s, `infra/regions/sg/shared/freight-forwarder.yaml`)

On submit, bookings are stored in the `orders` table with confirmation numbers (tracking, pickup, AWB/SWB) and full form payload JSON.

## Deploy (prod)

Runs in the Singapore cluster's `internal` namespace from `infra/regions/sg/shared/freight-forwarder.yaml`
(app + Postgres), served at `https://freight-forwarder.agentblit.com`.

```bash
cd freight-forwarder
docker build --platform linux/amd64 -t registry.agentblit.com/freight-forwarder:latest .
docker push registry.agentblit.com/freight-forwarder:latest
kubectl rollout restart deployment/freight-forwarder -n internal
kubectl rollout status deployment/freight-forwarder -n internal
```

Sign-in is "Login with Agentblit" only (OAuth client `freight-forwarder`, registered by
`pnpm oauth:seed` in the console repo).
