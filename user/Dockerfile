#FROM node:20
FROM node:20.19.5-alpine3.21 AS build
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install

#container
FROM node:20.19.5-alpine3.21
#create a user and group
WORKDIR /opt/server
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /opt/server
EXPOSE 8080
LABEL com.projects="roboshop"\
      component="user"\
      created_by="shivanand"  
ENV MONGO="true"\
     REDIS_URL="redis://redis:6379"\
     MONGO_URL="mongodb://mongodb:27017/users"
COPY --from=build --chown=roboshop:roboshop /opt/server /opt/server
USER roboshop
CMD ["server.js"]
ENTRYPOINT ["node"]



# FROM node:20
# WORKDIR /opt/server
# EXPOSE 8080
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO="true"\
#     REDIS_URL="redis://redis:6379"\
#     MONGO_URL="mongodb://mongodb:27017/users"
# CMD ["node", "server.js"]