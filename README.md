# API Ecommerce

A RESTful API developed with **ASP.NET Core**, designed to manage an e-commerce system.

The project implements CRUD operations, JWT authentication and authorization, and data persistence using Entity Framework Core and SQL Server.

<p align="center">
  <img src="docs/images/swagger-overview.png"
       alt="API Ecommerce Swagger"
       width="850">
</p>

## Features

- Product and category management.
- User registration and login.
- JWT authentication.
- Role-based authorization.
- API versioning (v1 and v2).
- Data access with Entity Framework Core.
- SQL Server database running in a Docker container.
- API documentation with Swagger.

## Technologies

| Technology | Purpose |
|---|---|
| C# | Programming language |
| ASP.NET Core | API development |
| Entity Framework Core | ORM |
| SQL Server | Database |
| JWT | Authentication |
| Docker | Containerization |
| Swagger | API documentation |

## Getting Started

**Requirements:**
- .NET SDK compatible with the project.
- SQL Server 2022 (local or Docker).

Clone the repository:

```bash
git clone https://github.com/nicodev404/API-Ecommerce.git
```

Navigate to the project directory:

```bash
cd API-Ecommerce/ApiEcommerce
```

Restore dependencies:

```bash
dotnet restore
```

Configure your database connection string and JWT secret using local configuration. Do not commit credentials or secrets to the repository.

Apply Entity Framework Core migrations:

```bash
dotnet ef database update
```

Run the API:

```bash
dotnet run
```

## Documentation

The API includes interactive documentation through **Swagger UI**, with support for API versions v1 and v2.

## Author

**NicoDev**

[GitHub](https://github.com/nicodev404)
