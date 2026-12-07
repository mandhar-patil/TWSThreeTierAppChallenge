
FROM node:20-alpine

WORKDIR /usr/src/app

# Update Alpine security packages
RUN apk update && apk upgrade --no-cache

# Install dependencies
COPY package*.json ./
RUN npm ci

# Copy application source
COPY . .

EXPOSE 3000

CMD ["node", "index.js"]

