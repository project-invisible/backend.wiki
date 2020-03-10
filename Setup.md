## StartUp
For executing the Spring Boot commands navigate to the mikro-service directory you want to interact with.
The most important Spring Boot commands are:

* `mvn clean install` 
  - deletes everything installed and cleanly installs all dependencies again (also runs tests)
* `mvn package` 
  - build the executable .jar for the service (also runs tests)
* `mvn spring-boot:run`
  - runs the application as a service inside the command line

## Tests
If you want to run just the tests:

* `mvn test`

## Deployment
After a succesfully merged Pull Request on the master Travis automatically starts a new deployment and restarts the docker-compose.