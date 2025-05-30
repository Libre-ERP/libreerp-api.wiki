# This postman workspace is no ready to used. Work in progress

# API Testing Guide - libreerp-api

This document outlines how to perform API testing using the official Postman workspace for **LibreERP**. All collaborators and testers must follow these guidelines to ensure consistent, secure, and structured testing.

---

## 🌐 Official Postman Workspace

We use the following public Postman workspace to manage and test API endpoints:

🔗 [LibreERP Postman Workspace](https://www.postman.com/lunar-shadow-935572/libre-erp/overview)

---

##  Testing Rules

To ensure quality and avoid conflicts, please follow these rules when working in the workspace:

###  General Guidelines

- **Do not modify shared collections or requests directly.**
- **Fork the collection to your personal workspace** before testing.
- Use the provided **`LibreERP Local`** or **`LibreERP Cloud`** environments.
- Avoid deleting or renaming existing folders or requests.
- Keep your forks updated with the main collection by pulling changes.

###  Testing Instructions

1. **Login** using `/api/user/login` and copy the returned JWT token.
2. Set the token as a variable in your environment:  
   `token = <your_jwt_token>`
3. Use the defined endpoints to:
   - Create users
   - Add and update products
   - Register sales and transactions
   - Retrieve reports
4. Log all bugs or issues in the GitHub repository under the `issues` tab.

---

##  Environment Variables

Make sure to configure the following variables:

| Variable     | Description                       |
|--------------|-----------------------------------|
| `base_url`   | API base URL (e.g. `http://localhost:5000`) |
| `token`      | JWT for authenticated endpoints   |

---

##  What Not To Do

-  Do not overwrite the official collection.
-  Do not expose sensitive data or passwords in shared requests.
-  Do not create requests outside the defined structure.

---

##  What To Do

-  Create and test your own copies of requests.
-  Propose improvements via GitHub pull requests or issues.
-  Report errors clearly and include screenshots or logs when needed.

---

For any questions or help with testing, please contact the workspace maintainer:  
📧 brandon.zamora.salazar@outlook.com
