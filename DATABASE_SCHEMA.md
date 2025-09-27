# Inventory Management System - PostgreSQL Database Schema

## Table of Contents
1. [Database Overview](#database-overview)
2. [Core Tables](#core-tables)
3. [Product Management Tables](#product-management-tables)
4. [Inventory Management Tables](#inventory-management-tables)
5. [POS System Tables](#pos-system-tables)
6. [Supplier Management Tables](#supplier-management-tables)
7. [User Management Tables](#user-management-tables)
8. [Reports & Analytics Tables](#reports--analytics-tables)
9. [System Configuration Tables](#system-configuration-tables)
10. [Indexes and Constraints](#indexes-and-constraints)
11. [Database Relationships](#database-relationships)

## Database Overview

### Database Name: `inventory_management_system`
### PostgreSQL Version: 14+
### Character Set: UTF8
### Collation: en_US.UTF-8

### Design Principles:
- **Normalization**: Tables are normalized to 3NF to reduce redundancy
- **Referential Integrity**: Foreign key constraints ensure data consistency
- **Audit Trail**: All major tables include created_at, updated_at, created_by fields
- **Soft Deletes**: Important records use soft delete (deleted_at) instead of hard delete
- **Scalability**: Designed to handle millions of records with proper indexing
- **Security**: Sensitive data is properly encrypted and access-controlled

## Core Tables

### 1. `companies`
**Purpose**: Stores company/organization information for multi-tenant support
```sql
CREATE TABLE companies (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    legal_name VARCHAR(255),
    tax_id VARCHAR(50),
    email VARCHAR(255),
    phone VARCHAR(20),
    website VARCHAR(255),
    logo_url VARCHAR(500),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100) DEFAULT 'US',
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency VARCHAR(3) DEFAULT 'USD',
    status VARCHAR(20) DEFAULT 'active',
    settings JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

### 2. `shop_owners`
**Purpose**: Business owners who can own and manage multiple shops
```sql
CREATE TABLE shop_owners (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    date_of_birth DATE,
    national_id VARCHAR(50),
    emergency_contact_name VARCHAR(200),
    emergency_contact_phone VARCHAR(20),
    profile_image_url VARCHAR(500),
    business_license VARCHAR(100),
    tax_registration VARCHAR(100),
    bank_account_details JSONB,
    settings JSONB,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```
**Key Fields Explanation**:
- `settings`: JSON field for company-specific configurations
- `status`: active, inactive, suspended
- `timezone`: Used for date/time calculations across locations

### 3. `shops`
**Purpose**: Physical shops/stores owned by shop owners
```sql
CREATE TABLE shops (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    shop_owner_id INTEGER NOT NULL REFERENCES shop_owners(id),
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50) UNIQUE NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'retail_store', 'warehouse', 'distribution_center', 'outlet'
    email VARCHAR(255),
    phone VARCHAR(20),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    operating_hours JSONB,
    shop_size_sqft INTEGER,
    rent_amount DECIMAL(12, 2),
    lease_start_date DATE,
    lease_end_date DATE,
    license_number VARCHAR(100),
    tax_registration VARCHAR(100),
    status VARCHAR(20) DEFAULT 'active',
    settings JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```
**Key Fields Explanation**:
- `code`: Unique identifier for location (e.g., 'NYC-001', 'WH-MAIN')
- `type`: Differentiates between retail stores, warehouses, etc.
- `operating_hours`: JSON storing daily operating hours
- `latitude/longitude`: For location-based services and mapping

## Product Management Tables

### 3. `categories`
**Purpose**: Hierarchical product categorization system
```sql
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    parent_id INTEGER REFERENCES categories(id),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    description TEXT,
    image_url VARCHAR(500),
    sort_order INTEGER DEFAULT 0,
    level INTEGER DEFAULT 0,
    path VARCHAR(1000), -- Materialized path for hierarchy
    is_active BOOLEAN DEFAULT true,
    seo_title VARCHAR(255),
    seo_description TEXT,
    custom_attributes JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    UNIQUE(company_id, slug)
);
```
**Key Fields Explanation**:
- `parent_id`: Self-referencing for category hierarchy
- `path`: Materialized path (e.g., '/electronics/smartphones/apple/') for efficient queries
- `level`: Depth in hierarchy (0 = root category)
- `custom_attributes`: JSON for category-specific fields

### 4. `brands`
**Purpose**: Product brand/manufacturer information
```sql
CREATE TABLE brands (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    description TEXT,
    logo_url VARCHAR(500),
    website VARCHAR(255),
    contact_email VARCHAR(255),
    contact_phone VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    UNIQUE(company_id, slug)
);
```

### 5. `products`
**Purpose**: Main product catalog - parent products without variants
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    description TEXT,
    short_description VARCHAR(500),
    category_id INTEGER REFERENCES categories(id),
    brand_id INTEGER REFERENCES brands(id),
    product_type VARCHAR(50) DEFAULT 'simple', -- 'simple', 'variable', 'bundle'
    status VARCHAR(20) DEFAULT 'active', -- 'active', 'inactive', 'draft'
    featured BOOLEAN DEFAULT false,
    weight DECIMAL(10, 3),
    dimensions JSONB, -- {length, width, height, unit}
    seo_title VARCHAR(255),
    seo_description TEXT,
    custom_attributes JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    deleted_at TIMESTAMP,
    UNIQUE(company_id, slug)
);
```
**Key Fields Explanation**:
- `product_type`: Determines if product has variants or is a bundle
- `dimensions`: JSON storing physical dimensions
- `custom_attributes`: Flexible field for product-specific data
- `deleted_at`: Soft delete timestamp

### 6. `product_variants`
**Purpose**: Individual sellable items (SKUs) - variants of products
```sql
CREATE TABLE product_variants (
    id SERIAL PRIMARY KEY,
    product_id INTEGER NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    barcode VARCHAR(100) UNIQUE,
    cost_price DECIMAL(10, 2),
    selling_price DECIMAL(10, 2) NOT NULL,
    compare_at_price DECIMAL(10, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    weight DECIMAL(10, 3),
    dimensions JSONB,
    reorder_point INTEGER DEFAULT 0,
    max_stock_level INTEGER,
    min_stock_level INTEGER DEFAULT 0,
    tracking_method VARCHAR(20) DEFAULT 'simple', -- 'simple', 'serialized', 'batch'
    requires_shipping BOOLEAN DEFAULT true,
    taxable BOOLEAN DEFAULT true,
    status VARCHAR(20) DEFAULT 'active',
    position INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    deleted_at TIMESTAMP
);
```
**Key Fields Explanation**:
- `sku`: Stock Keeping Unit - unique identifier for inventory tracking
- `barcode`: For scanning and POS integration
- `reorder_point`: Minimum stock level before reorder alert
- `tracking_method`: How inventory is tracked (simple count, serial numbers, batches)
- `compare_at_price`: Original price for showing discounts

### 7. `product_attributes`
**Purpose**: Variant attributes (color, size, style, etc.)
```sql
CREATE TABLE product_attributes (
    id SERIAL PRIMARY KEY,
    variant_id INTEGER NOT NULL REFERENCES product_variants(id) ON DELETE CASCADE,
    attribute_name VARCHAR(100) NOT NULL,
    attribute_value VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
**Key Fields Explanation**:
- `attribute_name`: Type of attribute (color, size, material)
- `attribute_value`: Specific value (red, large, cotton)

### 8. `product_images`
**Purpose**: Product and variant images
```sql
CREATE TABLE product_images (
    id SERIAL PRIMARY KEY,
    product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,
    variant_id INTEGER REFERENCES product_variants(id) ON DELETE CASCADE,
    image_url VARCHAR(500) NOT NULL,
    alt_text VARCHAR(255),
    is_primary BOOLEAN DEFAULT false,
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CHECK (product_id IS NOT NULL OR variant_id IS NOT NULL)
);
```

### 9. `tags`
**Purpose**: Product tagging system for search and organization
```sql
CREATE TABLE tags (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL,
    color VARCHAR(7), -- Hex color code
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(company_id, slug)
);

CREATE TABLE product_tags (
    product_id INTEGER NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    tag_id INTEGER NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, tag_id)
);
```

## Inventory Management Tables

### 10. `inventory_levels`
**Purpose**: Current stock levels for each variant at each location
```sql
CREATE TABLE inventory_levels (
    id SERIAL PRIMARY KEY,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    quantity_on_hand INTEGER NOT NULL DEFAULT 0,
    quantity_reserved INTEGER NOT NULL DEFAULT 0,
    quantity_available INTEGER GENERATED ALWAYS AS (quantity_on_hand - quantity_reserved) STORED,
    quantity_incoming INTEGER DEFAULT 0,
    last_counted_at TIMESTAMP,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_variant_id, shop_id)
);
```
**Key Fields Explanation**:
- `quantity_on_hand`: Physical stock count
- `quantity_reserved`: Stock allocated to pending orders
- `quantity_available`: Computed field (on_hand - reserved)
- `quantity_incoming`: Stock expected from purchase orders
- `last_counted_at`: Last physical inventory count

### 11. `inventory_movements`
**Purpose**: All inventory transactions and movements
```sql
CREATE TABLE inventory_movements (
    id SERIAL PRIMARY KEY,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    movement_type VARCHAR(50) NOT NULL, -- 'sale', 'purchase', 'adjustment', 'transfer', 'return'
    quantity INTEGER NOT NULL, -- Positive for increases, negative for decreases
    unit_cost DECIMAL(10, 2),
    reference_type VARCHAR(50), -- 'sale_transaction', 'purchase_order', 'adjustment', 'transfer'
    reference_id INTEGER,
    batch_number VARCHAR(100),
    serial_number VARCHAR(100),
    expiry_date DATE,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```
**Key Fields Explanation**:
- `movement_type`: Categorizes the type of inventory change
- `quantity`: Positive for stock increases, negative for decreases
- `reference_type/reference_id`: Links to the source transaction
- `batch_number/serial_number`: For tracked inventory
- `expiry_date`: For perishable goods

### 12. `inventory_adjustments`
**Purpose**: Manual inventory corrections and cycle counts
```sql
CREATE TABLE inventory_adjustments (
    id SERIAL PRIMARY KEY,
    location_id INTEGER NOT NULL REFERENCES locations(id),
    adjustment_number VARCHAR(50) UNIQUE NOT NULL,
    reason VARCHAR(100) NOT NULL, -- 'cycle_count', 'damage', 'theft', 'correction'
    status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'approved', 'rejected'
    notes TEXT,
    total_value_change DECIMAL(12, 2),
    approved_by INTEGER,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);

CREATE TABLE inventory_adjustment_items (
    id SERIAL PRIMARY KEY,
    adjustment_id INTEGER NOT NULL REFERENCES inventory_adjustments(id) ON DELETE CASCADE,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    expected_quantity INTEGER NOT NULL,
    actual_quantity INTEGER NOT NULL,
    quantity_difference INTEGER GENERATED ALWAYS AS (actual_quantity - expected_quantity) STORED,
    unit_cost DECIMAL(10, 2),
    value_change DECIMAL(10, 2) GENERATED ALWAYS AS (quantity_difference * unit_cost) STORED,
    notes TEXT
);
```

### 13. `stock_transfers`
**Purpose**: Inter-location stock transfers
```sql
CREATE TABLE stock_transfers (
    id SERIAL PRIMARY KEY,
    transfer_number VARCHAR(50) UNIQUE NOT NULL,
    from_location_id INTEGER NOT NULL REFERENCES locations(id),
    to_location_id INTEGER NOT NULL REFERENCES locations(id),
    status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'in_transit', 'completed', 'cancelled'
    requested_by INTEGER,
    approved_by INTEGER,
    shipped_at TIMESTAMP,
    received_at TIMESTAMP,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);

CREATE TABLE stock_transfer_items (
    id SERIAL PRIMARY KEY,
    transfer_id INTEGER NOT NULL REFERENCES stock_transfers(id) ON DELETE CASCADE,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    quantity_requested INTEGER NOT NULL,
    quantity_shipped INTEGER DEFAULT 0,
    quantity_received INTEGER DEFAULT 0,
    unit_cost DECIMAL(10, 2),
    notes TEXT
);
```

## POS System Tables

### 14. `sale_transactions`
**Purpose**: Point of sale transaction records
```sql
CREATE TABLE sale_transactions (
    id SERIAL PRIMARY KEY,
    transaction_number VARCHAR(50) UNIQUE NOT NULL,
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    terminal_id VARCHAR(50),
    cashier_id INTEGER,
    customer_id INTEGER,
    subtotal DECIMAL(12, 2) NOT NULL,
    tax_amount DECIMAL(12, 2) DEFAULT 0,
    discount_amount DECIMAL(12, 2) DEFAULT 0,
    total_amount DECIMAL(12, 2) NOT NULL,
    payment_method VARCHAR(50) NOT NULL, -- 'cash', 'credit_card', 'debit_card', 'digital_wallet'
    payment_reference VARCHAR(255),
    change_amount DECIMAL(10, 2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'completed', -- 'pending', 'completed', 'refunded', 'cancelled'
    receipt_number VARCHAR(50),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```
**Key Fields Explanation**:
- `transaction_number`: Unique identifier for the sale
- `terminal_id`: POS terminal identifier
- `payment_reference`: External payment gateway reference
- `change_amount`: For cash transactions

### 15. `sale_transaction_items`
**Purpose**: Individual items within a sale transaction
```sql
CREATE TABLE sale_transaction_items (
    id SERIAL PRIMARY KEY,
    transaction_id INTEGER NOT NULL REFERENCES sale_transactions(id) ON DELETE CASCADE,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    discount_amount DECIMAL(10, 2) DEFAULT 0,
    tax_rate DECIMAL(5, 4) DEFAULT 0,
    tax_amount DECIMAL(10, 2) DEFAULT 0,
    line_total DECIMAL(10, 2) NOT NULL,
    serial_numbers TEXT[], -- Array for serialized items
    notes TEXT
);
```

### 16. `returns_refunds`
**Purpose**: Product returns and refunds
```sql
CREATE TABLE returns_refunds (
    id SERIAL PRIMARY KEY,
    return_number VARCHAR(50) UNIQUE NOT NULL,
    original_transaction_id INTEGER REFERENCES sale_transactions(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    customer_id INTEGER,
    reason VARCHAR(100) NOT NULL,
    return_type VARCHAR(20) NOT NULL, -- 'return', 'exchange', 'refund'
    total_refund_amount DECIMAL(12, 2),
    refund_method VARCHAR(50),
    refund_reference VARCHAR(255),
    status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'approved', 'completed', 'rejected'
    processed_by INTEGER,
    processed_at TIMESTAMP,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);

CREATE TABLE return_refund_items (
    id SERIAL PRIMARY KEY,
    return_id INTEGER NOT NULL REFERENCES returns_refunds(id) ON DELETE CASCADE,
    original_item_id INTEGER REFERENCES sale_transaction_items(id),
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    refund_amount DECIMAL(10, 2) NOT NULL,
    condition VARCHAR(50), -- 'new', 'used', 'damaged'
    restockable BOOLEAN DEFAULT true,
    serial_numbers TEXT[],
    notes TEXT
);
```

## Supplier Management Tables

### 17. `suppliers`
**Purpose**: Supplier/vendor information
```sql
CREATE TABLE suppliers (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50) UNIQUE NOT NULL,
    contact_person VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(20),
    website VARCHAR(255),
    tax_id VARCHAR(50),
    payment_terms VARCHAR(100), -- 'Net 30', '2/10 Net 30', etc.
    currency VARCHAR(3) DEFAULT 'USD',
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    rating DECIMAL(3, 2), -- 1.00 to 5.00
    status VARCHAR(20) DEFAULT 'active', -- 'active', 'inactive', 'blocked'
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```
**Key Fields Explanation**:
- `code`: Internal supplier code for easy reference
- `payment_terms`: Standard payment terms for this supplier
- `rating`: Performance rating (1-5 stars)

### 18. `purchase_orders`
**Purpose**: Purchase orders to suppliers
```sql
CREATE TABLE purchase_orders (
    id SERIAL PRIMARY KEY,
    po_number VARCHAR(50) UNIQUE NOT NULL,
    supplier_id INTEGER NOT NULL REFERENCES suppliers(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    status VARCHAR(20) DEFAULT 'draft', -- 'draft', 'sent', 'confirmed', 'partial', 'completed', 'cancelled'
    order_date DATE NOT NULL,
    expected_delivery_date DATE,
    actual_delivery_date DATE,
    subtotal DECIMAL(12, 2) NOT NULL,
    tax_amount DECIMAL(12, 2) DEFAULT 0,
    shipping_cost DECIMAL(10, 2) DEFAULT 0,
    total_amount DECIMAL(12, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(100),
    shipping_address TEXT,
    notes TEXT,
    approved_by INTEGER,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

### 19. `purchase_order_items`
**Purpose**: Items within purchase orders
```sql
CREATE TABLE purchase_order_items (
    id SERIAL PRIMARY KEY,
    purchase_order_id INTEGER NOT NULL REFERENCES purchase_orders(id) ON DELETE CASCADE,
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    quantity_ordered INTEGER NOT NULL,
    quantity_received INTEGER DEFAULT 0,
    quantity_remaining INTEGER GENERATED ALWAYS AS (quantity_ordered - quantity_received) STORED,
    unit_cost DECIMAL(10, 2) NOT NULL,
    line_total DECIMAL(12, 2) GENERATED ALWAYS AS (quantity_ordered * unit_cost) STORED,
    expected_date DATE,
    notes TEXT
);
```

### 20. `goods_receipts`
**Purpose**: Receiving goods from suppliers
```sql
CREATE TABLE goods_receipts (
    id SERIAL PRIMARY KEY,
    receipt_number VARCHAR(50) UNIQUE NOT NULL,
    purchase_order_id INTEGER REFERENCES purchase_orders(id),
    supplier_id INTEGER NOT NULL REFERENCES suppliers(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    received_date DATE NOT NULL,
    received_by INTEGER,
    total_items INTEGER,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);

CREATE TABLE goods_receipt_items (
    id SERIAL PRIMARY KEY,
    receipt_id INTEGER NOT NULL REFERENCES goods_receipts(id) ON DELETE CASCADE,
    purchase_order_item_id INTEGER REFERENCES purchase_order_items(id),
    product_variant_id INTEGER NOT NULL REFERENCES product_variants(id),
    quantity_received INTEGER NOT NULL,
    unit_cost DECIMAL(10, 2) NOT NULL,
    batch_number VARCHAR(100),
    expiry_date DATE,
    condition VARCHAR(50) DEFAULT 'good', -- 'good', 'damaged', 'expired'
    notes TEXT
);
```

## User Management Tables

### 21. `managers`
**Purpose**: Shop managers who manage individual shops
```sql
CREATE TABLE managers (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    shop_owner_id INTEGER NOT NULL REFERENCES shop_owners(id),
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    date_of_birth DATE,
    national_id VARCHAR(50),
    emergency_contact_name VARCHAR(200),
    emergency_contact_phone VARCHAR(20),
    profile_image_url VARCHAR(500),
    hire_date DATE,
    salary DECIMAL(12, 2),
    commission_rate DECIMAL(5, 4),
    manager_type VARCHAR(50) DEFAULT 'primary', -- 'primary', 'assistant', 'shift'
    permissions JSONB,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

### 22. `employees`
**Purpose**: Shop employees working under managers
```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    shop_id INTEGER NOT NULL REFERENCES shops(id),
    manager_id INTEGER NOT NULL REFERENCES managers(id),
    employee_code VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(20),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    date_of_birth DATE,
    national_id VARCHAR(50),
    emergency_contact_name VARCHAR(200),
    emergency_contact_phone VARCHAR(20),
    profile_image_url VARCHAR(500),
    hire_date DATE,
    job_title VARCHAR(100),
    department VARCHAR(100),
    salary DECIMAL(12, 2),
    hourly_rate DECIMAL(8, 2),
    commission_rate DECIMAL(5, 4),
    work_schedule JSONB,
    permissions JSONB,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

### 23. `users`
**Purpose**: System users (unified login for shop owners, managers, employees)
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    user_type VARCHAR(50) NOT NULL, -- 'shop_owner', 'manager', 'employee'
    reference_id INTEGER NOT NULL, -- ID from shop_owners, managers, or employees table
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(20) DEFAULT 'active', -- 'active', 'inactive', 'suspended'
    last_login_at TIMESTAMP,
    email_verified_at TIMESTAMP,
    password_changed_at TIMESTAMP,
    failed_login_attempts INTEGER DEFAULT 0,
    locked_until TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

### 22. `roles`
**Purpose**: User roles and permissions
```sql
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    permissions JSONB NOT NULL, -- Array of permission strings
    is_system_role BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(company_id, name)
);

CREATE TABLE user_roles (
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id INTEGER NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by INTEGER,
    PRIMARY KEY (user_id, role_id)
);
```

### 23. `customers`
**Purpose**: Customer information for sales and loyalty
```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    customer_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(255),
    phone VARCHAR(20),
    date_of_birth DATE,
    gender VARCHAR(10),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100),
    loyalty_points INTEGER DEFAULT 0,
    total_spent DECIMAL(12, 2) DEFAULT 0,
    total_orders INTEGER DEFAULT 0,
    last_purchase_date DATE,
    status VARCHAR(20) DEFAULT 'active',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER
);
```

## Reports & Analytics Tables

### 24. `analytics_events`
**Purpose**: Event tracking for analytics and reporting
```sql
CREATE TABLE analytics_events (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    event_type VARCHAR(100) NOT NULL, -- 'sale', 'product_view', 'inventory_low', etc.
    event_data JSONB NOT NULL,
    user_id INTEGER,
    location_id INTEGER,
    session_id VARCHAR(255),
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 25. `reports`
**Purpose**: Saved reports and report templates
```sql
CREATE TABLE reports (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    report_type VARCHAR(100) NOT NULL, -- 'sales', 'inventory', 'financial', etc.
    query_config JSONB NOT NULL, -- Report parameters and filters
    schedule_config JSONB, -- For automated reports
    is_template BOOLEAN DEFAULT false,
    is_public BOOLEAN DEFAULT false,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## System Configuration Tables

### 26. `system_settings`
**Purpose**: System-wide configuration settings
```sql
CREATE TABLE system_settings (
    id SERIAL PRIMARY KEY,
    company_id INTEGER REFERENCES companies(id),
    setting_key VARCHAR(255) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(50) DEFAULT 'string', -- 'string', 'number', 'boolean', 'json'
    description TEXT,
    is_encrypted BOOLEAN DEFAULT false,
    updated_by INTEGER,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(company_id, setting_key)
);
```

### 27. `audit_logs`
**Purpose**: System audit trail for security and compliance
```sql
CREATE TABLE audit_logs (
    id SERIAL PRIMARY KEY,
    company_id INTEGER REFERENCES companies(id),
    user_id INTEGER,
    action VARCHAR(100) NOT NULL, -- 'create', 'update', 'delete', 'login', etc.
    table_name VARCHAR(100),
    record_id INTEGER,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 28. `notifications`
**Purpose**: System notifications and alerts
```sql
CREATE TABLE notifications (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES companies(id),
    user_id INTEGER REFERENCES users(id),
    type VARCHAR(100) NOT NULL, -- 'low_stock', 'order_received', 'payment_failed', etc.
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    data JSONB, -- Additional notification data
    is_read BOOLEAN DEFAULT false,
    read_at TIMESTAMP,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Indexes and Constraints

### Primary Indexes
```sql
-- Performance indexes for frequent queries
CREATE INDEX idx_products_company_category ON products(company_id, category_id);
CREATE INDEX idx_products_status ON products(status) WHERE status = 'active';
CREATE INDEX idx_product_variants_sku ON product_variants(sku);
CREATE INDEX idx_product_variants_barcode ON product_variants(barcode);

-- Inventory indexes
CREATE INDEX idx_inventory_levels_variant_shop ON inventory_levels(product_variant_id, shop_id);
CREATE INDEX idx_inventory_movements_variant_date ON inventory_movements(product_variant_id, created_at);
CREATE INDEX idx_inventory_movements_shop_date ON inventory_movements(shop_id, created_at);

-- Sales indexes
CREATE INDEX idx_sale_transactions_shop_date ON sale_transactions(shop_id, created_at);
CREATE INDEX idx_shop_owners_company ON shop_owners(company_id);
CREATE INDEX idx_shops_owner ON shops(shop_owner_id);
CREATE INDEX idx_managers_shop ON managers(shop_id);
CREATE INDEX idx_employees_manager ON employees(manager_id);
CREATE INDEX idx_users_reference ON users(user_type, reference_id);
CREATE INDEX idx_sale_transactions_customer ON sale_transactions(customer_id);
CREATE INDEX idx_sale_transaction_items_variant ON sale_transaction_items(product_variant_id);

-- Supplier indexes
CREATE INDEX idx_purchase_orders_supplier_date ON purchase_orders(supplier_id, order_date);
CREATE INDEX idx_purchase_orders_status ON purchase_orders(status);

-- User indexes
CREATE INDEX idx_users_company_status ON users(company_id, status);
CREATE INDEX idx_customers_company_email ON customers(company_id, email);

-- Analytics indexes
CREATE INDEX idx_analytics_events_type_date ON analytics_events(event_type, created_at);
CREATE INDEX idx_analytics_events_company_date ON analytics_events(company_id, created_at);

-- Audit indexes
CREATE INDEX idx_audit_logs_user_date ON audit_logs(user_id, created_at);
CREATE INDEX idx_audit_logs_table_record ON audit_logs(table_name, record_id);
```

### Foreign Key Constraints
```sql
-- Add foreign key constraints with proper naming
ALTER TABLE shop_owners ADD CONSTRAINT fk_shop_owners_company 
    FOREIGN KEY (company_id) REFERENCES companies(id);

ALTER TABLE shops ADD CONSTRAINT fk_shops_company 
    FOREIGN KEY (company_id) REFERENCES companies(id);

ALTER TABLE shops ADD CONSTRAINT fk_shops_owner 
    FOREIGN KEY (shop_owner_id) REFERENCES shop_owners(id);

ALTER TABLE managers ADD CONSTRAINT fk_managers_shop 
    FOREIGN KEY (shop_id) REFERENCES shops(id);

ALTER TABLE employees ADD CONSTRAINT fk_employees_manager 
    FOREIGN KEY (manager_id) REFERENCES managers(id);

ALTER TABLE products ADD CONSTRAINT fk_products_company 
    FOREIGN KEY (company_id) REFERENCES companies(id);

ALTER TABLE product_variants ADD CONSTRAINT fk_variants_product 
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE;

-- Add check constraints
ALTER TABLE inventory_levels ADD CONSTRAINT chk_inventory_non_negative 
    CHECK (quantity_on_hand >= 0 AND quantity_reserved >= 0);

ALTER TABLE product_variants ADD CONSTRAINT chk_prices_positive 
    CHECK (cost_price >= 0 AND selling_price > 0);

ALTER TABLE sale_transactions ADD CONSTRAINT chk_amounts_non_negative 
    CHECK (subtotal >= 0 AND tax_amount >= 0 AND total_amount >= 0);
```

## Database Relationships

### Key Relationships Explained:

1. **Company → Shop Owners**: One-to-many (multi-tenant support)
2. **Shop Owners → Shops**: One-to-many (multi-shop ownership)
3. **Shops → Managers**: One-to-many (shop management)
4. **Managers → Employees**: One-to-many (team management)
2. **Products → Product Variants**: One-to-many (product variations)
3. **Product Variants → Inventory Levels**: One-to-many (multi-location inventory)
4. **Locations → Sale Transactions**: One-to-many (sales by location)
5. **Sale Transactions → Sale Transaction Items**: One-to-many (transaction details)
6. **Suppliers → Purchase Orders**: One-to-many (supplier orders)
7. **Purchase Orders → Purchase Order Items**: One-to-many (order details)
8. **Users → Roles**: Many-to-many (flexible permissions)
9. **Products → Categories**: Many-to-one (product categorization)
10. **Products → Tags**: Many-to-many (flexible tagging)

### Data Integrity Rules:

1. **Referential Integrity**: All foreign keys properly constrained
2. **Business Rules**: Check constraints for valid data ranges
3. **Audit Trail**: All major tables track creation and modification
4. **Soft Deletes**: Important records use soft delete for data recovery
5. **Unique Constraints**: Prevent duplicate critical data (SKUs, emails, etc.)

This database schema provides a robust foundation for the inventory management system with proper normalization, indexing, and constraints to ensure data integrity and performance.