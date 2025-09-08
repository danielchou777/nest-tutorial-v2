### Module 0 — Environment Setup & Docker Basics

Goal: Get your environment ready, scaffold a Nest app, add a `/health` endpoint, start it locally, and run Postgres in Docker. Expect 60–90 minutes.

---

## What you’ll complete
- Verified tools: Node 20+, npm, nvm, Nest CLI, Docker Desktop, Terraform CLI
- New Nest app running at `http://localhost:3000/health`
- Local Postgres via `docker compose up -d db`
- Baseline commit

---

## 0) Verify/install prerequisites (macOS)

Run these in Terminal.

```bash
# Homebrew (skip if installed)
which brew || /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# nvm (skip if installed)
command -v nvm || brew install nvm
# ensure nvm loads in bash
grep -q 'NVM_DIR' ~/.bashrc || cat >> ~/.bashrc <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && . "/opt/homebrew/opt/nvm/nvm.sh"
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && . "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"
EOF
# If bash doesn't load .bashrc on login shells, ensure .bash_profile sources it:
grep -q '. ~/.bashrc' ~/.bash_profile 2>/dev/null || echo '. ~/.bashrc' >> ~/.bash_profile
source ~/.bashrc

# Node 20 + npm
nvm install 20
nvm use 20
node -v
npm -v

# Docker Desktop (install via GUI if not present), then:
docker --version

# Terraform
brew install terraform
terraform -version

# Nest CLI (optional; you can also use npx each time)
npm i -g @nestjs/cli
nest --version
```

Expected:
- Node v20.x, npm 10.x+, Docker prints a version, Terraform v1.x, Nest CLI prints a version.

---

## 1) Create the Nest app

We’ll place the app in `server/` so the root `README.md` remains clean.

```bash
cd /Users/daniel.chou/Desktop/nestjs-tutorial
npx @nestjs/cli@latest new server --package-manager npm --strict
cd server
npm run start:dev
```

Verify:
```bash
curl http://localhost:3000
```
You should see “Hello World!” in the response.

---

## 2) Add a health endpoint

Edit `server/src/app.controller.ts` and replace contents with:

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller()
export class AppController {
  @Get()
  getHello(): string {
    return 'Hello World!';
  }

  @Get('health')
  getHealth() {
    return { status: 'ok' };
  }
}
```

Restart (if needed), then verify:
```bash
curl http://localhost:3000/health
```
Expected response:
```bash
{"status":"ok"}
```

---

## 3) Start Postgres via Docker Compose

Create `docker-compose.yml` at the repo root: `/Users/daniel.chou/Desktop/nestjs-tutorial/docker-compose.yml`

```yaml
version: '3.8'

services:
  db:
    image: postgres:16-alpine
    container_name: nestjs-postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: taskdb
    ports:
      - "5432:5432"
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  db_data:
```

Run it:
```bash
cd /Users/daniel.chou/Desktop/nestjs-tutorial
docker compose up -d db
docker ps --filter "name=nestjs-postgres"
```

Verify Postgres connectivity:
```bash
docker exec -it nestjs-postgres psql -U postgres -d taskdb -c "select version();"
```

If port 5432 is busy, change the host port to `5433:5432` in `docker-compose.yml`, then:
```bash
docker compose down
docker compose up -d db
```

---

## 4) Baseline commit

```bash
cd /Users/daniel.chou/Desktop/nestjs-tutorial
git add -A
git commit -m "Module 0: Nest app scaffolded in server/, /health endpoint, Postgres docker-compose"
```

---

## Troubleshooting

- Port 3000 in use: stop other processes or run `PORT=3001 npm run start:dev` inside `server/`.
- nvm not found after install: ensure the nvm init lines are in `~/.bashrc`, and `~/.bash_profile` sources `~/.bashrc`, then `source ~/.bashrc`.
- Docker Desktop not running: open the app, wait for “Docker is running,” then retry `docker compose up -d db`.
- Postgres healthcheck flapping: run `docker logs nestjs-postgres` and verify the password/env vars match.

---

## Done → Your Module 0 deliverables

- `http://localhost:3000/health` returns `{"status":"ok"}`
- `docker compose up -d db` succeeds, container is healthy
- Baseline committed