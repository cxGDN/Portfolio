# E-commerce Food Store

A full-stack e-commerce project for a food store. Customers can browse products, manage their cart, and place and track orders. Administrators can manage products, categories, orders, and inventory.

## Project Context

The project began as a three-person team project for a Software Engineering course at Mahidol University in 2025. I developed the backend, designed the PostgreSQL database, and configured Kubernetes deployment. My teammates developed the React frontend and led testing for the original project.

In 2026, I independently refactored the backend with a focus on separating API, service, and persistence logic, improving JWT authentication and request validation, and centralizing exception handling.

## Project Structure

| Folder | Contents |
| --- | --- |
| [Frontend](Frontend/) | React and Vite storefront and admin interface |
| [Backend](Backend/) | REST API built with Java 17, Spring Boot, Spring Data JPA, PostgreSQL, and Maven |
| [Deployment](Deployment/) | Kubernetes manifests from the team project |

## Run Locally

Use a local PostgreSQL installation for this portfolio version. Docker, Docker Compose, and Kubernetes are outside the current supported setup.

1. Create a local PostgreSQL database and run [init.sql](Backend/src/main/resources/persistence/init.sql) to create the schema and load seed data.
2. Set the local database connection in [application.properties](Backend/src/main/resources/application.properties). Set the `SPRING_DATASOURCE_PASSWORD` environment variable to your local database password and `JWT_SECRET` to a randomly generated signing secret of at least 32 bytes. Then start the backend from `Backend/` with `./mvnw spring-boot:run` on macOS or Linux, or `.\mvnw.cmd spring-boot:run` on Windows.
3. From `Frontend/`, run `npm ci` and then `npm run dev`. Open the URL printed by Vite.

Use `GET http://localhost:8080/home/` to check that the API is responding.

## Project Status

The core storefront and admin workflows are implemented. The backend includes JWT authentication with separate customer and admin access, a PostgreSQL schema, and centralized error handling. Backend tests are included, and test coverage and API documentation are still being expanded.

## Contact

Pattaraporn Tonsomboon · ceekay662005@gmail.com · [GitHub](https://github.com/lookchub)
