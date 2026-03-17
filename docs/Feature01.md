# ID 1
<hr>

## Title
*As a user, I want the application to be set up with ASP.NET Core MVC so that I have a functional and testable environment for development.*

## Description
This is the foundational setup for the project. We are establishing the technical stack using the ASP.NET Core MVC framework to handle our web logic and Entity Framework Core with SQLite for data persistence. To ensure code quality from the start, a separate unit testing project is being integrated into the solution.

### Details:

1. **Framework Setup**: Initialize the solution using the ASP.NET Core MVC template 

2. **Dependency Management**: Install necessary NuGet packages:
* Microsoft.EntityFrameworkCore
* Microsoft.EntityFrameworkCore.Sqlite
* Microsoft.EntityFrameworkCore.Design

3. **Testing Architecture**: Create a sibling project (e.g., using NUnit or xUnit) within the same solution and add a project reference to the main web application.

## Implementation Details:

1. **Repository Pattern & Dependency Injection**:

    * Instead of calling the DbContext directly within Controllers, implement a Repository pattern to abstract data access. Register these repositories in the Program.cs container using builder.Services.AddScoped.
    * Goal: This ensures the application is modular and allows the AI or developers to swap out the data layer or mock it easily during testing.

2. **EF Core SQLite Configuration**:

    * Configure the connection string in appsettings.json and initialize the DbContext within the application startup. Use "Snake Case" or "Pascal Case" naming conventions for SQLite tables to ensure cross-platform compatibility.
    * Goal: Establish a stable, file-based database that requires zero external server setup for the development team.

3. **NUnit Test Project Integration**:

    * Set up a sibling project named SteamCurator.Tests and add a project reference to the main web app. Include a BaseTest class that can initialize an in-memory SQLite database for integration tests.
    * Goal: Allow for (TDD) where every new feature, like the Steam API sync, can be verified automatically before being merged.

## Acceptance Criteria
1. Application framework is set up and builds successfully without errors.
2. NuGet packages for Entity Framework Core and EF Core SQLite are installed.
3. A separate test project is built and successfully linked to the main application.
4. The SQLite database file is successfully initialized via EF Migrations.

## Effort Points
3

## Owner


## Git Feature Branch
`feat-sprint0-setup-ID-1`

## Tasks
1. Scaffold a new ASP.NET Core MVC Project.
2. Install required NuGet packages for EF Core and SQLite.
3. Create a secondary Test Project and link it to the main project.
4. Configure the Program.cs or Startup.cs to handle the SQLite connection string.