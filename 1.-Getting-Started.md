# OPP (Open Performance Platform)
Open Performance Platform - Trending and performance analysis for both server-side and client-side testing

* [Deploying](#deploying)
  * [Simple Setup](#simple-setup)
  * [Deploying to a separate DB server](#deploying-to-a-separate-db-server) 
* [Developing](#developing)
  * [APIs](#apis)
  * [UI](#ui)
* [Generating Test Data](#generating-test-data)

# Deploying
Deploying the platform with docker is very easy.

`docker-compose up -d`

_TIP: remember to create your docker API image before running this.  See APIs below_

## Simple Setup

Modify the `docker-compose.yml` file and set the environment variables for the UI and database.  

        ...
	services:
	  	...
	  ui:
		...
		environment:
		  - SSL_CERT_INFO="C=US/ST=MA/L=Boston/O=MyOrg/OU=Performance Team/Email=craig@myteam.org"
		  - SSL_DH_SIZE=512 #Diffie-Hellman size (increase value for higher security - slow to generate)
		  - NGINX_HOST_UI=opp-ui.mydomain.com
		  - NGINX_HOST_SVC=opp-svc.mydomain.com
		  - NGINX_PORT=443
	  mysql:
		...
		environment:
		  - MYSQL_ROOT_PASSWORD=Pa$$word!
		  - MYSQL_DATABASE=perfweb
		  - MYSQL_USER=oppuser
		  - MYSQL_PASSWORD=opppass
		...

The most important things here are setting the **NGINX_HOST_UI** and **NGINX_HOST_SVC** variables.  That is where you application will live.  If you are running locally, just modify your `hosts` file and add the following entry:

`127.0.0.1 opp-ui.mydomain.com opp-svc.mydomain.com`

## Deploying to a separate DB server

Ok, so you are fancy and want separate DB server.  I understand.  We do the same here 👍 

1. Remove all references of `mysql` from the docker-compose.yml
2. Open the OPP SVC application config `opp-service/src/main/resources/application.yml` file
3. Modify spring -> datasource property to point to your server
4. Save and rebuild docker image
5. Run the schema file from `opp-service/db/mysql/schema` on your database
6. Remember to config your DB user to match the users you set in the application.yml
7. Redeploy your environment with the changes: `docker-compose up --build`

# Developing
Developing with the platform is easy as well.

## APIs
The APIs are written in Java (Spring boot) and uses gradle as the build tool.  

first, cd into the services directory
`cd services`

To build the application:
`./gradlew clean build`

To run the application:
`./gradlew clean bootRun`

To create a new docker image:
`./gradlew build buildDocker`

For quick builds and skipping the tests, append `-x test` to the end of a gradle command:
`./gradlew build buildDocker -x test`

You will need to create the new docker image before you can see your changes when you run docker-compose.

## UI

### Load Testing UI
The load testing UI is in EXTJS.  This has its benefits as its all code an no actual UI design.  It was a good fit for building this reporting system without much UI effort and I'm missing the part of the brain that has style :-)  So to not make this look like a bad reporting site from 1998, EXTJS worked very well.

Getting starting with EXTJS.

You will need to install their Sencha CMD which can be found on their website.  This is basically their CLI that creates 

[https://www.sencha.com/products/extjs/cmd-download/](https://www.sencha.com/products/extjs/cmd-download/)

This is tested working on sencha cmd version 5.1.3.x

Next you will need to run the file `opp-ui/init.sh`.  This will extract EXTJS for you.

From there, you can go to this folder `opp-ui/load/dev` to see the app code.

To build the app run the build.sh file in that directory.  If for some reason its not working (very likely with EXTJS as it can be a pain) try the `opp-ui/script/fixExtProject.sh` script I created.  It will essentially rebuild a new project from scratch and copy the important files over. 

## Generating Test Data

OPP comes with a data generation API.  

To quickly get started playing with the UI, you can use our data generator API to quickly get up and running with test data.  Its also incredibly helpful for writing integration tests.

You can use swagger (http://opp-svc.roving.com/swagger-ui.html) or use cURL

	curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{
	  "aggregateData": true,
	  "loadTestObjOverrides": {},
	  "maxRawDataPerLoadTest": 100,
	  "maxTransactionsPerLoadTest": 5,
	  "minRawDataPerLoadTest": 100,
	  "minTransactionsPerLoadTest": 5,
	  "numOfLoadTests": 5,
	  "testNameSuffix": "-generated"
	}' 'http://opp-svc.mydomain.com/loadsvc/v1/datagen'
