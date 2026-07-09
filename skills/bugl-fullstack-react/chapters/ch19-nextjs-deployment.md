# Chapter 19: Deploying a Next.js App

## Core Idea
Deploy a Next.js app the easy way with the Vercel CLI (Preview → Production, env vars in the dashboard), or build a portable custom deployment with a multi-stage Docker image using Next.js `output: 'standalone'`.

## Key Concepts
- **Vercel**: The hosting platform from the makers of Next.js; deploys via the `vercel` CLI with a free tier.
- **Preview vs Production deployment**: `vercel` creates a Preview (login-required, shareable, commentable); `vercel --prod` promotes to a publicly accessible Production deployment.
- **Standalone output**: `output: 'standalone'` makes Next.js emit a `.next/standalone` folder containing only the files and `node_modules` needed to run — deployable without re-installing dependencies.
- **Multi-stage Dockerfile**: `base` → `build` → `final` stages; the final image copies only standalone artifacts and runs `node server.js` as a non-root `nextjs` user.
- **Build args vs runtime env**: env vars are needed both at build (`ARG` / `--build-arg`, because Next.js statically builds some routes) and at runtime (`ENV` / `docker run -e`).
- **`sharp`**: Native library Next.js uses to resize/optimize images in production; installed explicitly in the Docker build.

## Techniques & Steps
- **Deploy with Vercel**: `cp -R ch18 ch19` → install `vercel` CLI globally → run `vercel`, log in, accept defaults. First build fails if `DATABASE_URL` points at `localhost`.
- **Set env vars in Vercel**: provision/reuse a MongoDB Atlas cluster, verify with `mongosh "<connection-string>"`, clear stale collections (`db.posts.drop()`, `db.users.drop()`), then add `DATABASE_URL` (and for prod `JWT_SECRET`, `BASE_URL`) under Project → Settings → Environment Variables → Save. Re-run `vercel`.
- **Promote to production**: after confirming the Preview works, `vercel --prod`. Use a domain from the Domains section (default `https://ch19-<username>.vercel.app/`), not the raw CLI URL.
- **Custom Docker deploy**: set `output: 'standalone'` in `next.config.mjs`; add a `.dockerignore`; write a 3-stage Dockerfile; build with `--build-arg` for each env var; run with `docker run -e` for each, `-p 3000:3000`, `--restart unless-stopped`. Note the trailing `.` (build context) in `docker build`.
- **Scaling note**: multi-instance setups need a shared volume so cache and optimized images are shared (automatic on Vercel) — out of scope here; see Next.js self-hosting docs.

## Code Examples
```js
// next.config.mjs — emit a portable standalone build
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
}
export default nextConfig
```
- **What it demonstrates**: The single config change that enables Docker-friendly deployment.

```dockerfile
FROM node:20 AS base

FROM base AS build
WORKDIR /app
COPY package.json .
COPY package-lock.json .
RUN npm install
RUN npm install sharp            # image optimization in production
COPY . .
ARG DATABASE_URL                 # build-time env (some routes built statically)
ARG JWT_SECRET
ARG BASE_URL
RUN npm run build

FROM base AS final
WORKDIR /app
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=build /app/public ./public
RUN mkdir -p .next
RUN chown nextjs:nodejs .next
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
EXPOSE 3000
ENV PORT 3000
ENV HOSTNAME "0.0.0.0"
ENV NODE_ENV production
USER nextjs
CMD ["node", "server.js"]
```
- **What it demonstrates**: Multi-stage build that copies only standalone artifacts and runs as a non-root user.

```bash
# Build (build-args) and run (runtime env) the image
docker build \
  -t blog-nextjs \
  --build-arg "DATABASE_URL=mongodb://host.docker.internal:27017/blog" \
  --build-arg "JWT_SECRET=replace-with-random-secret" \
  --build-arg "BASE_URL=http://localhost:3000" \
  .

docker run \
  -d --name blog-app -p 3000:3000 \
  -e "DATABASE_URL=mongodb://host.docker.internal:27017/blog" \
  -e "JWT_SECRET=replace-with-random-secret" \
  -e "BASE_URL=http://localhost:3000" \
  --restart unless-stopped \
  blog-nextjs
```
- **What it demonstrates**: Env vars passed at both build (`--build-arg`) and run (`-e`); `host.docker.internal` reaches the host's MongoDB.

## Reference Tables / Commands & APIs
- `cp -R ch18 ch19`
- `npm install -g vercel@33.5.3` — install Vercel CLI globally.
- `vercel` — deploy to Preview; `vercel --prod` — deploy to Production.
- `mongosh "<connection-string>"` — verify Atlas connection.
- `.dockerignore`: `node_modules`, `.env*`, `.vscode`, `.git`.
- `next.config.mjs`: `output: 'standalone'`.
- Standalone copy targets: `/app/public`, `/app/.next/standalone` → `./`, `/app/.next/static` → `./.next/static`.
- Container env: `PORT 3000`, `HOSTNAME "0.0.0.0"`, `NODE_ENV production`; entrypoint `node server.js`.

## Anti-patterns
- **Deploying with `DATABASE_URL=localhost`**: build fails on Vercel; use an Atlas connection string and set it in the dashboard.
- **Omitting the trailing `.` in `docker build`**: that dot is the build context (where the Dockerfile is found) — leaving it out breaks the build.
- **Running the container as root**: create and switch to a dedicated `nextjs` user for least privilege.
- **Setting env vars only at runtime for Docker**: Next.js needs them at build time too (statically built routes), so pass `--build-arg` as well.

## Key Takeaways
1. Vercel is the fastest path: CLI login, set env vars in the dashboard, `vercel` for Preview then `vercel --prod`.
2. Preview deployments are private/shareable for QA; Production is public — promote only after verifying Preview.
3. `output: 'standalone'` is the key to a small, self-contained Docker image with no node_modules reinstall.
4. Pass env vars both as build args and runtime env; use `host.docker.internal` to reach a host-local DB.
5. Multi-stage Docker builds keep the final image lean and run as a non-root `nextjs` user.
6. Multi-instance self-hosting requires a shared volume for cache/optimized images — handled automatically on Vercel.

## Connects To
- **Ch 18**: `sharp` (image optimization) and standalone output build on the optimization work done there.
- **Ch 17**: Production env vars (`JWT_SECRET`) and `DATABASE_URL` come from the RSC/auth data layer.
- **Ch 5**: Reuses Docker fundamentals and MongoDB Atlas setup; the container can be deployed to any cloud like in that chapter.
