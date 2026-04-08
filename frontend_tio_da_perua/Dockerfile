FROM node:22-alpine
WORKDIR /app

# Non-interactive Expo / dev server
ENV CI=1 \
    EXPO_NO_TELEMETRY=1

COPY package.json package-lock.json ./
RUN npm install --force

COPY . .

EXPOSE 8081
# Bind to all interfaces so the app is reachable from the host through Docker port mapping
CMD ["npm", "run", "web"]
