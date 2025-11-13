# Adani PoC - .NET 8 Web API

Complete .NET 8 Web API project with Entity Framework Core, JWT Authentication, and SQL Server support.

## Features
- User registration and management
- JWT-based authentication with role support
- Admin user approval workflow
- Role-based authorization (Admin/User)
- Entity Framework Core with SQL Server
- Swagger API documentation
- Comprehensive error handling and logging

## Quick Start
1. Navigate to backend/AdaniPoCApi
2. Run `dotnet restore`
3. Update connection string in appsettings.json
4. Run `dotnet ef migrations add InitialCreate`
5. Run `dotnet ef database update`
6. Run `dotnet run`

## Default Users
- Admin (Identity): admin@adanipoc.com / Admin123!
- Admin (Custom): user.admin@adanipoc.com / Admin123!

## API Documentation
Access Swagger UI at: https://localhost:7000/swagger
