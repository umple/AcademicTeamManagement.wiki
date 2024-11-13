# Architecture Overview
The basic system consists of 3 main components as demonstrated by the diagram above. A web front-end written in React, an API written in Python using the flask library, and a no-SQL database using mongoDB
![image](https://github.com/user-attachments/assets/3df27f42-1f58-423c-a46b-b893e9e43f98)

## Front-end Architecture
The front-end is located in the [`./client`](https://github.com/umple/AcademicTeamManagement/tree/main/client) directory.

## API architecture
The api is located in the [`./server`](https://github.com/umple/AcademicTeamManagement/tree/main/server) directory. The path `./server/app` stores most of the code for the api, and is broken into three categories of file: entities, models, and controllers, the functions of which are demonstrated below.
![image](https://github.com/user-attachments/assets/340d4794-49c2-438d-a338-a468176503de)

## Database
Database architecture is represented by the following diagram.

Database is always stored on the local machine. In a development context, this means on the developer's machine, while in a production context, it is the virtual machine running off of a server. There is currently no way to transfer database data between machines through the app.

The database refers to Azure Entra ID (previously Active Directory) ***INSERT LINK*** for login authentication in all contexts. This means that erasing the user table may cause problems for developers as it will lock them out. This can be circumvented using API calls to add users directly ***INSERT INSTRUCTIONS***. the user table is linked to Entra ID by email address.

# Run Guide
```sh
git clone https://github.com/umple/AcademicTeamManagement.git
cp .env.template .env
```
In `.env`, add credentials to:
```
MONGODB_INITDB_ROOT_USERNAME=
MONGODB_INITDB_ROOT_PASSWORD=

PRIVATE_KEY=
```

## Server Installation
```sh
cd server

# Install `pipenv` package manager
$ pip install pipenv

# Create a new virtual environment and `Pipfile`
$ pipenv install

# Install `nodemon` globally to run the server continuously
$ npm install nodemon -g --save
```

## Run commands
The three components must be started separately, using `./gradlew runFrontendLocally`, `./gradlew runBackendLocally`, and `./gradlew startMongo` respectively. **Ensure the docker service is running using `systemctl start docker.service`.**

The respective run scripts are written in bash and can be found in [`./scripts`](https://github.com/umple/AcademicTeamManagement/tree/main/scripts).