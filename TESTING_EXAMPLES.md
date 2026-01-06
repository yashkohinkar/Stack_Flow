# StockFlow - Testing & Examples

## curl Commands for Testing

### 1. HEALTH CHECK

```bash
# Test if server is running
curl -X GET http://localhost:5000/health

# Response:
# {
#     "status": "healthy",
#     "timestamp": "2026-01-06T15:00:00.123456",
#     "database": "connected"
# }
```

---

## PART 1: CREATE PRODUCT ENDPOINT

### Example 1: Successful Product Creation

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Premium Widget",
    "sku": "WIDGET-PREMIUM-001",
    "price": "99.99",
    "warehouse_id": 1,
    "initial_quantity": 50,
    "description": "Our premium widget with advanced features",
    "product_type_id": 1
  }'

# Response (201 Created):
# {
#     "message": "Product created successfully",
#     "product_id": 3,
#     "sku": "WIDGET-PREMIUM-001",
#     "warehouse_id": 1
# }
```

---

### Example 2: Duplicate SKU Error

```bash
# Try to create product with existing SKU
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Another Widget",
    "sku": "WID-001",
    "price": "29.99",
    "warehouse_id": 1,
    "initial_quantity": 100
  }'

# Response (409 Conflict):
# {
#     "error": "SKU 'WID-001' already exists"
# }
```

---

### Example 3: Validation Error - Missing Required Field

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Test Widget",
    "sku": "TEST-001"
  }'

# Response (400 Bad Request):
# {
#     "errors": [
#         "Missing required field: price",
#         "Missing required field: warehouse_id",
#         "Missing required field: initial_quantity"
#     ]
# }
```

---

### Example 4: Validation Error - Invalid Price

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Test Widget",
    "sku": "TEST-002",
    "price": "-10.00",
    "warehouse_id": 1,
    "initial_quantity": 100
  }'

# Response (400 Bad Request):
# {
#     "errors": [
#         "Price must be greater than 0"
#     ]
# }
```

---

### Example 5: Validation Error - Warehouse Not Found

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Test Widget",
    "sku": "TEST-003",
    "price": "49.99",
    "warehouse_id": 999,
    "initial_quantity": 100
  }'

# Response (400 Bad Request):
# {
#     "errors": [
#         "Warehouse 999 does not exist"
#     ]
# }
```

---

### Example 6: Validation Error - Invalid Data Type

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Test Widget",
    "sku": "TEST-004",
    "price": "not_a_number",
    "warehouse_id": 1,
    "initial_quantity": 100
  }'

# Response (400 Bad Request):
# {
#     "errors": [
#         "Price must be a valid decimal number"
#     ]
# }
```

---

### Example 7: Validation Error - Negative Quantity

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Test Widget",
    "sku": "TEST-005",
    "price": "49.99",
    "warehouse_id": 1,
    "initial_quantity": -50
  }'

# Response (400 Bad Request):
# {
#     "errors": [
#         "Initial quantity cannot be negative"
#     ]
# }
```

---

### Example 8: Optional Field - Description

```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "Simple Widget",
    "sku": "SIMPLE-001",
    "price": "29.99",
    "warehouse_id": 1,
    "initial_quantity": 75,
    "description": "A simple widget for basic needs"
  }'

# Response (201 Created):
# {
#     "message": "Product created successfully",
#     "product_id": 4,
#     "sku": "SIMPLE-001",
#     "warehouse_id": 1
# }
```

---

## PART 3: LOW-STOCK ALERTS ENDPOINT

### Example 1: Get All Alerts

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock" \
  -H "Content-Type: application/json"

# Response (200 OK):
# {
#     "alerts": [
#         {
#             "product_id": 2,
#             "product_name": "Widget B",
#             "sku": "WID-002",
#             "warehouse_id": 1,
#             "warehouse_name": "Main Warehouse",
#             "current_stock": 5,
#             "threshold": 50,
#             "days_until_stockout": 2,
#             "daily_sales_velocity": 1.5,
#             "supplier": {
#                 "id": 1,
#                 "name": "Supplier Corp",
#                 "contact_email": "orders@supplier.com",
#                 "lead_time_days": 3
#             }
#         }
#     ],
#     "total_alerts": 1,
#     "generated_at": "2026-01-06T15:00:00Z",
#     "metadata": {
#         "company_id": 1,
#         "days_lookback": 30,
#         "include_zero_sales": false
#     }
# }
```

---

### Example 2: Filter by Warehouse

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?warehouse_id=1" \
  -H "Content-Type: application/json"

# Only returns alerts for warehouse_id=1
```

