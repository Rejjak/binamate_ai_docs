# Sales History Module

## Overview

The Sales History Module stores and manages all completed transactions within Binamate. Every invoice generated through the Cart and Billing module is automatically recorded here.

This module provides access to previous sales, customer details, invoice information, and receipt reprinting.

---

# Purpose

The Sales History Module helps users:

- View previous invoices.
- Track customer purchases.
- Monitor revenue.
- Reprint receipts.
- Verify transactions.
- Maintain historical records.

---

# Components

Each sales record contains:

- Invoice Number
- Customer Name
- Phone Number
- Bill Type
- Total Amount
- Date
- Time
- Actions

---

# Invoice Number

## Description

Every completed transaction receives a unique invoice number.

Example:

```
INV-001
INV-002
INV-003
```

---

## Purpose

Invoice numbers help:

- Identify transactions.
- Search previous sales.
- Reprint receipts.
- Track revenue.

---

# Customer Information

Sales records may include:

### Customer Name

Example:

```
John Doe
```

---

### Phone Number

Example:

```
9876543210
```

---

### Address

Customer information is stored for future reference.

---

# Bill Type

The bill type indicates how the invoice was created.

Examples:

- Retail
- Standard Bill
- Customer Bill

---

# Date and Time

Each transaction stores:

- Date
- Time

Example:

```
20 June 2026
11:30 AM
```

---

# Total Amount

Displays the final amount paid by the customer.

Example:

```
₹560
```

---

# Reprint Receipt

## Purpose

Allows users to print old invoices again.

---

## Steps

1. Open Sales History.
2. Locate the invoice.
3. Click:

```
Print Receipt
```

4. The receipt will be generated again.

---

# Delete Sale Record

## Purpose

Removes a sales entry.

---

## Warning

Deleting a sale may affect:

- Reports
- Dashboard statistics
- Revenue calculations

Deletion should only be performed when necessary.

---

# Sales Workflow

```
Checkout
      ↓
Generate Invoice
      ↓
Save Transaction
      ↓
Store Customer Information
      ↓
Update Dashboard
      ↓
Allow Receipt Reprinting
```

---

# Search Sales

Users can search sales using:

- Invoice Number
- Customer Name
- Phone Number
- Date

---

# Revenue Tracking

Sales history contributes to:

### Today's Sales

Displayed on Dashboard.

---

### Monthly Sales

Used for monthly statistics.

---

### Yearly Sales

Used for yearly reports.

---

# Automatic Operations

Whenever checkout is completed, Binamate automatically:

- Generates invoice number.
- Saves customer details.
- Stores total amount.
- Records date and time.
- Updates dashboard statistics.
- Makes receipt available for printing.

---

# Common Problems

---

## Invoice Not Found

### Cause

Invoice number entered incorrectly.

### Solution

Search again using the correct invoice number.

---

## Receipt Cannot Be Printed

### Cause

License may have expired.

### Solution

Renew the software license.

---

## Sales Record Missing

### Cause

Database corruption.

### Solution

Restore database from backup.

---

## Wrong Total Amount

### Cause

Incorrect tax or discount during checkout.

### Solution

Review the invoice details.

---

## Dashboard Statistics Incorrect

### Cause

Sales records were deleted.

### Solution

Restore deleted records from backup.

---

# Best Practices

### Keep Sales History Intact

Avoid deleting records unnecessarily.

---

### Backup Database Regularly

Prevents loss of historical data.

---

### Verify Customer Information

Correct customer data improves service quality.

---

### Use Invoice Numbers

Invoice numbers simplify tracking and troubleshooting.

---

# Frequently Asked Questions

---

## Can old receipts be printed again?

Yes.

Use:

```
Sales History → Print Receipt
```

---

## Can invoices be deleted?

Yes.

However, deletion is permanent unless a backup is restored.

---

## Are customer details stored?

Yes.

Customer information is saved with each transaction.

---

## Can I search invoices?

Yes.

Search can be performed using:

- Invoice Number
- Customer Name
- Phone Number
- Date

---

## Does Sales History affect Dashboard statistics?

Yes.

Dashboard sales values are calculated from sales records.

---

## What happens if a sales record is deleted?

Revenue statistics may change, and the record cannot be recovered without a database backup.