FROM node:alpine

# Use a non-root workdir
WORKDIR /app

COPY package.json .
RUN npm install
COPY . .

CMD ["node", "index.js"]

