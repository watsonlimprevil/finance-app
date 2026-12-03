# 1. Use official Node image
FROM node:20-alpine AS builder

# 2. Set working directory inside container
WORKDIR /app

# 3. Copy package.json and package-lock.json first (for caching)
COPY package*.json ./

# 4. Install dependencies
RUN npm ci

# 5. Copy the rest of the backend code
COPY . .

RUN npx prisma generate

FROM node:20-alpine
LABEL maintainer="watson"
LABEL application="finance-backend"

WORKDIR /app

COPY --from=builder /app .

ENV NODE_ENV=production

# 6. Expose the backend port (optional but good practice)
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s  --retries=3 CMD wget --spider -q http://localhost:3000/health || exit 1

# 7. Start the backend
CMD ["npm", "start"]
