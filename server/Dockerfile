FROM node:22-bookworm-slim AS builder
WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY package.json package-lock.json ./
COPY server/package.json ./server/package.json
COPY client/package.json ./client/package.json

# Install dependencies
RUN npm ci --workspace=server --include-workspace-root=false

# Copy Prisma schema and backend source
COPY server/prisma ./server/prisma
COPY server/src ./server/src

# Generate Prisma client
RUN npm run db:generate --workspace=server

# Validate backend source
RUN npm run check --workspace=server

# Dedicated one-shot migration stage retains the Prisma CLI and committed SQL.
FROM builder AS migrator
WORKDIR /app/server
USER node
CMD ["../node_modules/.bin/prisma", "migrate", "deploy"]

# The API runtime has only production dependencies.
FROM builder AS production-deps
RUN npm prune --omit=dev --workspace=server --include-workspace-root=false

FROM node:22-bookworm-slim AS production

ENV NODE_ENV=production
ENV PORT=5000

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=production-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=production-deps --chown=node:node /app/server ./server

WORKDIR /app/server

USER node

EXPOSE 5000

# Check the existing API health endpoint
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 5000) + '/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "src/server.js"]
