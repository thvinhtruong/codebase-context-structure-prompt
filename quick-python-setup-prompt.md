```
Scaffold a local-dev + production setup for a Python (FastAPI) backend + Vite/React/TS frontend, shipped as ONE container. Do not write any business logic, routes, or UI components — only the infra/tooling files below. Use these exact names and paths:

PROJECT PARAMS (fill in or ask me): project_name, backend_port=8080, frontend_port=5173, python_version=3.12.

1. backend/pyproject.toml
   - Use `uv` as the package manager (not pip/poetry).
   - [project] deps: fastapi, "uvicorn[standard]", pydantic, pydantic-settings, httpx.
   - [dependency-groups].dev: pytest, pytest-asyncio, ruff.
   - [tool.uv] package = true; build-system = hatchling; [tool.hatch.build.targets.wheel] packages = ["app"].
   - [tool.pytest.ini_options] asyncio_mode = "auto", testpaths = ["tests"].
   - [tool.ruff] line-length = 100, target-version matching python_version.
   - Create backend/app/main.py with a minimal FastAPI app exposing GET /api/health -> {"status":"ok"}. Nothing else.

2. frontend/ — scaffold via Vite React-TS template conventions (package.json, tsconfig, src/main.tsx, src/App.tsx minimal placeholder).
   - package.json scripts: dev="vite", build="tsc --noEmit && vite build", preview="vite preview".
   - frontend/vite.config.ts: dev server on {frontend_port}, with a proxy rule for '/api' -> target: process.env.VITE_PROXY_TARGET ?? 'http://backend:{backend_port}', changeOrigin: true. Comment explaining the override is for running vite outside compose.
   - build.outDir = "dist", sourcemap: true.

3. compose.yaml (repo root) — LOCAL DEV ONLY, comment that this is NOT what runs in prod (the Dockerfile is):
   - service `backend`: image python:{python_version}-slim, working_dir /app/backend, command installs uv (pip install uv==<pin>), then `uv sync`, then `uv run uvicorn app.main:app --host 0.0.0.0 --port {backend_port} --reload`. Bind-mount ./backend, plus a NAMED VOLUME for .venv so deps survive restarts (this is the key trick for fast reload). Ports {backend_port}:{backend_port}. env_file .env (required: false).
   - service `frontend`: image node:20-slim, working_dir /frontend, command `npm install --silent && npm run dev -- --host 0.0.0.0`. Bind-mount ./frontend plus a NAMED VOLUME for node_modules. Ports {frontend_port}:{frontend_port}. depends_on backend.
   - Declare both named volumes at the bottom.

4. Dockerfile (repo root) — PRODUCTION, single image serving both:
   - Stage 1 `frontend-build` (node:20-slim): copy package*.json, `npm ci` with a cache mount, copy source, `npm run build`.
   - Stage 2 `backend` (python:{python_version}-slim): set PYTHONUNBUFFERED=1, PYTHONDONTWRITEBYTECODE=1, UV_COMPILE_BYTECODE=1, UV_LINK_MODE=copy, PORT={backend_port}. Install uv (pinned version). Copy pyproject.toml first and `uv sync --no-dev --no-install-project` with a uv cache mount (layer-cache deps before source). Then copy backend source and `uv sync --no-dev` again. Copy --from=frontend-build /frontend/dist into /app/frontend/dist. Add backend/.venv/bin to PATH. EXPOSE {backend_port}. CMD runs uvicorn (no --reload in prod).
   - In app/main.py, mount /app/frontend/dist as static files at "/" with html=True, ONLY if the directory exists, so local dev (no dist/) doesn't break.

5. Makefile (repo root):
   - dev: docker compose up
   - test: cd backend && uv run pytest
   - build: docker build -t {project_name} .
   - check: python3 scripts/preflight.py
   - clean: docker compose down -v && rm -rf backend/.venv frontend/node_modules frontend/dist

6. scripts/preflight.py — checks docker (engine running), node>=20, python>={python_version}, git as required; uv and gh as optional. Pretty-print pass/fail, exit 1 if any required check fails.

7. .env.example — explain that .env is for LOCAL DEV ONLY (compose env_file), document VITE_PROXY_TARGET as the one override knob, and state that production secrets are injected by the deploy pipeline, not this file.

8. .dockerignore and .gitignore covering: node_modules, dist, .venv, __pycache__, .env, .git.

After scaffolding, run `make build` to confirm the production image builds, and `docker compose config` to validate compose.yaml syntax. Report what was created — do not implement any actual API routes or UI beyond the health-check placeholder.
```