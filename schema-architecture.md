Section 1: Architecture summary

This Spring Boot application uses a hybrid architecture that combines MVC and RESTful components. 
Thymeleaf templates generate the Admin and Doctor dashboards, providing server‑side rendered views, 
while the remaining modules are exposed exclusively through REST APIs for client-side consumption. 
The system integrates two databases: MySQL for structured data such as patients, doctors, appointments, 
and admin records, and MongoDB for managing prescription documents. All controllers rely on a centralized 
service layer, which encapsulates business logic and delegates data operations to the appropriate repository 
interfaces. MySQL operations are implemented using JPA entities, whereas MongoDB interactions use dedicated 
document models.

Section 2: Numbered flow of data and control

1. The user initiates an action by accessing either a Thymeleaf‑rendered page (Admin or Doctor dashboard) or a client that consumes REST endpoints (e.g., patient, appointment, or prescription modules).
2.The request is routed to the appropriate controller—either an MVC controller for Thymeleaf views or a REST controller for API‑based interactions.
3.The controller forwards the request to the service layer, which contains the business logic and orchestrates the required operations.
4.The service layer determines the data source and delegates the operation to the correct repository:
  - JPA repositories for MySQL data (patients, doctors, appointments, admins).
  - MongoDB repositories for prescription document data.
5.The repository interacts with the database, performing the required query, update, insertion, or deletion on either MySQL or MongoDB based on the entity/model type.
6.The database returns the result to the repository, which then passes it back up to the service layer for processing, validation, or transformation.
7.The service layer returns the final result to the controller, which responds by either:
  - Rendering a Thymeleaf HTML page (for MVC modules), or
  - Sending a JSON response through a REST API (for all other modules).
