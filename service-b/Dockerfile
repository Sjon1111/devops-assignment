FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --chown=appuser:appgroup . .

USER appuser

EXPOSE 3000

CMD ["node", "worker.js"]