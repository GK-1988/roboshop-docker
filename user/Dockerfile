FROM node:24.23.0
EXPOSE 8080
#creates/app dir and switch to /app directory
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV REDIS_HOST="redis"
ENV CATALOGUE_HOST="catalogue"
ENV CATALOGUE_PORT="8080"
CMD ["node", "server.js"]