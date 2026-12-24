# Copyright (c) "Neo4j"
# Neo4j Sweden AB [http://neo4j.com]
# Build with the repository root as the context: docker build -f mock-aura/Dockerfile .
FROM node:24.24.0-slim@sha256:57701ab7c5e907b8a28c043c4ae5dad66156fc2016bc05602f07d688cf2c0202 AS build
WORKDIR /app
COPY package.json package-lock.json tsconfig.base.json ./
COPY aura/package.json aura/
COPY mock-aura/package.json mock-aura/
COPY gateway/package.json gateway/
COPY web/package.json web/
RUN npm ci --workspace mock-aura --include-workspace-root
COPY mock-aura ./mock-aura
RUN npm run build -w mock-aura

FROM node:24.24.0-slim@sha256:57701ab7c5e907b8a28c043c4ae5dad66156fc2016bc05602f07d688cf2c0202
ENV NODE_ENV=production
WORKDIR /app/mock-aura
COPY --from=build /app/mock-aura/dist ./dist
COPY mock-aura/package.json ./
USER node
EXPOSE 4020
CMD ["node", "dist/main.js"]
