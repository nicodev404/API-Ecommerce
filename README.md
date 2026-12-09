# E-commerce API

<p align="center">
  <img src="https://img.shields.io/badge/C%23-8B5CF6?style=flat-square&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/.NET_10-8B5CF6?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-8B5CF6?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Entity_Framework_Core-8B5CF6?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-8B5CF6?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-8B5CF6?style=flat-square&logo=docker&logoColor=white" />
</p>

A RESTful API developed with **C# and ASP.NET Core (.NET 10)** for an e-commerce system. It provides product and category management, JWT authentication, role-based authorization, and data persistence using Entity Framework Core and SQL Server.

<p align="center">
  <img src="docs/images/swagger-overview.png" alt="API Ecommerce - Swagger UI" width="850" />
</p>

---

## Features

- Product and category management (CRUD operations).
- User registration and login.
- JWT authentication.
- Role-based authorization.
- API versioning (v1 and v2).
- Data access using Entity Framework Core.
- SQL Server database running in Docker.
- Interactive API documentation with Swagger UI.

## Technologies

| Technology | Purpose |
|---|---|
| C# | Programming language |
| ASP.NET Core | API development |
| .NET 10 | Development platform |
| Entity Framework Core | ORM |
| SQL Server | Database |
| JWT | Authentication |
| Docker | Containerization |
| Swagger | API documentation |

## Getting Started

### Requirements

- .NET 10 SDK.
- Docker Desktop.
- SQL Server 2022.

### Installation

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

Configure the database connection string and JWT secret using local configuration. Do not commit credentials or secrets to the repository.

Apply database migrations:

```bash
dotnet ef database update
```

Run the API:

```bash
