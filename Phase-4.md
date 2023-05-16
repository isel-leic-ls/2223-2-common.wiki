# Phase 4

## Introduction

This document describes the requirements for the fourth and final phase of the Software Laboratory project.

## Requirements

### Additional Operations ###
 
* Update the create user operation, to receive a password.

* Create a new operation that receives the user's email and password, and returns the user's token.  


### Single Page Application

* Produce views to create a new user (Sign In) and to obtain the user's token (Login). 
* The received token should be stored until the user closes the browser window/tab or explicitly executes logout. 

### Hosting on Render

Host the application on the [Render](https://render.com).
* Create an [Render](https://render.com) free account. Render is an example of a Platform-as-a-Service (PaaS) provider.

* On the Render web site, create a new [PostgreSQL instance](https://dashboard.render.com/new/database)
  * Select the "Frankfurt(EU Central)" region.
  * Create the tables in the render Postgres database, use psql, pgAdmin or a similar tool.

* Add the `Dockerfile` to the the root of the group repository, this file should contain all the information to create the docker image, see our example [here](https://github.com/isel-leic-ls/2223-2-common/blob/main/Dockerfile)
* Add the `settings.gradle.kts` file to the the root of the group repository, with the name of the project, see our example [here](https://github.com/isel-leic-ls/2223-2-common/blob/main/settings.gradle.kts)
* On the Render web site, create a new [Web Service](https://dashboard.render.com/select-repo?type=web) 
  * Connect your Git repository to Render
  * Add a `JDBC_DATABASE_URL` environment variable to your the new Web Service, using the credentials available in render Postgres dashboard.

Note: The service port must be obtained from the environment variable `PORT`

To launch application in developer machine

* Install docker desktop
* Add the Dockerfile to the the root of the group repository, this file should contain all the information to create the docker image, see our example [here](https://github.com/isel-leic-ls/2223-2-common/blob/main/Dockerfile)
* On the command line, `gradlew build`
* `docker build -t <name:x>` .
* `docker run -d -p 9000:8080 --env PORT=8080 --env JDBC_DATABASE_URL="jdbc:postgresql://host.docker.internal/<database>?user=<username>&password=<password>" <name:x>`


### Refactoring code

This phase should be used to critically review all code baseline, and refactoring to improve code quality should be a goal. 
Also, more tests should be produced ir order to increase the overall coverage.   

### Report

The technical report should be updated and/or extended with the relevant technical information.
The sections developed in the previous phases can be improved or changed.
**There should not be a separate report for each phase.**

### Delivery

The completed project must be delivery until June 18 (end of week 15), via the creation of a `1.0.0` tag on the GitHub repository. 
