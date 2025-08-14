#Service Discovery
Eureka Service Discovery Implementation
This project demonstrates a basic implementation of Netflix Eureka for service discovery in a microservices architecture using Spring Boot. It includes a Eureka Server and two client microservices (Service A and Service B) that register with the Eureka Server and communicate with each other.
Project Structure

eureka-server: The Eureka Service Registry.
service-a: A Spring Boot microservice that registers with the Eureka Server and exposes a REST endpoint.
service-b: Another Spring Boot microservice that registers with the Eureka Server and calls Service A's endpoint using the Eureka discovery client.

Prerequisites

Java 17 or later
Maven 3.6+
Spring Boot 3.x
Basic understanding of microservices and Spring Cloud

Setup Instructions
1. Clone the Repository
git clone https://github.com/MulatG/Spring-Service-Discovery.git
cd eureka-service-discovery

2. Run the Eureka Server

Navigate to the eureka-server directory:cd eureka-server


Build and run the application:mvn clean install
mvn spring-boot:run


The Eureka Server will start on http://localhost:8761. Open this URL in a browser to view the Eureka dashboard.

3. Run Service customer-service clone from https://github.com/MulatG/spring-customer-micro-service.git

Navigate to the customer-service directory:cd ../customer-service


Build and run the application:mvn clean install
mvn spring-boot:run


Customer Service will register with the Eureka Server and expose a REST endpoint at http://localhost:8081/hello.

4. Run Service inventory-service clone from https://github.com/MulatG/spring-inventory-service.git

Navigate to the inventory-service directory:cd ../inventory-service


Build and run the application:mvn clean install
mvn spring-boot:run


inventory-service will register with the Eureka Server and call Inventory Service's endpoint via Eureka discovery.

5. Verify the Setup

Open http://localhost:8761 to confirm that CUSTOMER SERVICE and Inventoery SERVICE are registered in the Eureka dashboard.
Test INVENTORY Service's endpoint by running:curl http://localhost:8082/call-customer-service

This should return a response from customer-service, such as "Hello from customer-service!".

Configuration Details

Eureka Server (eureka-server/src/main/resources/application.yml):
Configured to run on port 8761.
Disabled self-registration and registry fetching to act solely as a server.


Customer Service (customer-service/src/main/resources/application.yml):
Runs on port 8081.
Registers with the Eureka Server using the spring-cloud-starter-netflix-eureka-client dependency.
Exposes a /hello endpoint.


Inventory Service (inventory-service/src/main/resources/application.yml):
Runs on port 8082.
Registers with the Eureka Server and uses DiscoveryClient to call Service A's endpoint.



Dependencies

Eureka Server:
spring-cloud-starter-netflix-eureka-server


Customer Service and Inventory Service:
spring-cloud-starter-netflix-eureka-client
spring-boot-starter-web



Testing

Ensure all services are running.
Check the Eureka dashboard at http://localhost:8761 to verify service registration.
Use curl or a tool like Postman to test Service B's endpoint (http://localhost:8082/call-customer-service).

Notes

The Eureka Server should be started before the client services to ensure proper registration.
If the curl command fails initially, wait a minute for services to register with Eureka and try again.
For production, consider running multiple Eureka Server instances for high availability.

Resources

Spring Cloud Netflix Eureka Documentation
Netflix Eureka GitHub

License
This project is licensed under the MIT License.
