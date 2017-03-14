# OPP (Open Performance Platform)
Open Performance Platform - Trending and performance analysis for both server-side and client-side testing

[Deploying](#generating-test-data)

# Deploying
Deploying the platform with docker is very easy.

`docker-compose up -d`

_TIP: remember to create your docker API image before running this.  See APIs below_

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
