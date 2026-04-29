# StockFlow — B2B Inventory Management System

> Backend Engineering Intern Case Study Submission  
> **Sneha Nannaware** · April 2026

---

## Overview

This repository contains my solution for the **StockFlow** backend engineering case study. StockFlow is a B2B SaaS platform that helps small businesses track products across multiple warehouses and manage supplier relationships.

The submission covers three parts:
1. **Code Review & Debugging** — Identifying and fixing a broken product creation endpoint
2. **Database Design** — Schema for a multi-tenant inventory system
3. **API Implementation** — A low-stock alert endpoint with sales velocity and stockout forecasting

---

## Part 1: Code Review & Debugging

### Issues Found

| # | Issue | Category | Severity |
|---|-------|----------|----------|
| 1 | No input validation — `KeyError` if any field is missing | Error Handling | 🔴 High |
| 2 | Two separate `db.session.commit()` calls — if the second fails, a product exists with no inventory record | Business Logic | 🔴 Critical |
| 3 | No SKU uniqueness check — raw `IntegrityError` surfaced to client | Business Logic | 🔴 High |
| 4 | No authentication/authorization — any caller can add products | Security | 🔴 Critical |
| 5 | `warehouse_id` not verified to belong to caller's company | Data Integrity | 🔴 High |
| 6 | Price and quantity not validated — negative values accepted silently | Data Integrity | 🟡 Medium |
| 7 | Unhandled exceptions leak raw stack traces to client | Security/UX | 🔴 High |
| 8 | Always returns HTTP 200 — no proper status codes | API Design | 🟡 Medium |
| 9 | No support for multi-warehouse at product creation time | Business Logic | 🟡 Medium |

### Fix — Atomic Transaction + Full Validation

The core fix uses `db.session.flush()` to get the product ID without committing, then commits both the `Product` and `Inventory` records in a **single transaction**. If inventory creation fails, the product is also rolled back.

```python
from flask import request, jsonify
from sqlalchemy.exc import IntegrityError
from functools import wraps

def require_auth(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if not getattr(request, 'current_user', None):
            return jsonify({"error": "Unauthorized"}), 401
        return f(*args, **kwargs)
    return decorated

@app.route('/api/products', methods=['POST'])
@require_auth
def create_product():
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Invalid JSON body"}), 400

    # Validate required fields
    required = ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']
    missing = [f for f in required if f not in data]
    if missing:
        return jsonify({"error": f"Missing fields: {missing}"}), 400

    # Type & range checks
    try:
        price = float(data['price'])
        if price < 0:
            raise ValueError("Price cannot be negative")
        qty = int(data['initial_quantity'])
        if qty < 0:
            raise ValueError("Quantity cannot be negative")
    except (TypeError, ValueError) as e:
        return jsonify({"error": str(e)}), 422

    # Verify warehouse belongs to caller's company
    warehouse = Warehouse.query.filter_by(
        id=data['warehouse_id'],
        company_id=request.current_user.company_id
    ).first()
    if not warehouse:
        return jsonify({"error": "Warehouse not found"}), 404

    # Single atomic transaction
    try:
        product = Product(
            name=data['name'].strip(),
            sku=data['sku'].strip().upper(),
            price=price,
            company_id=request.current_user.company_id,
            description=data.get('description', ''),
            product_type=data.get('product_type', 'standard')
        )
        db.session.add(product)
        db.session.flush()  # get product.id without committing

        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=qty,
            low_stock_threshold=data.get('low_stock_threshold', 10)
        )
        db.session.add(inventory)
        db.session.commit()  # single commit — both succeed or both roll back

    except IntegrityError:
        db.session.rollback()
        return jsonify({"error": "SKU already exists for this company"}), 409
    except Exception as e:
        db.session.rollback()
        app.logger.error("create_product error: %s", e)
        return jsonify({"error": "Internal server error"}), 500

    return jsonify({
        "message": "Product created successfully",
        "product_id": product.id
    }), 201
```

---

## Part 2: Database Design

### Schema