---

### Example 3: Include Products with No Sales

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?include_zero_sales=true" \
  -H "Content-Type: application/json"

# Returns alerts even for products with no recent sales
# (uses conservative estimate of 0.5 units/day)
```

---

### Example 4: Custom Days Lookback

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?days_lookback=60" \
  -H "Content-Type: application/json"

# Analyzes sales from past 60 days instead of default 30
```

---

### Example 5: Combined Parameters

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?warehouse_id=1&days_lookback=45&include_zero_sales=true" \
  -H "Content-Type: application/json"

# Warehouse 1, analyze 45 days, include zero-sales products
```

---

### Example 6: Company Not Found

```bash
curl -X GET "http://localhost:5000/api/companies/999/alerts/low-stock" \
  -H "Content-Type: application/json"

# Response (404 Not Found):
# {
#     "error": "Company not found"
# }
```

---

### Example 7: Invalid Warehouse ID

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?warehouse_id=999" \
  -H "Content-Type: application/json"

# Response (404 Not Found):
# {
#     "error": "Warehouse 999 not found for this company"
# }
```

---

### Example 8: Invalid Days Lookback

```bash
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock?days_lookback=400" \
  -H "Content-Type: application/json"

# Response (400 Bad Request):
# {
#     "error": "days_lookback must be between 1 and 365"
# }
```

---

## Python Testing Script

```python
import requests
import json
from datetime import datetime

BASE_URL = "http://localhost:5000"

def test_create_product():
    """Test product creation endpoint"""
    product = {
        "company_id": 1,
        "name": "Test Product",
        "sku": f"TEST-{datetime.now().timestamp()}",
        "price": "99.99",
        "warehouse_id": 1,
        "initial_quantity": 100,
        "description": "Test product for QA"
    }
    
    response = requests.post(
        f"{BASE_URL}/api/products",
        json=product,
        headers={"Content-Type": "application/json"}
    )
    
    print(f"Status: {response.status_code}")
    print(f"Response: {json.dumps(response.json(), indent=2)}")
    
    if response.status_code == 201:
        return response.json()['product_id']
    return None


def test_low_stock_alerts():
    """Test low-stock alerts endpoint"""
    params = {
        "warehouse_id": 1,
        "days_lookback": 30,
        "include_zero_sales": "true"
    }
    
    response = requests.get(
        f"{BASE_URL}/api/companies/1/alerts/low-stock",
        params=params,
        headers={"Content-Type": "application/json"}
    )
    
    print(f"Status: {response.status_code}")
    print(f"Response: {json.dumps(response.json(), indent=2)}")


def test_duplicate_sku():
    """Test SKU uniqueness constraint"""
    product = {
        "company_id": 1,
        "name": "Duplicate Test",
        "sku": "WID-001",  # This should already exist
        "price": "29.99",
        "warehouse_id": 1,
        "initial_quantity": 50
    }
    
    response = requests.post(
        f"{BASE_URL}/api/products",
        json=product,
        headers={"Content-Type": "application/json"}
    )
    
    print(f"Status: {response.status_code}")
    assert response.status_code == 409, "Expected 409 Conflict"
    print(f"Response: {json.dumps(response.json(), indent=2)}")


def test_validation_errors():
    """Test validation error handling"""
    invalid_products = [
        {
            "name": "No SKU",
            "company_id": 1,
            "sku": "VAL-001",
            "warehouse_id": 1,
            # Missing price
        },
        {
            "company_id": 1,
            "name": "Negative Price",
            "sku": "VAL-002",
            "price": "-10.00",
            "warehouse_id": 1,
            "initial_quantity": 100
        },
        {
            "company_id": 1,
            "name": "Bad Warehouse",
            "sku": "VAL-003",
            "price": "29.99",
            "warehouse_id": 999,
            "initial_quantity": 100
        }
    ]
    
    for product in invalid_products:
        response = requests.post(
            f"{BASE_URL}/api/products",
            json=product,
            headers={"Content-Type": "application/json"}
        )
        print(f"Status: {response.status_code}")
        print(f"Response: {json.dumps(response.json(), indent=2)}")
        print("---")


if __name__ == "__main__":
    print("Testing Create Product...")
    test_create_product()
    print("\n" + "="*50 + "\n")
    
    print("Testing Low-Stock Alerts...")
    test_low_stock_alerts()
    print("\n" + "="*50 + "\n")
    
    print("Testing SKU Uniqueness...")
    test_duplicate_sku()
    print("\n" + "="*50 + "\n")
    
    print("Testing Validation Errors...")
    test_validation_errors()
```

