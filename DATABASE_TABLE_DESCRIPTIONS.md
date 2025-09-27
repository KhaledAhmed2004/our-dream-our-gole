# Database Table Descriptions - Inventory Management System

## Table of Contents
1. [Overview](#overview)
2. [Core System Tables](#core-system-tables)
3. [Product Management Tables](#product-management-tables)
4. [Inventory Management Tables](#inventory-management-tables)
5. [POS System Tables](#pos-system-tables)
6. [Supplier Management Tables](#supplier-management-tables)
7. [User Management Tables](#user-management-tables)
8. [Analytics & Reporting Tables](#analytics--reporting-tables)
9. [System Configuration Tables](#system-configuration-tables)
10. [Table Relationships Summary](#table-relationships-summary)

## Overview

এই ডকুমেন্টে আমাদের Inventory Management System এর সকল database table এর বিস্তারিত বর্ণনা রয়েছে। প্রতিটি table এর উদ্দেশ্য, কেন এটি প্রয়োজন, এবং অন্যান্য table এর সাথে এর সম্পর্ক ব্যাখ্যা করা হয়েছে।

## Core System Tables

### 1. `companies` Table
**উদ্দেশ্য**: Multi-tenant system এর জন্য company/organization এর তথ্য সংরক্ষণ করে।

**কেন প্রয়োজন**:
- একাধিক company একই system ব্যবহার করতে পারে
- প্রতিটি company এর আলাদা data isolation নিশ্চিত করে
- Company-specific settings এবং configuration রাখে

**মূল ক্ষেত্রসমূহ**:
- `name`: Company এর নাম
- `legal_name`: আইনি নাম (tax এবং legal document এর জন্য)
- `tax_id`: Tax identification number
- `settings`: JSON format এ company-specific configuration
- `timezone`: সময় গণনার জন্য
- `currency`: Default currency

**সম্পর্ক**: এই table অন্য সব table এর parent হিসেবে কাজ করে।

### 2. `locations` Table
**উদ্দেশ্য**: Physical location (store, warehouse, distribution center) এর তথ্য রাখে।

**কেন প্রয়োজন**:
- Multi-location inventory tracking এর জন্য
- Location-specific sales এবং operations track করতে
- Geographic reporting এবং analysis এর জন্য

**মূল ক্ষেত্রসমূহ**:
- `code`: Unique location identifier (যেমন: NYC-001, WH-MAIN)
- `type`: Location এর ধরন (store, warehouse, distribution_center)
- `operating_hours`: JSON format এ daily operating schedule
- `latitude/longitude`: Map integration এবং location-based service এর জন্য

**সম্পর্ক**: 
- `companies` table এর সাথে many-to-one
- Inventory, sales, এবং purchase order এর সাথে linked

## Product Management Tables

### 3. `categories` Table
**উদ্দেশ্য**: Product এর hierarchical categorization system।

**কেন প্রয়োজন**:
- Product organization এবং navigation এর জন্য
- Search এবং filtering functionality
- Reporting এবং analytics by category

**মূল ক্ষেত্রসমূহ**:
- `parent_id`: Self-referencing for hierarchy (Electronics > Smartphones > Apple)
- `path`: Materialized path for efficient hierarchy queries
- `level`: Category depth (0 = root category)
- `slug`: URL-friendly identifier
- `custom_attributes`: Category-specific fields (JSON)

**বিশেষ বৈশিষ্ট্য**:
- Nested set model for efficient hierarchy queries
- SEO optimization fields
- Custom attributes for different category types

### 4. `brands` Table
**উদ্দেশ্য**: Product brand/manufacturer এর তথ্য।

**কেন প্রয়োজন**:
- Brand-based product organization
- Brand performance analysis
- Supplier relationship management

**মূল ক্ষেত্রসমূহ**:
- `name`: Brand name
- `slug`: URL-friendly identifier
- `logo_url`: Brand logo for display
- `contact_email/phone`: Brand representative contact

### 5. `products` Table
**উদ্দেশ্য**: Main product catalog - parent products without variants।

**কেন প্রয়োজন**:
- Central product information repository
- Product hierarchy management (parent-child for variants)
- SEO এবং marketing content management

**মূল ক্ষেত্রসমূহ**:
- `product_type`: 'simple' (no variants), 'variable' (has variants), 'bundle'
- `slug`: SEO-friendly URL identifier
- `custom_attributes`: Flexible product-specific data (JSON)
- `deleted_at`: Soft delete for data recovery

**বিশেষ বৈশিষ্ট্য**:
- Supports both simple products এবং variable products
- SEO optimization built-in
- Soft delete for data integrity

### 6. `product_variants` Table
**উদ্দেশ্য**: Individual sellable items (SKUs) - actual inventory units।

**কেন প্রয়োজন**:
- Actual inventory tracking unit
- Price এবং cost management
- Barcode এবং SKU management
- Reorder point management

**মূল ক্ষেত্রসমূহ**:
- `sku`: Stock Keeping Unit - unique inventory identifier
- `barcode`: For POS scanning
- `cost_price/selling_price`: Financial tracking
- `reorder_point`: Automatic reorder alert threshold
- `tracking_method`: 'simple', 'serialized', 'batch' - inventory tracking type

**বিশেষ বৈশিষ্ট্য**:
- Supports different inventory tracking methods
- Automatic reorder alerts
- Multi-currency support

### 7. `product_attributes` Table
**উদ্দেশ্য**: Variant attributes (color, size, style, etc.)।

**কেন প্রয়োজন**:
- Flexible variant definition
- Search এবং filtering by attributes
- Product comparison functionality

**মূল ক্ষেত্রসমূহ**:
- `attribute_name`: Type of attribute (color, size, material)
- `attribute_value`: Specific value (red, large, cotton)

### 8. `product_images` Table
**উদ্দেশ্য**: Product এবং variant images।

**কেন প্রয়োজন**:
- Visual product representation
- E-commerce functionality
- Marketing এবং catalog management

**বিশেষ বৈশিষ্ট্য**:
- Supports both product-level এবং variant-level images
- Primary image designation
- Sort ordering for image galleries

### 9. `tags` এবং `product_tags` Tables
**উদ্দেশ্য**: Flexible product tagging system।

**কেন প্রয়োজন**:
- Cross-category product grouping
- Marketing campaigns
- Advanced search functionality
- Seasonal/promotional product grouping

## Inventory Management Tables

### 10. `inventory_levels` Table
**উদ্দেশ্য**: Current stock levels for each variant at each location।

**কেন প্রয়োজন**:
- Real-time inventory tracking
- Multi-location stock management
- Available-to-sell calculation
- Inventory planning

**মূল ক্ষেত্রসমূহ**:
- `quantity_on_hand`: Physical stock count
- `quantity_reserved`: Stock allocated to pending orders
- `quantity_available`: Computed field (on_hand - reserved)
- `quantity_incoming`: Expected stock from purchase orders
- `last_counted_at`: Physical inventory audit trail

**বিশেষ বৈশিষ্ট্য**:
- Computed available quantity
- Multi-location support
- Integration with sales এবং purchase systems

### 11. `inventory_movements` Table
**উদ্দেশ্য**: All inventory transactions এবং movements এর complete audit trail।

**কেন প্রয়োজন**:
- Complete inventory audit trail
- Cost of goods sold calculation
- Inventory valuation
- Loss/theft tracking
- Regulatory compliance

**মূল ক্ষেত্রসমূহ**:
- `movement_type`: 'sale', 'purchase', 'adjustment', 'transfer', 'return'
- `quantity`: Positive for increases, negative for decreases
- `reference_type/reference_id`: Links to source transaction
- `batch_number/serial_number`: For tracked inventory
- `expiry_date`: For perishable goods

**বিশেষ বৈশিষ্ট্য**:
- Complete traceability
- Supports serialized এবং batch tracking
- Links to all transaction types

### 12. `inventory_adjustments` এবং `inventory_adjustment_items` Tables
**উদ্দেশ্য**: Manual inventory corrections এবং cycle counts।

**কেন প্রয়োজন**:
- Physical inventory reconciliation
- Damage/theft recording
- Cycle count management
- Inventory accuracy maintenance

**মূল ক্ষেত্রসমূহ**:
- `reason`: 'cycle_count', 'damage', 'theft', 'correction'
- `expected_quantity vs actual_quantity`: Variance tracking
- `value_change`: Financial impact calculation
- `approved_by/approved_at`: Approval workflow

**বিশেষ বৈশিষ্ট্য**:
- Approval workflow
- Automatic value calculation
- Audit trail for adjustments

### 13. `stock_transfers` এবং `stock_transfer_items` Tables
**উদ্দেশ্য**: Inter-location stock transfers।

**কেন প্রয়োজন**:
- Multi-location inventory balancing
- Stock redistribution
- Transfer tracking এবং approval
- In-transit inventory management

**বিশেষ বৈশিষ্ট্য**:
- Multi-stage process (requested → shipped → received)
- Quantity tracking at each stage
- Approval workflow

## POS System Tables

### 14. `sale_transactions` Table
**উদ্দেশ্য**: Point of sale transaction records।

**কেন প্রয়োজন**:
- Sales recording এবং tracking
- Revenue calculation
- Customer purchase history
- Tax reporting
- Payment reconciliation

**মূল ক্ষেত্রসমূহ**:
- `transaction_number`: Unique sale identifier
- `terminal_id`: POS terminal tracking
- `payment_method`: Payment type tracking
- `payment_reference`: External payment gateway reference
- `subtotal/tax_amount/total_amount`: Financial breakdown

**বিশেষ বৈশিষ্ট্য**:
- Multi-payment method support
- Tax calculation integration
- Receipt generation support

### 15. `sale_transaction_items` Table
**উদ্দেশ্য**: Individual items within a sale transaction।

**কেন প্রয়োজন**:
- Detailed sales analysis
- Product performance tracking
- Inventory deduction
- Return/exchange processing

**মূল ক্ষেত্রসমূহ**:
- `unit_price`: Price at time of sale
- `discount_amount`: Item-level discounts
- `tax_rate/tax_amount`: Tax calculation
- `serial_numbers`: For serialized items

### 16. `returns_refunds` এবং `return_refund_items` Tables
**উদ্দেশ্য**: Product returns এবং refunds।

**কেন প্রয়োজন**:
- Customer service management
- Inventory restoration
- Financial reconciliation
- Return policy enforcement

**বিশেষ বৈশিষ্ট্য**:
- Links to original transaction
- Condition tracking
- Restockable flag
- Approval workflow

## Supplier Management Tables

### 17. `suppliers` Table
**উদ্দেশ্য**: Supplier/vendor information।

**কেন প্রয়োজন**:
- Vendor relationship management
- Purchase order processing
- Payment terms tracking
- Supplier performance evaluation

**মূল ক্ষেত্রসমূহ**:
- `code`: Internal supplier identifier
- `payment_terms`: Standard payment terms
- `rating`: Performance rating (1-5)
- `status`: Active/inactive/blocked

### 18. `purchase_orders` এবং `purchase_order_items` Tables
**উদ্দেশ্য**: Purchase orders to suppliers।

**কেন প্রয়োজন**:
- Procurement management
- Inventory replenishment
- Cost tracking
- Supplier communication

**বিশেষ বৈশিষ্ট্য**:
- Multi-stage status tracking
- Expected vs actual delivery dates
- Partial receiving support
- Approval workflow

### 19. `goods_receipts` এবং `goods_receipt_items` Tables
**উদ্দেশ্য**: Receiving goods from suppliers।

**কেন প্রয়োজন**:
- Inventory receiving process
- Quality control
- Purchase order completion
- Inventory valuation

**বিশেষ বৈশিষ্ট্য**:
- Batch এবং expiry date tracking
- Condition assessment
- Links to purchase orders

## User Management Tables

### 20. `users` Table
**উদ্দেশ্য**: System users (employees, managers, admins)।

**কেন প্রয়োজন**:
- Access control
- Audit trail
- User activity tracking
- Security management

**বিশেষ বৈশিষ্ট্য**:
- Password security
- Login attempt tracking
- Account locking mechanism
- Email verification

### 21. `roles` এবং `user_roles` Tables
**উদ্দেশ্য**: Role-based access control।

**কেন প্রয়োজন**:
- Permission management
- Security control
- User privilege assignment
- Compliance requirements

**বিশেষ বৈশিষ্ট্য**:
- JSON-based permissions
- Many-to-many user-role relationship
- System role designation

### 22. `customers` Table
**উদ্দেশ্য**: Customer information for sales এবং loyalty।

**কেন প্রয়োজন**:
- Customer relationship management
- Loyalty program
- Sales analysis
- Marketing campaigns

**বিশেষ বৈশিষ্ট্য**:
- Loyalty points tracking
- Purchase history summary
- Customer lifetime value calculation

## Analytics & Reporting Tables

### 23. `analytics_events` Table
**উদ্দেশ্য**: Event tracking for analytics এবং reporting।

**কেন প্রয়োজন**:
- Business intelligence
- User behavior analysis
- Performance monitoring
- Trend analysis

**বিশেষ বৈশিষ্ট্য**:
- Flexible event data structure (JSON)
- Session tracking
- IP এবং user agent logging

### 24. `reports` Table
**উদ্দেশ্য**: Saved reports এবং report templates।

**কেন প্রয়োজন**:
- Report management
- Automated reporting
- Template sharing
- Report scheduling

**বিশেষ বৈশিষ্ট্য**:
- JSON-based query configuration
- Schedule configuration
- Template system

## System Configuration Tables

### 25. `system_settings` Table
**উদ্দেশ্য**: System-wide configuration settings।

**কেন প্রয়োজন**:
- Application configuration
- Feature toggles
- Business rule parameters
- Integration settings

**বিশেষ বৈশিষ্ট্য**:
- Encrypted sensitive settings
- Type-specific value handling
- Company-specific overrides

### 26. `audit_logs` Table
**উদ্দেশ্য**: System audit trail for security এবং compliance।

**কেন প্রয়োজন**:
- Security monitoring
- Compliance requirements
- Change tracking
- Forensic analysis

**বিশেষ বৈশিষ্ট্য**:
- Before/after value tracking
- User activity logging
- IP এবং user agent tracking

### 27. `notifications` Table
**উদ্দেশ্য**: System notifications এবং alerts।

**কেন প্রয়োজন**:
- User communication
- System alerts
- Business process notifications
- Task management

**বিশেষ বৈশিষ্ট্য**:
- Read/unread tracking
- Expiration dates
- Rich notification data (JSON)

## Table Relationships Summary

### Primary Relationships:

1. **Company-Centric Design**:
   - `companies` → All major tables (multi-tenant isolation)

2. **Product Hierarchy**:
   - `products` → `product_variants` (one-to-many)
   - `product_variants` → `product_attributes` (one-to-many)
   - `products` → `categories` (many-to-one)
   - `products` → `brands` (many-to-one)

3. **Inventory Flow**:
   - `product_variants` → `inventory_levels` (one-to-many by location)
   - `inventory_levels` ← `inventory_movements` (audit trail)

4. **Sales Process**:
   - `sale_transactions` → `sale_transaction_items` (one-to-many)
   - `sale_transaction_items` → `product_variants` (many-to-one)
   - `customers` → `sale_transactions` (one-to-many)

5. **Procurement Process**:
   - `suppliers` → `purchase_orders` (one-to-many)
   - `purchase_orders` → `purchase_order_items` (one-to-many)
   - `purchase_orders` → `goods_receipts` (one-to-many)

6. **User Management**:
   - `users` ↔ `roles` (many-to-many through `user_roles`)
   - `users` → Activity tracking in all tables

### Data Flow Patterns:

1. **Inventory Updates**:
   - Purchase → Goods Receipt → Inventory Movement → Inventory Level Update
   - Sale → Transaction → Inventory Movement → Inventory Level Update

2. **Financial Tracking**:
   - Purchase Orders → Cost Tracking
   - Sales Transactions → Revenue Tracking
   - Inventory Movements → COGS Calculation

3. **Audit Trail**:
   - All major operations → Audit Logs
   - User actions → Activity tracking
   - Data changes → Before/after logging

এই database design multi-tenant, scalable, এবং comprehensive inventory management system এর জন্য optimized। প্রতিটি table specific business requirement address করে এবং proper relationships maintain করে data integrity নিশ্চিত করে।