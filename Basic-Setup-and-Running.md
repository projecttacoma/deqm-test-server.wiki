These instructions are intended to detail the setup and running of DEQM Test Server.

## Prerequisites
- [Node.js >=11.15.0](https://nodejs.org/en/)
- [MongoDB >= 5.0](https://www.mongodb.com)
- [Git](https://git-scm.com/)
- [Docker](https://docs.docker.com/get-docker/)

## Installation
Clone the following repository to a local directory:
```bash
git clone https://github.com/projecttacoma/deqm-test-server.git
```

Then, install the dependencies for the project:
```bash
npm install
```

## Running DEQM Test Server
This test server makes use of [MongoDB](https://www.mongodb.com), a cross-platform document-oriented database program.

Follow the [MongoDB Community Edition installation guide](https://docs.mongodb.com/manual/installation/) for your platform, and follow the commands for running MongoDB on your machine.

Alternatively, this test server can be run with Docker by calling `docker-compose up --build`.

Once MongoDB is running on your machine or the Docker image has been built, run `npm start` to start up the FHIR server at `localhost:3000`. The server can also be run in "watch" mode with `npm run start:watch`. After starting the server, you should receive the following output in the terminal:

```
{"level":"info","message":"Starting the FHIR Server at localhost:3000"}
{"level":"info","message":"Connected to database"}
```

