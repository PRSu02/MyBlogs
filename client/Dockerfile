FROM node:18-alpine
WORKDIR /app

ENV CI=true
ENV WDS_SOCKET_PORT=0
ENV BROWSER=none
ENV HOST=0.0.0.0

COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
