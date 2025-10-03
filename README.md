# E-Shop E-Commerce Database
Oracle Database schema for a complete e-commerce system designed for Kontakt Home, featuring product management, order processing, customer management, and comprehensive business intelligence capabilities.

## Table of Contents
- [Overview](#overview)
- [Database Schema](#database-schema)
- [Features](#features)
- [Installation](#installation)
- [Database Objects](#database-objects)
- [Sample Data](#sample-data)
- [Usage Examples](#usage-examples)
- [Business Intelligence Views](#business-intelligence-views)
- [Contributing](#contributing)
- [License](#license)

## Overview
This Oracle database system provides a complete e-commerce solution with:
- Customer and order management
- Product catalog with categories and suppliers
- Payment and shipment tracking
- Review and rating system
- Automated inventory management
- Audit logging capabilities

## Database Schema

### Core Tables
| Table | Description |
|-------|-------------|
| `CUSTOMERS` | Customer information and registration details |
| `PRODUCTS` | Product catalog with pricing and inventory |
| `CATEGORIES` | Hierarchical product categories |
| `SUPPLIERS` | Supplier/brand information |
| `ORDERS` | Customer orders and status tracking |
| `ORDER_ITEMS` | Individual items within orders |
| `PAYMENTS` | Payment transactions and methods |
| `SHIPMENTS` | Shipping information and tracking |
| `REVIEWS` | Product reviews and ratings |
| `CUSTOMER_AUDIT_LOG` | Audit trail for customer data changes |

### Entity Relationship Diagram

```
CUSTOMERS ──┬── ORDERS ──┬── ORDER_ITEMS ── PRODUCTS ──┬── CATEGORIES
            │            │                              │
            │            ├── PAYMENTS                   └── SUPPLIERS
            │            │
            │            └── SHIPMENTS
            │
            └── REVIEWS ── PRODUCTS
```

## Features

### 1. Automated ID Management
- Sequences for auto-incrementing primary keys
- BEFORE INSERT triggers for seamless ID generation

### 2. Business Logic Enforcement
- Stock quantity validation
- Automatic inventory updates on order placement
- Prevention of negative stock
- Computed subtotals in order items

### 3. Audit Trail
- Automatic logging of email changes
- Timestamp tracking for all transactions

### 4. Data Integrity
- Foreign key constraints
- Check constraints for valid data ranges
- Unique constraints on critical fields

### 5. Performance Optimization
- Strategic indexes on frequently queried columns
- Materialized view for sales summaries

## Installation

### Prerequisites
- Oracle Database 12c or higher
- SQL*Plus or any Oracle client tool
- Appropriate database privileges (CREATE TABLE, CREATE SEQUENCE, etc.)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/gunelnaghiyeva/E-SHOP.git
   ```

2. **Connect to Oracle Database**
   ```bash
   sqlplus username/password@database
   ```

3. **Execute the schema script**
   ```sql
   @ORCL.sql
   ```

4. **Verify installation**
   ```sql
   SELECT table_name FROM user_tables;
   SELECT sequence_name FROM user_sequences;
   SELECT trigger_name FROM user_triggers;
   ```

## Database Objects

### Sequences (10)
- `CUSTOMER_SEQ`, `PRODUCT_SEQ`, `CATEGORY_SEQ`, `SUPPLIER_SEQ`
- `ORDER_SEQ`, `ORDER_ITEM_SEQ`, `PAYMENT_SEQ`, `SHIPMENT_SEQ`
- `REVIEW_SEQ`, `AUDIT_SEQ`

### Triggers (13)
- **Auto-increment triggers** (10): Automatic ID generation for all tables
- **Business logic triggers** (3):
  - `TRG_UPDATE_STOCK`: Manages inventory on order placement
  - `TRG_AUDIT_CUSTOMER`: Logs customer email changes
  - `TRG_PREVENT_NEGATIVE_STOCK`: Validates stock quantities

### Views (4)
- `VW_PRODUCT_DETAILS`: Product information with category names
- `VW_ORDER_SUMMARY`: Order summaries with customer information
- `VW_PRODUCT_REVIEWS`: Aggregated product ratings
- `VW_LOW_STOCK_PRODUCTS`: Products requiring restocking

### Stored Procedures (4)
- `PROC_PLACE_ORDER`: Complete order placement workflow
- `PROC_PROCESS_PAYMENT`: Payment processing
- `PROC_UPDATE_STOCK`: Manual inventory adjustments
- `PROC_GENERATE_REPORT`: Sales report generation

### Functions (1)
- `FUNC_CALCULATE_DISCOUNT`: Promotional discount calculator

### Packages (2)
- `PKG_ECOM_UTILS`: E-commerce utility procedures
- `PKG_INVENTORY_MGMT`: Inventory management operations

## Sample Data

The database includes comprehensive sample data:
- **50 Customers** across Azerbaijan cities
- **15 Suppliers** (Apple, Samsung, Xiaomi, LG, Bosch, etc.)
- **40 Products** (Refrigerators, Washing Machines, TVs, Smartphones)
- **100 Orders** with various statuses
- **200+ Order Items**
- **100 Payments** with different methods
- **100 Shipments** with tracking information
- **100 Product Reviews**

## Usage Examples

### Insert a New Customer
```sql
INSERT INTO CUSTOMERS (FIRST_NAME, LAST_NAME, EMAIL, PHONE, CITY, COUNTRY, STATUS)
VALUES ('Ali', 'Mammadov', 'ali.m@example.com', '994501234567', 'Baku', 'Azerbaijan', 'ACTIVE');
```

### Check Low Stock Products
```sql
SELECT * FROM VW_LOW_STOCK_PRODUCTS;
```

### Get Order Summary
```sql
SELECT * FROM VW_ORDER_SUMMARY WHERE STATUS = 'PENDING';
```

### Update Product Stock
```sql
BEGIN
    PROC_UPDATE_STOCK(p_product_id => 1, p_quantity => 50);
END;
/
```

### Calculate Discount
```sql
SELECT FUNC_CALCULATE_DISCOUNT(1000, 'DISCOUNT10') AS discount FROM DUAL;
```

### View Product Reviews
```sql
SELECT * FROM VW_PRODUCT_REVIEWS WHERE AVG_RATING >= 4;
```

## Business Intelligence Views

### Sales Analysis
```sql
-- Daily sales summary
SELECT * FROM MV_SALES_SUMMARY ORDER BY SALE_DATE DESC;

-- Top selling products
SELECT p.NAME, COUNT(oi.ORDER_ITEM_ID) as order_count
FROM PRODUCTS p
JOIN ORDER_ITEMS oi ON p.PRODUCT_ID = oi.PRODUCT_ID
GROUP BY p.NAME
ORDER BY order_count DESC
FETCH FIRST 10 ROWS ONLY;
```

### Customer Analytics
```sql
-- Top customers by spending
SELECT c.FIRST_NAME || ' ' || c.LAST_NAME as customer_name,
       SUM(o.TOTAL_AMOUNT) as total_spent
FROM CUSTOMERS c
JOIN ORDERS o ON c.CUSTOMER_ID = o.CUSTOMER_ID
GROUP BY c.FIRST_NAME, c.LAST_NAME
ORDER BY total_spent DESC
FETCH FIRST 10 ROWS ONLY;
```

### Inventory Management
```sql
-- Products needing restock
SELECT NAME, STOCK_QUANTITY 
FROM PRODUCTS 
WHERE STOCK_QUANTITY < 10
ORDER BY STOCK_QUANTITY;
```

## Security Features

- Referential integrity through foreign keys
- Data validation through check constraints
- Audit logging for sensitive data changes
- Transaction management with COMMIT/ROLLBACK

## Maintenance

### Refresh Materialized View
```sql
BEGIN
    DBMS_MVIEW.REFRESH('MV_SALES_SUMMARY', 'C');
END;
/
```

### Check Database Statistics
```sql
SELECT table_name, num_rows 
FROM user_tables 
ORDER BY table_name;
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Authors

- Database designed for Kontakt Home E-Commerce Platform
- Generated and documented by the development team

## Contact

For questions or support, please open an issue in the GitHub repository.

---

**Note**: This database schema is designed for Oracle Database. Ensure you have proper licensing and permissions before deploying to production environments.
