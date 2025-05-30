# Environment Setup - libreerp-api

This document provides detailed instructions to set up your development environment for the **libreerp-api** project using **.NET 8**. It includes required tools, configuration steps, and how to run the API locally.

---

##  1. Prerequisites

Make sure the following software is installed on your machine:

###  .NET 8 SDK
- **Version:** .NET 8.0 (or later)
- **Download:** https://dotnet.microsoft.com/en-us/download/dotnet/8.0

###  SQL Server
- **Version:** SQL Server 2019 or later
- **Edition:** Developer or Express
- **Download:** https://www.microsoft.com/en-us/sql-server/sql-server-downloads

###  SQL Server Management Studio (SSMS)
- **Purpose:** GUI to manage your SQL Server
- **Download:** https://learn.microsoft.com/en-us/sql/ssms/download-ssms

###  Git
- **Download:** https://git-scm.com/downloads

### Visual Studio Code or Visual Studio 2022+
- **Extensions Recommended:**
  - C# for Visual Studio Code
  - REST Client (for testing endpoints)
  - SQL Server
  - GitHub Pull Requests and Issues

---

##  2. Clone the Repository

```bash
git clone https://github.com/Libre-ERP/libreerp-api.git
cd libreerp-api
```

Make sure you are on the `develop` branch:
```bash
git checkout develop
```

---

##  3. Database Setup

Before running the API, ensure the database is up and running.

1. Clone the [libreerp-database](https://github.com/Libre-ERP/libreerp-database) repository.
2. Follow the instructions in its `Environment-Setup.md` file.
3. Run the scripts in order:
   - `001_create_tables.sql`
   - `002_create_sp.sql`
   - `003_insert_initial_data.sql`

Confirm that the SQL Server instance is accessible and has the schema created.

---

##  4. Configuration

Open `appsettings.Development.json` and update the connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=LibreERP;User Id=sa;Password=YourStrongPassword;"
  },
  "Jwt": {
    "Key": "your_secret_key",
    "Issuer": "LibreERP",
    "Audience": "LibreERPUsers",
    "ExpireMinutes": 60
  }
}
```

---

##  5. Run the API

You can run the project from CLI or Visual Studio:

### Using CLI:

```bash
dotnet restore
dotnet build
dotnet run --project LibreERP.API
```

### Using Visual Studio:
1. Open `LibreERP.sln`
2. Set `LibreERP.API` as startup project
3. Press `F5` to run

The API should now be accessible at:
```
https://localhost:5001
http://localhost:5000
```

---

##  6. Test the API

- Use Postman or the built-in Swagger UI at:
  ```
  https://localhost:5001/swagger
  ```

- You can also use REST Client in VSCode with `.http` files for testing endpoints.

---

## Final Notes

- Always ensure your branch is up-to-date before development.
- Use the `.env.sample` as a reference for secrets or environment variables (if present).
- Contributions must follow the [Code Standards](./Code-Standards-API.md).

---

For any questions, contact:  
📧 brandon.zamora.salazar@outlook.com