```sql
-- Companies (tenants)
CREATE TABLE companies (
    id         SERIAL PRIMARY KEY,
    name       VARCHAR(255) NOT NULL,
    plan       VARCHAR(50)  DEFAULT 'starter',
    created_at TIMESTAMPTZ  DEFAULT NOW()
);

-- Warehouses
CREATE TABLE warehouses (
    id         SERIAL PRIMARY KEY,
    company_id INT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name       VARCHAR(255) NOT NULL,
    address    TEXT,
    is_active  BOOLEAN      DEFAULT TRUE,
    created_at TIMESTAMPTZ  DEFAULT NOW()
);
CREATE INDEX idx_warehouses_company ON warehouses(company_id);

-- Suppliers
CREATE TABLE suppliers (
    id             SERIAL PRIMARY KEY,
    company_id     INT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name           VARCHAR(255) NOT NULL,
    contact_email  VARCHAR(255),
    contact_phone  VARCHAR(50),
    lead_time_days INT          DEFAULT 7,
    created_at     TIMESTAMPTZ  DEFAULT NOW()
);

-- Product types / categories
CREATE TABLE product_types (
    id                  SERIAL PRIMARY KEY,
    company_id          INT NOT NULL REFERENCES companies(id),
    name                VARCHAR(100) NOT NULL,
    low_stock_threshold INT DEFAULT 10
);

-- Products
CREATE TABLE products (
    id              SERIAL PRIMARY KEY,
    company_id      INT           NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    supplier_id     INT           REFERENCES suppliers(id) ON DELETE SET NULL,
    product_type_id INT           REFERENCES product_types(id) ON DELETE SET NULL,
    name            VARCHAR(255)  NOT NULL,
    sku             VARCHAR(100)  NOT NULL,
    description     TEXT,
    price           NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    is_bundle       BOOLEAN       DEFAULT FALSE,
    is_active       BOOLEAN       DEFAULT TRUE,
    created_at      TIMESTAMPTZ   DEFAULT NOW(),
    UNIQUE (company_id, sku)   -- SKU unique per company (multi-tenant safe)
);

-- Bundle → component mapping
CREATE TABLE bundle_items (
    bundle_product_id    INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    component_product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
    quantity             INT NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (bundle_product_id, component_product_id)
);

-- Per-warehouse inventory levels
CREATE TABLE inventory (
    id                  SERIAL PRIMARY KEY,
    product_id          INT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    warehouse_id        INT NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,
    quantity            INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    low_stock_threshold INT DEFAULT 10,
    last_counted_at     TIMESTAMPTZ,
    UNIQUE (product_id, warehouse_id)
);

-- Immutable audit log of every stock change
CREATE TABLE inventory_transactions (
    id               BIGSERIAL PRIMARY KEY,
    inventory_id     INT         NOT NULL REFERENCES inventory(id),
    transaction_type VARCHAR(50) NOT NULL,  -- 'sale','purchase','adjustment','transfer'
    quantity_delta   INT         NOT NULL,
    quantity_after   INT         NOT NULL,
    reference_id     INT,                   -- e.g. order_id
    notes            TEXT,
    created_by       INT         REFERENCES users(id),
    created_at       TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_inv_tx_inventory   ON inventory_transactions(inventory_id);
CREATE INDEX idx_inv_tx_created_at  ON inventory_transactions(created_at);
```

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| `UNIQUE(company_id, sku)` | Multi-tenant safe — different companies can reuse SKU strings |
| `low_stock_threshold` on both `product_types` and `inventory` | `product_types` provides a default; `inventory` row overrides per-location |
| `inventory_transactions` as append-only log | Full audit trail + enables sales velocity and stockout forecasting |
| `bundle_items` self-referential join | Supports nested bundles; `ON DELETE RESTRICT` prevents orphaned bundles |
| `NUMERIC(12,2)` for price | Avoids floating-point rounding errors for monetary values |
| Indexes on all FK columns | Critical JOIN performance at scale |

### Open Questions for Product Team

- **Multi-supplier**: Can one product be sourced from multiple suppliers with different prices/lead times?
- **Users & roles**: What permissions model is needed? (admin, warehouse staff, view-only)
- **Order management**: Is there a purchase/sales order table, or does StockFlow integrate with an external OMS?
- **Warehouse transfers**: Should a stock move between warehouses create two transaction rows (debit + credit)?
- **Bundle quantities**: Are bundle stock levels virtual (derived from components) or tracked separately?
- **Negative stock**: Should the DB block it (`CHECK >= 0`) or allow backordering?
- **Soft vs hard delete**: Should products/warehouses be archived or permanently removed?

---

## Part 3: API — Low-Stock Alerts

### Endpoint

```
GET /api/companies/{company_id}/alerts/low-stock?days=30
```

### Assumptions

- Low-stock threshold: per `inventory` row → fallback to `product_types.low_stock_threshold` → fallback to `10`
- "Recent sales activity" = at least one `sale` transaction in the last `days` (default 30) days
- Sales velocity = total units sold in the window ÷ window length (days)
- `days_until_stockout = current_stock / velocity` (null if velocity = 0)
- Caller can only request alerts for their own `company_id`

### Implementation

