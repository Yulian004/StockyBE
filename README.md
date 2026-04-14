#  StockyBE - Backend

StockyBE is the backend service of a warehouse management system designed to manage products, users, and internal communication through a secure, role-based architecture.

---

##  Overview

StockyBE is built with **Spring Boot** and provides a set of REST APIs to support a warehouse management web application.

The system includes:

*  Authentication & authorization
*  Role-based access control
*  Product management
*  Section-based inventory organization
*  Internal messaging system (Intercom)
*  Database persistence with MySQL

---

##  Full Application Usage

This backend is part of a **fullstack web application** and is designed to work together with a frontend.

###  Running the full application locally

1. Start the backend (this project)
2. Start the frontend application
3. Open the frontend in your browser

The frontend communicates with the backend through REST APIs.

---

###  Notes

* The backend must be running before using the frontend
* Authentication is handled via **HTTP cookies**
* If frontend and backend run on different ports, **CORS configuration may be required**

---

##  User Roles

The system supports three roles with different permissions:

###  Standard User

* View products
* Filter/search items
* Adjust product quantities (limited operations)

###  Superuser

* Full product management (create, update, delete)
* Access warehouse operations (transfers, logs)
* View and filter system operations

###  Admin

* Full system control
* User management (create, update, delete users)

---

##  Intercom System

All users can communicate through an internal messaging system:

* Send messages
* View received/sent messages
* Archive messages
* Move messages to trash and restore them

---

##  Tech Stack

* Java 21
* Spring Boot
* Spring Security
* Spring Data JPA
* MySQL
* Maven
* Lombok

---

##  Project Structure

```
src/
 └── main/
     └── java/com/generation/stockybackend/
         ├── controllers/
         ├── services/
         ├── repositories/
         ├── model/
         │    ├── entities/
         │    └── dtos/
         ├── security/
         ├── exceptions/
         └── enums/
```

---

##  Requirements

Before running the project, make sure you have:

* Java 21 installed
* Maven installed
* MySQL running locally

---

##  Database Configuration

Create the database:

```sql
CREATE DATABASE auth;
```

Configure your credentials in:

```
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/auth
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
```

 The application **will NOT start without a running database**.

---

##  Running the Application

Build the project:

```bash
mvn clean install
```

Run the application:

```bash
mvn spring-boot:run
```

Or directly from your IDE by running:

```
StockyBackEndApplication.java
```

---

##  Authentication & Security

The application uses **Spring Security with a custom authentication filter**.

###  Login Flow

1. User sends credentials to:

```
POST /api/login
```

2. The backend:

* Validates credentials
* Generates a token
* Stores it in an **HTTP cookie**

3. The cookie is automatically included in future requests

---

###  Authentication Mechanism

* A custom filter (`UserFilter`) intercepts incoming requests
* Extracts the token from cookies
* Retrieves the user from the database
* Sets authentication in the Spring Security context

---

###  Authorization Rules

| Endpoint                              | Access            |
| ------------------------------------- | ----------------- |
| `/api/login`                          | Public            |
| `/api/messages`                       | All roles         |
| `/api/admin/**`                       | Admin only        |
| `/api/superuser/**`                   | Admin + Superuser |
| `/api/register`                       | Admin only        |
| `/api/add`, `/api/sub`, `/api/adjust` | Standard user     |
| Other POST/DELETE                     | Admin/Superuser   |

---

##  API Overview

###  Authentication

* `POST /api/login`
* `GET /api/userinformation`

###  Products (User)

* `GET /api/products`
* `POST /api/add`
* `POST /api/sub`
* `POST /api/adjust`

### Superuser

* `POST /api/superuser/create`
* `PUT /api/superuser/update/{id}`
* `DELETE /api/superuser/delete`
* `POST /api/superuser/transfer`
* `GET /api/superuser/alloperations`

###  Admin

* `GET /api/admin/userlist`
* `POST /api/admin/create`
* `PUT /api/admin/modify`
* `DELETE /api/admin/{email}`

###  Intercom

* `POST /api/messages`
* `GET /api/messages/received/{email}`
* `GET /api/messages/sent/{email}`
* `GET /api/messages/archived/{email}`
* `GET /api/messages/trash/{email}`
* `POST /api/messages/{id}/archive`
* `POST /api/messages/{id}/delete`
* `POST /api/messages/{id}/restore`
* `POST /api/messages/{id}/unarchive`

---

##  Testing

Run tests:

```bash
mvn test
```

 Important:

* Tests may fail if MySQL is not running
* No in-memory database (H2) is configured
* For proper testing, consider:

  * Adding a test database
  * Or configuring an in-memory DB

---

##  Known Limitations

* Requires manual database setup
* No Swagger/OpenAPI documentation
* No Docker support
* Testing environment not isolated

---

##  Future Improvements

* Add Swagger for API documentation
* Introduce Docker support
* Add H2 for testing
* Improve logging and monitoring
* Full frontend integration documentation

---

##  Author

Yulian

