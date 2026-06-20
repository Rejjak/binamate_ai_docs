# Products Module

## Overview

The Products Module is responsible for managing inventory within Binamate. It allows users to add, edit, delete, search, and organize products. Products can later be added to the shopping cart and sold through the billing system.

---

# Purpose

The Products Module helps users:

- Maintain inventory records.
- Track stock quantities.
- Organize products by category and brand.
- Define selling prices.
- Manage special prices.
- Quickly add products to the cart.

---

# Product List

The Product List displays all available products.

Each product contains:

- Serial Number
- Product Name
- Stock Quantity
- Category
- Brand
- Model
- Price
- Special Price
- Actions

---

# Product Information

## Product Name

The name used to identify the product.

Example:

- Wire
- Bulb
- Switch

---

## Stock

Represents the available quantity of the product.

Example:

```
Wire → 2
Bulb → 27
Switch → 48
```

Stock automatically decreases when products are sold.

---

## Category

Groups products into logical sections.

Examples:

- Switches
- Electronics
- Accessories

Categories are managed through the Categories Module.

---

## Brand

Identifies the manufacturer or supplier.

Examples:

- Havells
- Anchor
- ABC

Brands are managed through the Brands Module.

---

## Model

Represents model number or variation.

Examples:

- 12121
- ASD123
- Standard

---

## Price

Normal selling price.

Example:

```
₹50
```

---

## Special Price

Alternative selling price.

Example:

```
Normal Price = ₹50
Special Price = ₹47
```

Special prices can be enabled or disabled in Product Settings.

---

# Actions

Each product contains several actions.

---

## Edit Product

Purpose:

Modify existing product information.

Editable fields:

- Product Name
- Stock
- Category
- Brand
- Model
- Price
- Special Price

---

## Delete Product

Purpose:

Remove a product permanently.

Warning:

Deleting a product cannot be undone.

---

## Add to Cart

Purpose:

Quickly send the product to the billing cart.

This saves time during checkout.

---

# Add New Product

## Steps

1. Open Products.
2. Click **Add New**.
3. Enter:

- Product Name
- Category
- Brand
- Model
- Stock Quantity
- Price
- Special Price

4. Save the product.

---

# Refresh Product List

The Refresh button reloads inventory information from the database.

Use Refresh when:

- New products have been added.
- Stock values appear outdated.
- Changes are not immediately visible.

---

# Search Products

The search box allows users to locate products quickly.

Search may work with:

- Product Name
- Brand
- Category
- Model

Example:

```
Search: Wire
```

Displays matching products.

---

# Stock Management

Stock quantity decreases automatically after sales.

---

## Example

Initial stock:

```
Bulb = 27
```

Customer purchases:

```
3 Bulbs
```

Remaining stock:

```
24
```

---

# Product Views

Binamate supports two product display modes.

---

## List View

Products appear in rows.

Suitable for:

- Large inventories.
- Detailed information.

---

## Grid View

Products appear as cards.

Suitable for:

- Visual browsing.
- Small inventories.

---

# Product Workflow

```
Add Product
      ↓
Store Product
      ↓
Display In Product List
      ↓
Add To Cart
      ↓
Generate Invoice
      ↓
Stock Quantity Reduced
```

---

# Common Problems

---

## Product Not Appearing

### Cause

Product was not saved.

### Solution

Refresh the product list.

---

## Stock Quantity Incorrect

### Cause

Database inconsistency.

### Solution

Edit the product and correct stock values.

---

## Unable To Add Product

### Cause

Required information missing.

### Solution

Fill:

- Product Name
- Category
- Brand
- Price

---

## Product Search Not Working

### Cause

Incorrect search keyword.

### Solution

Search by:

- Product name
- Brand
- Category
- Model

---

## Cannot Add Product To Cart

### Cause

Product stock may be zero.

### Solution

Increase stock quantity.

---

# Best Practices

### Use Categories

Organize products properly.

---

### Use Brands

Helps customers identify products.

---

### Maintain Accurate Stock

Prevents selling unavailable items.

---

### Enable Special Price Carefully

Useful for discounts and promotions.

---

### Review Inventory Regularly

Prevents stock shortages.

---

# Frequently Asked Questions

---

## What is Special Price?

Special Price is an alternative selling price.

Example:

```
Normal Price = ₹100
Special Price = ₹90
```

---

## Can I edit products later?

Yes.

Use the Edit action.

---

## Can deleted products be recovered?

No.

Deletion is permanent unless database backup is restored.

---

## Does stock decrease automatically?

Yes.

Stock is updated after each completed sale.

---

## Can products belong to categories?

Yes.

Products can be grouped into categories.

---

## Can products have brands?

Yes.

Every product may belong to a brand.