---

## Integration Test Scenario

### Scenario: Complete Product Lifecycle

```bash
# 1. Create product
PRODUCT_ID=$(curl -s -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "company_id": 1,
    "name": "New Widget",
    "sku": "NEW-WIDGET-001",
    "price": "49.99",
    "warehouse_id": 1,
    "initial_quantity": 100
  }' | jq -r '.product_id')

echo "Created product: $PRODUCT_ID"

# 2. Verify product in low-stock alerts (should not appear if stock >= threshold)
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock"

# 3. Record sales to trigger low-stock
# (In real scenario, sales would be recorded via separate endpoint)

# 4. Check alerts again
curl -X GET "http://localhost:5000/api/companies/1/alerts/low-stock"
```

---

## Performance Testing

### Load Test with Apache Bench

```bash
# Test create product endpoint
ab -n 1000 -c 10 -p product.json -T application/json http://localhost:5000/api/products

# Test alerts endpoint
ab -n 1000 -c 10 http://localhost:5000/api/companies/1/alerts/low-stock
```

### Wrk Load Test

```bash
wrk -t4 -c100 -d30s http://localhost:5000/api/companies/1/alerts/low-stock
```

---

## Debugging Tips

### Enable SQL Query Logging

```python
# Add to app.py before running
import logging
logging.basicConfig()
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)
```

### Check Database State

```bash
# Connect to database
psql stockflow

# Check products
SELECT id, sku, name, price FROM products;

# Check inventory
SELECT i.id, p.sku, w.name, i.quantity FROM inventory i
JOIN products p ON i.product_id = p.id
JOIN warehouses w ON i.warehouse_id = w.id;

# Check low-stock
SELECT i.id, p.sku, i.quantity, i.low_stock_threshold FROM inventory i
JOIN products p ON i.product_id = p.id
WHERE i.quantity < COALESCE(i.low_stock_threshold, 20);
```

---

## Test Data Setup

```bash
# Insert test company
INSERT INTO companies (name, email) VALUES ('Test Corp', 'test@testcorp.com');

# Insert test warehouses
INSERT INTO warehouses (company_id, name, location) VALUES
(1, 'Main Warehouse', 'New York, NY'),
(1, 'Secondary Warehouse', 'Los Angeles, CA');

# Insert test product types
INSERT INTO product_types (name, default_low_stock_threshold) VALUES
('Electronics', 50),
('Food & Beverage', 5);

# Insert test products
INSERT INTO products (company_id, name, sku, price, product_type_id) VALUES
(1, 'Widget A', 'WID-001', 49.99, 1),
(1, 'Widget B', 'WID-002', 29.99, 1);

# Insert test inventory
INSERT INTO inventory (product_id, warehouse_id, quantity) VALUES
(1, 1, 100),
(2, 1, 5);

# Insert test sales
INSERT INTO sales (product_id, warehouse_id, quantity_sold, sale_date) VALUES
(1, 1, 10, '2026-01-05'),
(1, 1, 15, '2026-01-04'),
(1, 1, 20, '2026-01-03');

# Insert test suppliers
INSERT INTO suppliers (company_id, name, contact_email) VALUES
(1, 'Supplier Corp', 'orders@supplier.com');

# Insert supplier-product relationships
INSERT INTO supplier_products (supplier_id, product_id, lead_time_days, min_order_quantity, unit_price) VALUES
(1, 1, 3, 10, 40.00),
(1, 2, 5, 20, 20.00);
```

---

**Testing Guide Version:** 1.0  
**Last Updated:** January 6, 2026
