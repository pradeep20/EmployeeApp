# Employee Management CRUD API (.NET + JWT)

A RESTful Web API built with **.NET** for managing employee records, secured using **JSON Web Token (JWT)** authentication and authorization.

## 🚀 Features

* **Employee CRUD Operations:** Create, read, update, and delete employee records.
* **JWT Authentication:** Secure login endpoint generating signed JWT tokens.
* **Role-Based Authorization:** Protected endpoints restricting access based on user roles/claims.
* **Entity Framework Core:** Database interactions using Code-First migrations and LINQ.
* **Swagger / OpenAPI:** Interactive API documentation with built-in Bearer token support.
* **Data Validation & Error Handling:** Request model validation using Data Annotations and centralized exception handling.

## 🛠️ Tech Stack

* **Framework:** .NET 8 (ASP.NET Core Web API)
* **ORM:** Entity Framework Core
* **Database:** SQL Server (or SQLite / PostgreSQL)
* **Authentication:** Microsoft.AspNetCore.Authentication.JwtBearer
* **Documentation:** Swashbuckle (Swagger UI)
