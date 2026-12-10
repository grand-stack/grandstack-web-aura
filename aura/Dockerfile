# Copyright (c) "Neo4j"
# Neo4j Sweden AB [http://neo4j.com]
# Build with the repository root as the context: docker build -f aura/Dockerfile .
FROM node:24.23.0-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f AS build
WORKDIR /app
COPY package.json package-lock.json tsconfig.base.json ./
COPY aura/package.json aura/
COPY mock-aura/package.json mock-aura/
COPY gateway/package.json gateway/
COPY web/package.json web/
RUN npm ci --workspace aura --include-workspace-root
COPY aura ./aura
RUN npm run build -w aura && npm prune --omit=dev --workspace aura --include-workspace-root

FROM node:24.23.0-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f
ENV NODE_ENV=production
WORKDIR /app/aura
COPY --from=build /app/node_modules /app/node_modules
COPY --from=build /app/aura/dist ./dist
COPY aura/package.json ./
USER node
EXPOSE 4010
CMD ["node", "dist/index.js"]
