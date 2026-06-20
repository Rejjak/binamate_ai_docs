# Binamate Complete System Overview

---

# Introduction

Binamate is a Windows-based Store Management System designed to help businesses manage products, inventory, customers, sales, invoices, and application settings.

The system is built around several interconnected modules that work together to provide a complete billing and inventory solution.

---

# System Architecture

```
Login
   ↓
Dashboard
   ↓
Products
   ↓
Cart
   ↓
Checkout
   ↓
Invoice Generation
   ↓
Sales History
   ↓
Reports & Statistics
```

---

# Main Modules

Binamate consists of the following modules:

1. Login
2. Dashboard
3. Products
4. Categories
5. Brands
6. Cart and Billing
7. Sales History
8. Settings
9. Company Details
10. Owner Details
11. Password Management
12. Invoice Settings
13. Product Settings
14. Cart Settings
15. Theme Settings
16. License Activation
17. Backup and Restore
18. AI Assistant
19. Troubleshooting
20. FAQ

---

# Authentication Flow

```
Application Start
      ↓
Login Screen
      ↓
Password Verification
      ↓
Dashboard Access
```

---

# Dashboard

## Purpose

Provides quick access to business statistics.

---

## Displays

### Today's Sales

Daily revenue.

---

### Monthly Sales

Current month revenue.

---

### Yearly Sales

Current year revenue.

---

### Daily Chart

Sales trend by day.

---

### Monthly Chart

Sales trend by month.

---

# Inventory System

Inventory consists of:

```
Categories
      ↓
Brands
      ↓
Products
      ↓
Stock
```

---

# Categories

Purpose:

Organize products.

Examples:

- Electronics
- Accessories
- General

---

# Brands

Purpose:

Organize manufacturers.

Examples:

- Havells
- Anchor
- Philips

---

# Products

Every product contains:

- Name
- Category
- Brand
- Model
- Stock
- Price
- Special Price

---

# Product Lifecycle

```
Add Product
      ↓
Store Product
      ↓
Display Product
      ↓
Add To Cart
      ↓
Sell Product
      ↓
Reduce Stock
```

---

# Cart System

Cart contains:

- Products
- Quantity
- Price
- Amount
- Discount
- Tax
- Total

---

# Customer Information

Optional fields:

- Customer Name
- Phone Number
- Address

---

# Billing Workflow

```
Product
      ↓
Cart
      ↓
Customer Details
      ↓
Discount
      ↓
Tax
      ↓
Checkout
      ↓
Invoice
```

---

# Invoice Generation

Invoices contain:

### Company Information

- Shop name
- Address

---

### Customer Information

- Name
- Phone number
- Address

---

### Product Details

- Product name
- Quantity
- Rate
- Amount

---

### Totals

- Subtotal
- Discount
- GST
- Grand Total

---

# Invoice Customization

Supported:

- Watermark
- Bottom Banner

---

# Sales History

Stores:

- Invoice numbers
- Dates
- Customers
- Revenue

---

# Sales Lifecycle

```
Checkout
      ↓
Generate Invoice
      ↓
Save Sale
      ↓
Update Dashboard
      ↓
Allow Reprinting
```

---

# Settings Hierarchy

```
Settings
│
├── Company Details
├── Owner Details
├── Change Password
├── Invoice Settings
├── Product Settings
├── Cart Settings
├── Theme Settings
├── Activate Application
├── Export Database
├── Import Database
└── Logout
```

---

# Company Details

Stores:

- Shop Name
- Address Line 1
- Address Line 2

Used for:

- Invoices
- Receipts

---

# Owner Details

Stores:

- Name
- Email
- WhatsApp Number
- Profile Picture

---

# Password Management

Contains:

- Old Password
- New Password
- Confirm Password
- Password Hint

---

# Product Settings

Controls:

- Special Price
- List View
- Grid View

---

# Cart Settings

Controls:

- Discount
- GST

---

# Theme Settings

Available themes:

- Dark
- Navy
- Pink
- Teal

---

# License Management

Controls:

- Activation
- Renewal
- Subscription plans

---

# Subscription Plans

Monthly:

₹245/month

Semi-Annual:

₹990 / 6 months

Lifetime:

₹4990

---

# License Restrictions

Expired license:

- Invoice printing disabled.
- Customer limit = 50.

---

# Backup System

Supports:

### Export Database

Create backup.

---

### Import Database

Restore backup.

---

# Backup Workflow

```
Export Database
      ↓
Backup File
      ↓
Storage
      ↓
Import Database
      ↓
Recovery
```

---

# AI Assistant

Provides help for:

- Products
- Billing
- Settings
- Backup
- License
- Troubleshooting

---

# Data Flow

```
Product
      ↓
Cart
      ↓
Invoice
      ↓
Sales History
      ↓
Dashboard Statistics
```

---

# Dashboard Dependency

Dashboard values come from:

```
Sales History
```

Deleting sales records affects statistics.

---

# Stock Dependency

Stock changes after checkout.

```
Sale
      ↓
Reduce Stock
```

---

# Common User Problems

## Cannot Login

Cause:

Wrong password.

---

## Product Missing

Cause:

Not saved or deleted.

---

## Wrong Total

Cause:

Tax or discount issue.

---

## Invoice Printing Fails

Cause:

License expired.

---

## Dashboard Empty

Cause:

No sales records.

---

## Theme Not Changing

Cause:

Restart required.

---

## Data Lost

Cause:

Missing backup.

---

# Recovery Workflow

```
Problem
      ↓
Locate Backup
      ↓
Import Database
      ↓
Restart Application
      ↓
Resume Business
```

---

# Best Practices

### Maintain Backups

Daily backups recommended.

---

### Verify Company Details

Required for professional invoices.

---

### Use Strong Passwords

Improves security.

---

### Monitor Stock

Avoid shortages.

---

### Renew License Early

Prevents interruptions.

---

### Test Invoices

Ensure correct totals.

---

# Module Relationships

```
Login
 ↓
Dashboard
 ↓
Products
 ↓
Cart
 ↓
Sales History
 ↓
Reports
```

```
Products
 ↑
Categories
 ↑
Brands
```

```
Settings
│
├── Company Details
├── Owner Details
├── Password
├── Invoice
├── Product
├── Cart
├── Theme
├── License
└── Backup
```