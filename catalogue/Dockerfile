#FROM node:20
FROM node:20.20.2-alpine3.22 AS build
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install

#container
FROM node:20.20.2-alpine3.22
WORKDIR /opt/server
COPY --from=build /opt/server /opt/server
ENV MONGO="true"\
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
