# Chosen Beatz PRO

## Setup

npm install
docker compose -f docker/docker-compose.yml up --build
npm run dev

Web: http://localhost:3000
API: http://localhost:5000

## Notes

- Docker Desktop needs to be installed and running before `docker compose` works.
- The compose stack starts `web`, `api`, and `db`.
- Local development without Docker still works with `npm run build` and `npm run dev`.
