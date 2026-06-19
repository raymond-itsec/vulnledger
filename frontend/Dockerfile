# Node major version MUST match `.nvmrc` at the repo root. CI workflows
# read .nvmrc; this Dockerfile pins a specific minor + digest for
# supply-chain hardening. When bumping Node:
#   1. Update .nvmrc (single source of truth for major)
#   2. Update this FROM line (specific digest + minor for image)
#   3. Regenerate frontend/package-lock.json against the new Node
FROM node:24.17-alpine@sha256:156b55f92e98ccd5ef49578a8cea0df4679826564bad1c9d4ef04462b9f0ded6

WORKDIR /app

ARG APP_VERSION
ENV VITE_APP_VERSION=${APP_VERSION}

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

RUN chown -R node:node /app

USER node

EXPOSE 5173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0", "--port", "5173"]
