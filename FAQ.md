#  Frequently Asked Questions (FAQ) - libreerp-api

This document answers the most common questions related to the development, usage, and contribution to the **libreerp-api** project.

---

###  Q: How does authentication work in the API?

The API uses **JWT (JSON Web Tokens)** for authentication. Users must log in via `/api/user/login` to obtain a token, which should then be sent in the `Authorization` header as:
```
Bearer <your_token>
```

---

###  Q: How can I test the API?

You can use the [Postman workspace](https://www.postman.com/lunar-shadow-935572/libre-erp/overview) to test all endpoints. Fork the official collection and use the environment `LibreERP Local` to configure:
- `base_url`
- `token`

---

###  Q: What technology stack is used?

- **Backend:** ASP.NET Core 8 (C#)
- **Database:** SQL Server (hosted on Azure SQL)
- **Frontend:** React
- **Mobile:** Kotlin (Android)

---

###  Q: What is the expected format for API requests and responses?

All data must be exchanged using **JSON**. Standardized error responses include:
```json
{
  "errorId": 1,
  "errorDescription": "USER_NOT_FOUND"
}
```

---

###  Q: How do I configure the project locally?

Follow the instructions in the [Installation Guide](./Installation-API.md). Make sure to:
- Set up SQL Server
- Run the scripts from the libreerp-database project
- Configure `appsettings.Development.json` with your connection string

---

###  Q: How is the database accessed?

The API uses **ADO.NET** to access the SQL Server database and relies on stored procedures for all database operations.

---

###  Q: Can I contribute to this project?

Absolutely! Follow the [Code Standards](./Code-Standards-API.md) and [How-to-Contribute](./How-to-Contribute.md) guides. You’re encouraged to create issues, submit PRs, and suggest improvements.

---

###  Q: I encountered an error with `ERROR_SQL`. What should I do?

`ERROR_SQL` indicates an internal exception was caught in a `TRY...CATCH` block. Check the API logs and the input data to identify what may have caused the error. You can also raise an issue on GitHub with steps to reproduce it.

---

###  Q: Who can I contact for support?

For support or collaboration inquiries, contact:  
📧 brandon.zamora.salazar@outlook.com

---

For more details, visit the [Wiki Home](./Home.md).
