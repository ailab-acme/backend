# acme backend

Made-up backend for the AI-Lab sandbox spike, customer "Acme". No real data and no secrets.

- `docker compose up`: Postgres and the API on port 3000 (`/api/hello`, `/api/orders`).
- `npm install && npm test`: a Testcontainers test against a throwaway Postgres; needs Docker.

The database password in `compose.yaml` is a local placeholder for a throwaway container.
Pushed through the egress proxy (round 10).
Pushed again after a wake (round 10).
