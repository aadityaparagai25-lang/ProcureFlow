# ProcureFlow — Procurement and Purchase Order Management System

A student-project implementation using Angular, Spring Boot, Spring Data JPA and MySQL.

## Included
- Supplier and Product CRUD
- Purchase requisition CRUD (one product per requisition in this version)
- Quotation capture and CRUD
- Purchase order CRUD and status updates
- Dashboard summary counts
- MySQL schema and sample data
- Postman collection

## Requirements
- Java 17+
- Maven 3.9+
- Node.js 20.11+ and npm
- Angular CLI 19 (`npm install -g @angular/cli`)
- MySQL 8+

## 1. Create the database
Run `database/procureflow.sql` in MySQL Workbench or the MySQL CLI.
It creates the `procureflow` database, tables and sample records.

## 2. Configure the backend
The default local configuration expects:
- MySQL host: `localhost:3306`
- Database: `procureflow`
- Username: `root`
- Password: supplied through environment variable `DB_PASSWORD`

macOS/Linux:
```bash
export DB_USERNAME=root
export DB_PASSWORD=your_mysql_password
```
Windows PowerShell:
```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
```

Run the API:
```bash
cd backend
mvn spring-boot:run
```
API base URL: `http://localhost:8080/api`

## 3. Run the Angular frontend
In another terminal:
```bash
cd frontend
npm install
npm start
```
Open `http://localhost:4200`.

## 4. Test with Postman
Import `postman/ProcureFlow.postman_collection.json`.
The collection uses `baseUrl = http://localhost:8080` and contains representative
GET, POST, PUT and DELETE requests. Run requests in an order that respects foreign keys.

## API summary
| Resource | Base path | Operations |
|---|---|---|
| Suppliers | `/api/suppliers` | GET all/by ID, POST, PUT, DELETE |
| Products | `/api/products` | GET all/by ID, POST, PUT, DELETE |
| Requisitions | `/api/requisitions` | GET all/by ID, POST, PUT, DELETE |
| Quotations | `/api/quotations` | GET all/by ID, POST, PUT, DELETE |
| Purchase orders | `/api/purchase-orders` | GET all/by ID, POST, PUT, DELETE |
| Dashboard | `/api/dashboard` | GET summary counts |

## Example JSON
Create supplier:
```json
{
  "supplierCode": "SUP-003",
  "name": "Northstar Components",
  "email": "sales@northstar.example",
  "phone": "9876543210",
  "address": "Bengaluru"
}
```

Create requisition:
```json
{
  "requisitionNumber": "REQ-003",
  "productId": 1,
  "quantity": 25,
  "requiredDate": "2026-12-20",
  "status": "PENDING",
  "notes": "Required for lab equipment"
}
```

Create quotation:
```json
{
  "quotationNumber": "QUO-003",
  "requisitionId": 1,
  "supplierId": 1,
  "quotedAmount": 12500.00,
  "validUntil": "2027-01-15",
  "status": "RECEIVED"
}
```

Create purchase order:
```json
{
  "poNumber": "PO-003",
  "requisitionId": 1,
  "quotationId": 1,
  "supplierId": 1,
  "orderDate": "2026-12-06",
  "expectedDeliveryDate": "2026-12-22",
  "totalAmount": 12500.00,
  "status": "OPEN"
}
```

## Notes and limitations
- This version uses one product per requisition to keep the five main entities specified
  in the project brief. A separate requisition-line table can be added for multi-item requests.
- Authentication, payment processing, inventory accounting and ERP integration are intentionally
  out of scope.
- The API uses validation and database foreign keys. Deleting records referenced by another
  record may be rejected by the database.
- Change local database credentials through environment variables. Never commit passwords,
  tokens, private keys or real personal data.
- Before submission, run the application locally, verify all endpoints, replace sample data
  if needed, and capture genuine screenshots from your running application.
