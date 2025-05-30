# API Endpoints - libreerp-api

This document lists and describes the available API endpoints in **libreerp-api**, based on the stored procedures used in the backend SQL database.

---

##  Products

### `POST /api/product`
- **SP:** `SP_CREATE_PRODUCT`
- **Description:** Inserts a new product into the inventory.

### `PUT /api/product/{id}`
- **SP:** `SP_UPDATE_PRODUCT`
- **Description:** Updates the details of an existing product.

### `DELETE /api/product/{id}`
- **SP:** `SP_DEACTIVATE_PRODUCT`
- **Description:** Soft-deletes a product by marking it as inactive.

### `GET /api/product/active`
- **SP:** `SP_GET_ACTIVE_PRODUCTS`
- **Description:** Retrieves all active products for inventory management.

### `POST /api/product/{id}/increase-stock`
- **SP:** `SP_INCREASE_PRODUCT_STOCK`
- **Description:** Increases the available stock of a product.

---

##  Transactions 

### `POST /api/transaction`
- **SP:** `SP_CREATE_TRANSACTION`
- **Description:** Registers a manual income or expense transaction.

### `GET /api/transaction/summary?start=YYYY-MM-DD&end=YYYY-MM-DD`
- **SP:** `SP_GET_FINANCIAL_TOTAL_BY_DATE`
- **Description:** Calculates the financial summary within a date range.

---

##  Sales & Details

### `POST /api/sale`
- **SP:** `SP_CREATE_SALE`
- **Description:** Registers a new sale with its detail lines.

### `GET /api/sale?start=YYYY-MM-DD&end=YYYY-MM-DD`
- **SP:** `SP_GET_SALES_BY_DATE`
- **Description:** Retrieves sales data filtered by date.

### `GET /api/sale/{id}/details`
- **SP:** `SP_GET_SALE_DETAILS_BY_ID`
- **Description:** Gets the detailed line items of a specific sale.

### `GET /api/sale/total-by-date`
- **SP:** `SP_GET_SALES_TOTAL_BY_DATE`
- **Description:** Returns aggregated total sales grouped by day and month.

---

##  User & Settings

### `POST /api/user`
- **SP:** `SP_CREATE_USER`
- **Description:** Registers a new user in the system.

### `POST /api/user/login`
- **SP:** `SP_LOGIN_USER`
- **Description:** Authenticates a user and issues a JWT token.

### `PUT /api/user/profile`
- **SP:** `SP_UPDATE_USER`
- **Description:** Updates the current user's profile settings.

### `GET /api/user/timezones`
- **SP:** `SP_GET_TIME_ZONES`
- **Description:** Lists available time zones for user settings.

---

##  Notes

- All `POST`, `PUT`, and `DELETE` endpoints require authentication unless specified.
- All data should be sent and received in **JSON** format.
- Error handling follows a consistent structure with `ERROR_ID` and `ERROR_DESCRIPTION`.

For testing, use tools like **Postman**, **Swagger UI**, or `.http` files in **Visual Studio Code**.
