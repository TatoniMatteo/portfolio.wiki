# Development and deployment

## Run locally

Requires Node.js 24 and npm.

```bash
npm ci
npm run dev
```

## Build and checks

```bash
npm run build
npm run lint
npm test
npm run test:updater
npm run test:runtime
```

Browser tests require Playwright Chromium (`npx playwright install chromium`). Generated output is under `target/`.

## Docker

The image `ghcr.io/tatonimatteo/portfolio` serves the site and runs the CV updater in one container. Configure credentials in `.env`; keep private keys out of Git and mount the GitHub App key as a Docker secret.

```bash
docker compose pull
docker compose up -d --no-build --remove-orphans
```

The default HTTP port is 8080. For the `ingress_portfolio` network, use `docker-compose.server.yml`; its upstream is `portfolio-web:8080`. Keep the existing Compose project name and `cv-data` volume during migration.

GitHub Actions builds and scans AMD64 and ARM64 before publishing `latest` and the UTC release date tag (`YYYYMMDD`).
