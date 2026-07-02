# Database Schema (User)

The current planned database schema is an initial Version and focuses on the basic requirements needed for user management and authentication.

## User Table

The main entity is the User table, which is used for the login and authentication process. It stores the essential information required to uniquely identify users and enable secure access to the system (e.g., email and password hash).

## Purpose

The User table is the foundation for:

* User registration
* Login / authentication
* Basic identity management within the application

This schema is intentionally kept minimal and should be considered a first version. Future extensions are planned, such as relations to other entities (e.g., orders or carts).

```
CREATE TABLE user (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    "createdAt" TIMESTAMP NOT NULL DEFAULT NOW(),
    "updatedAt" TIMESTAMP NOT NULL DEFAULT NOW()
);
```

# Database Schema for Products
The Schema is split in 3 Parts:
- products 
- tags
- product_tags (PK := Combination from product_id and tag_id)

## products-Table
Stores product information.

## tags-Table
Saves tags (categories, labels) for products.

## product_tags-table
Relationship table for products and tags.

## Purpose
- Product Search: Quick search by name
- Inventory Management: Check inventory (stock_quantity).
- Price Comparison: Sort products by price
- Tag Management: Link products to tags and filter by tags.

## Schema
<Bild einfügen>
```SQL
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    description TEXT,
    brand TEXT,
    manufacturer_part_number TEXT,
    price TEXT NOT NULL,
    currency CHAR(3) NOT NULL DEFAULT 'EUR',
    stock_quantity INTEGER NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE tags (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    slug TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE product_tags (
    product_id BIGINT NOT NULL,
    tag_id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (product_id, tag_id),
    CONSTRAINT fk_product_tags_product
        FOREIGN KEY (product_id)
        REFERENCES products (id)
        ON DELETE CASCADE,
    CONSTRAINT fk_product_tags_tag
        FOREIGN KEY (tag_id)
        REFERENCES tags (id)
        ON DELETE CASCADE
);

CREATE INDEX idx_products_name ON products (name);
CREATE INDEX idx_products_brand ON products (brand);
CREATE INDEX idx_products_category ON products (category);
CREATE INDEX idx_product_tags_tag_id ON product_tags (tag_id);

CREATE INDEX idx_tags_name_trgm
    ON tags
    USING GIN (name gin_trgm_ops);

CREATE INDEX idx_products_name_trgm
    ON products
    USING GIN (name gin_trgm_ops);

CREATE INDEX idx_products_description_trgm
    ON products
    USING GIN (description gin_trgm_ops);
```