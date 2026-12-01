FROM node:14-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
ARG API_HOST=http://localhost:3002
RUN grep -rl "http://localhost:4000" src | xargs sed -i "s|http://localhost:4000|${API_HOST}|g"
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
