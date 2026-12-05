FROM node:22-alpine

ENV NODE_ENV=production \
    PORT=8080

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

# .env is excluded via .dockerignore; inject variables at run time with --env-file
COPY . .

USER node
EXPOSE 8080

CMD ["node", "main.js"]
