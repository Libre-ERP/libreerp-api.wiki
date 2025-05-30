#  Application Architecture (Logical Layer)

This document outlines the logical layers of the **LibreERP** system and how the components are structured within the application stack.



##  Presentation (Frontend)

- **Web Application**: Developed using **React**.
- **Mobile Application**: Built with **Kotlin** for **Android**.
- Responsible for:
  - User interaction
  - Interface rendering
  - Sending requests to the backend API


##  Services / API Layer

- Developed using **ASP.NET Core**.
- RESTful APIs hosted on **Azure App Service**.
- Responsibilities:
  - Expose endpoints to the frontend and other consumers
  - Handle HTTP requests and route them to appropriate services



##  Business Logic

- Implemented within the **ASP.NET Core services layer**.
- Encapsulates:
  - Core business rules
  - Workflow orchestration
  - Input validation and consistency enforcement



##  Data Access

- Built using **ADO.NET**.
- Directly interacts with the database.
- Responsibilities:
  - Execute queries and stored procedures
  - Perform CRUD operations
  - Handle connection and transaction management



##  Persistence Layer

- Utilizes **SQL Server Database** hosted on **Azure SQL Cloud**.
- Stores all relevant ERP data, including:
  - User accounts
  - Products and sales
  - Transactions and logs
  - Configuration data

## Layer Diagram

![image](https://github.com/user-attachments/assets/425c559e-1824-46f8-90a5-4948c44fd35c)

---

Each layer is modular and well-separated, supporting scalability, maintainability, and testability of the overall system.
