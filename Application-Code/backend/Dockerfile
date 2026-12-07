FROM node:20-alpine

WORKDIR /app

# Update Alpine OS packages
RUN apk update && apk upgrade --no-cache

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

EXPOSE 3500

CMD ["node", "index.js"]
