FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install --omit=dev || npm install --omit=dev
COPY server.mjs ./
EXPOSE 25000
CMD ["npm", "start"]
