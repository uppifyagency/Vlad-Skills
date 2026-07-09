# Chapter 5: Deploying the Application with Docker and CI/CD

## Core Idea
Package the MERN backend and frontend into Docker images, deploy them manually to the cloud (Docker Hub registry + Google Cloud Run + MongoDB Atlas), then automate testing (CI) and deployment (CD) with GitHub Actions.

## Key Concepts
- **Dockerfile**: Step-by-step build instructions; every file begins with `FROM <base-image>`.
- **Image layer caching**: Each instruction is a layer; only layers after a change are rebuilt — copy `package*.json` and `npm install` before `COPY . .` to maximize cache hits.
- **Multi-stage build**: Use one `FROM ... AS build` stage to compile, a second `FROM nginx AS final` stage to serve, discarding build tooling.
- **`ARG` vs `ENV`**: `ARG` = build-time variable (changeable via `--build-arg`); `ENV` = persists at container runtime.
- **exec form vs shell form**: `CMD ["npm","start"]` (exec) runs directly and receives signals; `CMD npm start` (shell) wraps in `/bin/sh -c`.
- **Docker Compose**: `compose.yaml` defines and runs multi-container apps (database + backend + frontend) together.
- **CI / CD**: CI auto-runs lint+tests on PRs/pushes; CD auto-deploys after merge. Auto-deploy to production = continuous *deployment*.
- **GitHub Actions terms**: workflow → triggered by `on:` events; contains `jobs`; each job runs in a `runner`; jobs contain `steps`/`actions`.

## Techniques & Steps
- **Backend Dockerfile**: `FROM node:20` → `WORKDIR /app` → `COPY package.json package-lock.json ./` → `RUN npm install` → `COPY . .` → `CMD ["npm","start"]`. Add `.dockerignore` with `node_modules` and `.env*`.
- **Frontend multi-stage Dockerfile**: build stage compiles Vite (`RUN npm run build`), final stage `FROM nginx` copies `COPY --from=build /build/dist .` into nginx html dir. No `CMD` needed (nginx provides one).
- **Deploy flow**: build for linux (`--platform linux/amd64`) → `docker tag` → `docker push` to Docker Hub → create Cloud Run service pointing at `[USERNAME]/blog-backend`, add `DATABASE_URL` env var (Atlas connection string) → deploy frontend with `--build-arg VITE_BACKEND_URL=[backend-url]/api/v1`, set container port `80`.
- **CI matrix**: run `lint-and-build`/`lint-and-test` on `ubuntu-latest` across `node-version: [16.x, 18.x, 20.x]` using `actions/checkout@v3` + `actions/setup-node@v3` (`cache: 'npm'`).
- **CD secrets**: store `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GOOGLECLOUD_SERVICE_ACCOUNT`, `GOOGLECLOUD_CREDENTIALS` (service-account JSON), `GOOGLECLOUD_REGION` as repo secrets; CD builds+pushes images then deploys via `google-github-actions/deploy-cloudrun@v1`, chaining backend URL into the frontend build.

## Code Examples
```dockerfile
FROM node:20 AS build
ARG VITE_BACKEND_URL=http://localhost:3001/api/v1
WORKDIR /build
COPY package.json .
COPY package-lock.json .
RUN npm install
COPY . .
RUN npm run build

FROM nginx AS final
WORKDIR /usr/share/nginx/html
COPY --from=build /build/dist .
```
- **What it demonstrates**: A multi-stage frontend image — Vite build artifacts served by nginx, build tooling discarded.

```yaml
- name: Use Node.js ${{ matrix.node-version }}
  uses: actions/setup-node@v3
  with:
    node-version: ${{ matrix.node-version }}
    cache: 'npm'
- name: Run linter
  run: npm run lint
```
- **What it demonstrates**: A GitHub Actions step matrix-parameterized over Node versions with npm dependency caching.

## Reference Tables / Commands & APIs
| Command | Purpose |
|---|---|
| `docker image build -t blog-backend backend/` | Build image |
| `docker run -it -e PORT=3001 -e DATABASE_URL=... -p 3001:3001 blog-backend` | Run container; `host.docker.internal` reaches host MongoDB |
| `docker run -it -p 3000:80 blog-frontend` | Serve nginx frontend (port 80 → 3000) |
| `docker compose up` | Start all services |
| `docker build --platform linux/amd64 -t blog-backend .` | Build for Linux/cloud |
| `docker tag` / `docker push` / `docker login` | Publish to Docker Hub |
| `docker container/image/volume/network/system prune` | Clean up unused objects (`image prune -a`, `system prune --volumes`) |
- **compose.yaml keys**: `version: '3.9'`, `services:`, `image:`, `build:`/`context:`/`args:`, `ports:`, `environment:`, `depends_on:`.
- **Cloud actions**: `docker/login-action@v2`, `docker/build-push-action@v4`, `google-github-actions/auth@v1`, `google-github-actions/deploy-cloudrun@v1`.

## Anti-patterns
- **Copying `node_modules`/`.env` into images**: Bloats image and leaks secrets — always add a `.dockerignore`.
- **`COPY . .` before `npm install`**: Breaks layer caching, forcing a full reinstall on every code change.
- **Plain env var for credentials**: For real apps use Cloud Run Secrets / workload identity federation, not exported service-account JSON.

## Key Takeaways
1. Order Dockerfile instructions to exploit layer caching (deps before source).
2. Use multi-stage builds to keep final images small and serve static frontends via nginx.
3. Cross-build with `--platform linux/amd64` before pushing to a cloud provider.
4. CI on PRs (lint+test across Node versions) catches regressions before merge; failed matrix jobs auto-cancel siblings.
5. Store all credentials as GitHub repo secrets; CD chains backend deploy → frontend build (injecting backend URL) → frontend deploy.

## Connects To
- **Ch 2**: Reuses the `mongo` Docker image and container knowledge.
- **Ch 6**: Adds `JWT_SECRET` as another env var/secret to manage in this deployment.
- **Ch 9**: CI is extended with end-to-end Playwright tests.
