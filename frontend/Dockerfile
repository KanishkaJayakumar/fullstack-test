# FROM node:22
# WORKDIR /app
# COPY package*.json ./
# RUN npm install
# COPY . .
# RUN npm run build
# EXPOSE 4200
# CMD ["npm", "start"]
# frontend/Dockerfile
# FROM node:22 AS build
# WORKDIR /app
# COPY . .
# RUN npm install && npm run build --prod

# FROM nginx:alpine
# COPY --from=build /app/dist/frontend /usr/share/nginx/html
# EXPOSE 80
# CMD ["nginx","-g","daemon off;"]

# ---------- Stage 1: Build Angular app ----------
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build --prod

# ---------- Stage 2: Serve via Nginx ----------
FROM nginx:alpine
# Copy Angular build output to Nginx html directory
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
# Optional: custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

