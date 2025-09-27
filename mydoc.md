# Product Creation Flow & Database Design
## Large Inventory Management System

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Product Creation Workflow](#product-creation-workflow)
   - [Step 1: Category Selection](#step-1-category-selection)
   - [Step 2: Subcategory Selection](#step-2-subcategory-selection)
   - [Step 3: Product Type Selection](#step-3-product-type-selection)
   - [Step 4: Product Information](#step-4-product-information)
   - [Step 5: Image Upload](#step-5-image-upload)
   - [Step 6: Product Variants](#step-6-product-variants)
   - [Step 7: Stock & Inventory](#step-7-stock--inventory)
3. [Database Schema](#database-schema)
   - [Core Tables](#core-tables)
   - [Product Tables](#product-tables)
   - [Inventory Tables](#inventory-tables)
   - [Tagging System](#tagging-system)
4. [Implementation Notes](#implementation-notes)

---

## 🎯 Overview

This document outlines the complete product creation workflow and database design for a large-scale inventory management system. The system supports:

- **Multi-level categorization** (Category → Subcategory → Product Type)
- **User-specific custom categories** alongside system defaults
- **Product variants** with individual SKUs and pricing
- **Multi-image support** with main image designation
- **Flexible tagging system** for enhanced search capabilities
- **Multi-warehouse inventory tracking**

---

## 🔄 Product Creation Workflow

### Step 1: Category Selection

**Frontend Component:** Category Dropdown

#### Default Categories
- Electronics
- Clothing  
- Furniture
- Other

#### Logic Flow

**Default Category Selection:**
- User selects from predefined categories (Electronics, Clothing, Furniture)
- System proceeds to subcategory selection

**Custom Category Creation:**
- User selects "Other" → Input field appears
- Placeholder: *"Enter a new category name..."*
- User enters custom category name
- Backend saves category with user reference
- Future "Other" selections show user's created categories

#### UX Guidelines
- ✅ Input field starts empty on page load
- ✅ Clear placeholder text for guidance
- ✅ Instant dropdown updates after category creation
- ✅ User-created categories are private to creator

#### Category Types
| Type | Visibility | Created By |
|------|------------|------------|
| **Default** | All users | System |
| **User-specific** | Creator only | Individual users |

---

### Step 2: Subcategory Selection

**Frontend Component:** Subcategory Dropdown (conditionally enabled)

#### Logic Flow

**Default Category Subcategories:**
- Example: Electronics → Mobile Phones, Laptops, Cameras
- Predefined subcategories load automatically

**User-Created Category Subcategories:**
- If subcategories exist → Display in dropdown
- If none exist → Show "Other / Create new subcategory..." option

**New Subcategory Creation:**
- Input field: *"Enter a new subcategory name..."*
- Submit saves to backend with user reference
- Dropdown updates instantly

#### UX Guidelines
- ✅ Subcategory dropdown disabled until category selected
- ✅ Show helpful message: *"No subcategories yet. Create one below 👇"*
- ✅ User-created subcategories remain private

---

### Step 3: Product Type Selection

**Frontend Component:** Product Type Dropdown (enabled after subcategory)

#### Examples
| Category | Subcategory | Product Types |
|----------|-------------|---------------|
| Electronics | Mobile Phones | Smartphone, Feature Phone, Foldable |
| Clothing | Shirts | Formal, Casual, Polo |

#### Logic Flow
- System loads existing product types for selected subcategory
- If no product types exist → "Other" option for custom creation
- User can create new product types following same pattern

---

### Step 4: Product Information

**Frontend Component:** Product Information Form

#### Required Fields
| Field | Example | Validation |
|-------|---------|------------|
| **Product Name** | iPhone 15 Pro Max | Required, max 255 chars |
| **SKU/Product Code** | IPH15PM-256-BLU | Required, unique |
| **Description** | Latest iPhone model | Character limit |
| **Price** | $1,199.00 | Required, > 0 |

#### Optional Fields
| Field | Purpose | Validation |
|-------|---------|------------|
| **Cost Price** | Profit calculation | > 0 if provided |
| **Discount Price** | Promotional pricing | < regular price |
| **Exclusive Price** | Premium member pricing | Custom validation |
| **Tags** | Search keywords | Comma-separated |
| **Brand** | Product manufacturer | Optional text |

#### UX Guidelines
- ✅ Real-time validation with inline error messages
- ✅ Price fields accept only positive numbers
- ✅ SKU uniqueness validation
- ✅ Character counters for text fields

---

### Step 5: Image Upload

**Frontend Component:** Image Upload Interface

#### Workflow
1. **Main Image Selection** (Required)
   - Must designate one image as primary
   - Used for product previews and listings

2. **Additional Images** (Optional)
   - Gallery images for detailed product views
   - Drag & drop support
   - Preview before upload

#### Validation Rules
- **File Types:** JPG, PNG only
- **File Size:** Maximum 5MB per image
- **Image Count:** 1 main + up to 10 additional

#### UX Guidelines
- ✅ Thumbnail previews with clear main image indicator
- ✅ Drag & drop with visual feedback
- ✅ Progress indicators during upload
- ✅ Error handling for invalid files

---

### Step 6: Product Variants (Optional)

**Frontend Component:** Dynamic Variant Builder

#### Workflow
- User can add/remove variant combinations
- Each variant can have unique SKU, price, and stock
- Examples: Color (Red, Blue), Size (S, M, L)

#### Variant Properties
| Property | Required | Notes |
|----------|----------|-------|
| **Name** | Yes | e.g., "Red - Large" |
| **SKU** | Optional | Unique if provided |
| **Price** | Optional | Overrides base price |
| **Stock** | Yes | Individual inventory tracking |

#### UX Guidelines
- ✅ "+ Add Variant" button for dynamic addition
- ✅ Inline validation for each variant
- ✅ Option to skip if no variants needed
- ✅ Bulk actions for similar variants

---

### Step 7: Stock & Inventory

**Frontend Component:** Inventory Management Form

#### Fields
| Field | Purpose | Required |
|-------|---------|----------|
| **Quantity** | Current stock level | Yes |
| **Minimum Alert** | Low stock threshold | Optional |
| **Warehouse/Location** | Storage location | Optional |

#### Logic
- Stock tracking per product/variant
- Multi-warehouse support
- Automatic low-stock alerts
- Integration with inventory movements

---

## 🗄️ Database Schema

### Core Tables

#### 1. Users Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Purpose:** Store all system users with authentication and role information.

#### 2. Categories Table
```sql
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    is_default BOOLEAN DEFAULT FALSE,
    created_by INT REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(name, created_by)
);
```

**Key Features:**
- ✅ System default categories (`is_default = true`, `created_by = null`)
- ✅ User-specific categories with creator isolation
- ✅ Prevents duplicate names per user

Purpose / Logic

Top-level grouping: Products ke boro boro category te divide kora, jate easy browse & filter kora jay.

Example: Electronics, Clothing, Furniture

Default vs User-specific:

Default: System-provided, all users see them.

User-specific: Only creator user dekhe; isolate multi-user data.

Scalability:

New categories add kora easy, indexable for fast queries.

Edge Cases:

Duplicate names same user er jonno avoid korte hobe → unique index (name, created_by)

Default categories: created_by = null

#### 3. Subcategories Table
```sql
CREATE TABLE subcategories (
    id SERIAL PRIMARY KEY,
    category_id INT REFERENCES categories(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    created_by INT REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(category_id, name, created_by)
);
```

Purpose / Logic

Second-level grouping: Products ke sub-level e organize kora → better filtering & navigation.

Example: Electronics → Mobile Phones, Laptops, Cameras

User-specific subcategories:

If category is user-specific, subcategories also user-specific

Avoid conflicts between different users’ custom subcategories

Edge Cases:

If category has no subcategories → show “Other / Create new subcategory”

Validate duplicates (category_id, name, created_by)

Example
id	category_id	name	created_by
1	1	Mobile Phones	null
2	1	Laptops	null
3	2	Gadgets Phones	5

Default subcategories: created_by = null

User 5 er custom subcategory: Gadgets Phones

#### 4. Product Types Table
```sql
CREATE TABLE product_types (
    id SERIAL PRIMARY KEY,
    subcategory_id INT REFERENCES subcategories(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    created_by INT REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(subcategory_id, name, created_by)
);
```

### Product Tables

#### 5. Products Table
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    category_id INT REFERENCES categories(id),
    subcategory_id INT REFERENCES subcategories(id),
    product_type_id INT REFERENCES product_types(id),
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    price NUMERIC(12,2) NOT NULL,
    cost_price NUMERIC(12,2),
    discount_price NUMERIC(12,2),
    exclusive_price NUMERIC(12,2),
    brand VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### 6. Product Variants Table
```sql
CREATE TABLE product_variants (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    sku VARCHAR(100) UNIQUE,
    price NUMERIC(12,2),
    stock_quantity INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### 7. Product Images Table
```sql
CREATE TABLE product_images (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id) ON DELETE CASCADE,
    url TEXT NOT NULL,
    is_main BOOLEAN DEFAULT FALSE,
    position INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Inventory Tables

#### 8. Inventory Table
```sql
CREATE TABLE inventory (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id) ON DELETE CASCADE,
    warehouse VARCHAR(100),
    quantity INT DEFAULT 0,
    min_stock_alert INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT NOW()
);
```

### Tagging System

#### 9. Tags Table
```sql
CREATE TABLE tags (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);
```

Purpose / Logic:

Tags holo keywords jeigula product ke describe kore.

Eg: Product = “Red T-shirt”, tags = Red, Cotton, Summer.

Tags separate table e rakha hoy, karon ekoi tag multiple product e use hote pare, ar ekta product multiple tags pabe.

Eita normalization maintain kore, duplicate text avoid kore, r search query ke fast kore.

Use Case / Benefits:

Search Filter: Users “Red” tag search korle automatically oi tag diye linked product gulo fetch hobe.

Scalability: Large product database e easily manage kora jay, karon tag er ekta master list ache.

Consistency: Duplicate tag names avoid kora jay.

#### 10. Product Tags Table
```sql
CREATE TABLE product_tags (
    product_id INT REFERENCES products(id) ON DELETE CASCADE,
    tag_id INT REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, tag_id)
);
```

**Benefits:**
- ✅ **Flexible Search & Filtering:** Tag-based product discovery
- ✅ **Data Normalization:** Eliminates tag text duplication  
- ✅ **Scalability:** Efficient for millions of products
- ✅ **Many-to-Many Relationship:** Products ↔ Tags mapping

---

## 📝 Implementation Notes

### Data Integrity
- All foreign key constraints ensure referential integrity
- Unique constraints prevent duplicate entries
- Cascade deletes maintain data consistency

### Performance Considerations
- Index on frequently queried columns (SKU, category relationships)
- Separate tables for variants and images optimize queries
- Tag normalization improves search performance

### Scalability Features
- User-specific categories prevent data conflicts
- Modular design supports easy feature additions
- Warehouse support enables multi-location inventory

### Security
- User isolation for custom categories/subcategories/product types
- Password hashing for user authentication
- Role-based access control ready

---

*This document serves as the foundation for implementing a robust, scalable inventory management system with comprehensive product creation workflows.*


