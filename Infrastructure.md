## Architecture
The In_Visible prototype was designed with the longevity and sustainability of the project in mind outlasting the development of the prototype. Therefore the technologies used were selected based on longevity, simplycity both in terms of progession and training and functionality. One of the goals of the prototype was to form the basis for future development and build a stable and powerful technological frame which can be extended on easily. 
The backend is build as a micro-service architecture conisting of three services currently. The service-dicovery with Spring Cloud's Eureka server forms the service registry for routing and load balancing. The web service (which is currently not yet active) is based on Spring Cloud's Web Gateway is the entrypoint for frontend-backend communication building a proxy recieving all requests, authorizing, authenticating and rerouting them. The database service holds the business logic and communication layer with the Mongo database via Spring Data.  

## Technology
This project was build with Spring Boot and additional components from the Spring world. 
For communication with the database Spring Data is included as well as Spring Security for Authorization via Tokens.
Spring Cloud's Eureka Server is included for automatic load balancing. And allthough not used yet Spring Cloud's Gateway is included and the architecture is designed with the inclusion of the Spring Gateway in mind. 
The project relies on the plugins Lombok and Jackson and uses Swagger for documentation of APIs.