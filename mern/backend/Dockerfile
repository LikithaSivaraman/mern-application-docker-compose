# setting the base image
FROM node:18
# work directory inside the container
WORKDIR /app
# copying the dependies file into working directory
COPY package*.json .
# exposing the backend port
EXPOSE 5050
# installing the node modules
RUN npm install
# copying all the files and directories and  build context files in the current working directory
COPY . .
# starting the backend service
CMD ["npm","start"]