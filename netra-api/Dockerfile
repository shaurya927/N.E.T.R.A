# ─── N.E.T.R.A. API  ─────────────────────────────────────────────────────────
# Lightweight Node 20 Alpine image for the Express backend
# ──────────────────────────────────────────────────────────────────────────────

FROM node:20-alpine

WORKDIR /app

# Install production dependencies first (layer caching)
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Copy application source
COPY . .

# Create uploads directory if it doesn't exist
RUN mkdir -p uploads

EXPOSE 5000

CMD ["node", "server.js"]