```python
from flask import jsonify, request
from sqlalchemy import text
from datetime import datetime, timedelta

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
@require_auth
def low_stock_alerts(company_id):
    if request.current_user.company_id != company_id:
        return jsonify({"error": "Forbidden"}), 403

    days_window = int(request.args.get('days', 30))
    if days_window < 1 or days_window > 365:
        return jsonify({"error": "days param must be between 1 and 365"}), 422

    cutoff = datetime.utcnow() - timedelta(days=days_window)

    query = text("""
        WITH recent_sales AS (
            SELECT
                i.product_id,
                i.warehouse_id,
                SUM(ABS(it.quantity_delta)) AS units_sold
            FROM inventory_transactions it
            JOIN inventory i ON i.id = it.inventory_id
            WHERE it.transaction_type = 'sale'
              AND it.created_at >= :cutoff
            GROUP BY i.product_id, i.warehouse_id
        )
        SELECT
            p.id                          AS product_id,
            p.name                        AS product_name,
            p.sku,
            w.id                          AS warehouse_id,
            w.name                        AS warehouse_name,
            inv.quantity                  AS current_stock,
            COALESCE(inv.low_stock_threshold,
                     pt.low_stock_threshold, 10) AS threshold,
            rs.units_sold,
            s.id                          AS supplier_id,
            s.name                        AS supplier_name,
            s.contact_email               AS supplier_email
        FROM inventory inv
        JOIN products   p  ON p.id  = inv.product_id
        JOIN warehouses w  ON w.id  = inv.warehouse_id
        JOIN recent_sales rs
          ON rs.product_id  = inv.product_id
         AND rs.warehouse_id = inv.warehouse_id
        LEFT JOIN product_types pt ON pt.id = p.product_type_id
        LEFT JOIN suppliers     s  ON s.id  = p.supplier_id
        WHERE w.company_id = :company_id
          AND p.is_active  = TRUE
          AND inv.quantity < COALESCE(inv.low_stock_threshold,
                                      pt.low_stock_threshold, 10)
        ORDER BY inv.quantity ASC
    """)

    rows = db.session.execute(query, {
        "company_id": company_id,
        "cutoff": cutoff
    }).fetchall()

    alerts = []
    for row in rows:
        velocity = row.units_sold / days_window if days_window > 0 else 0
        days_until_stockout = round(row.current_stock / velocity) if velocity > 0 else None

        alerts.append({
            "product_id":          row.product_id,
            "product_name":        row.product_name,
            "sku":                 row.sku,
            "warehouse_id":        row.warehouse_id,
            "warehouse_name":      row.warehouse_name,
            "current_stock":       row.current_stock,
            "threshold":           row.threshold,
            "days_until_stockout": days_until_stockout,
            "supplier": {
                "id":            row.supplier_id,
                "name":          row.supplier_name,
                "contact_email": row.supplier_email
            } if row.supplier_id else None
        })

    return jsonify({
        "alerts":       alerts,
        "total_alerts": len(alerts),
        "generated_at": datetime.utcnow().isoformat() + "Z",
        "window_days":  days_window
    }), 200
```

### Sample Response

```json
{
  "alerts": [
    {
      "product_id": 123,
      "product_name": "Widget A",
      "sku": "WID-001",
      "warehouse_id": 456,
      "warehouse_name": "Main Warehouse",
      "current_stock": 5,
      "threshold": 20,
      "days_until_stockout": 12,
      "supplier": {
        "id": 789,
        "name": "Supplier Corp",
        "contact_email": "orders@supplier.com"
      }
    }
  ],
  "total_alerts": 1,
  "generated_at": "2026-04-29T10:00:00Z",
  "window_days": 30
}
```

### Edge Cases Handled

| Edge Case | Handling |
|-----------|----------|
| No recent sales for a product | Filtered out via `INNER JOIN recent_sales` — not a low-stock alert |
| Velocity = 0 | `days_until_stockout` returns `null` instead of dividing by zero |
| Product has no supplier | `supplier` field returns `null` |
| No threshold set on inventory row | `COALESCE` waterfall: inventory → product_type → hardcoded `10` |
| Company has no warehouses | Returns empty `alerts` array, `total_alerts: 0` |
| Caller requests another company's data | `403 Forbidden` |
| `days` param out of range | `422 Unprocessable Entity` |
| Inactive products | Filtered via `p.is_active = TRUE` |
| Large result sets | Recommend adding `?limit` and `?offset` query params |

---

## Tech Stack Assumed

- **Backend**: Python / Flask
- **ORM**: SQLAlchemy
- **Database**: PostgreSQL
- **Auth**: JWT (via `request.current_user`)

---

## Author

**Sneha Nannaware**  
Backend Engineering Intern Candidate  
April 2026
