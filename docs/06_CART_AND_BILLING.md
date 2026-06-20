# Cart and Billing Module

## Overview

The Cart and Billing Module is responsible for processing sales and generating invoices. It allows users to add products to the cart, manage customer information, calculate totals, apply taxes and discounts, and complete transactions.

This module serves as the core sales engine of Binamate.

---

# Purpose

The Cart Module helps users:

- Create invoices.
- Manage customer information.
- Add products quickly.
- Calculate totals automatically.
- Apply discounts and taxes.
- Generate receipts.
- Update inventory after sales.

---

# Components

The Cart page contains:

- Customer Information
- Product List
- Quantity Controls
- Price Information
- Tax Settings
- Discount Settings
- Grand Total
- Checkout Button
- Clear Cart Button

---

# Customer Information

Before checkout, customer details can be entered.

### Customer Name

Example:

```
John Doe
```

Purpose:

Helps identify the customer associated with a sale.

---

### Phone Number

Example:

```
9876543210
```

Purpose:

Useful for customer records and future reference.

---

### Address

Example:

```
Mumbai, India
```

Purpose:

Stores customer address information.

---

# Adding Products

Products can be added:

### From Products Module

Click:

```
Add To Cart
```

or

### Directly from Product Cards

The selected product appears inside the cart.

---

# Product Information

Each cart item contains:

- Product Name
- Quantity
- Rate
- Amount

---

## Quantity

Represents the number of units purchased.

Example:

```
Bulb × 3
```

---

## Rate

Selling price of one unit.

Example:

```
₹50
```

---

## Amount

Automatically calculated.

Formula:

```
Amount = Quantity × Rate
```

Example:

```
3 × ₹50 = ₹150
```

---

# Subtotal

Represents the sum of all item amounts.

Formula:

```
Subtotal = Sum of all product amounts
```

---

# Discount

A discount percentage may be applied.

Example:

```
Discount = 10%
```

Formula:

```
Discount Amount = Subtotal × Discount %
```

---

# Tax (GST)

Tax percentage may be configured.

Example:

```
Tax = 18%
```

Formula:

```
Tax Amount = Subtotal × Tax %
```

---

# Grand Total

Final amount payable by the customer.

Formula:

```
Grand Total =
Subtotal
+ Tax Amount
- Discount Amount
```

---

# Checkout

## Purpose

Completes the sale.

---

## Steps

1. Add products.
2. Enter customer details.
3. Verify quantities.
4. Apply discount if necessary.
5. Apply tax.
6. Click:

```
Checkout
```

7. Invoice is generated.

---

# Invoice Generation

After checkout:

- Invoice number is created.
- Sale is stored in database.
- Stock quantity decreases automatically.
- Receipt becomes available.

---

# Stock Update

Example:

Before sale:

```
Bulb = 25
```

Customer buys:

```
3 Bulbs
```

After checkout:

```
Bulb = 22
```

---

# Clear Cart

Purpose:

Removes all products from the cart.

Use when:

- Wrong items were added.
- Customer cancels purchase.

---

# Cart Workflow

```
Add Product
      ↓
Adjust Quantity
      ↓
Enter Customer Information
      ↓
Apply Discount
      ↓
Apply Tax
      ↓
Checkout
      ↓
Generate Invoice
      ↓
Update Stock
      ↓
Save Sale History
```

---

# Automatic Operations

Checkout automatically:

- Generates invoice number.
- Stores customer details.
- Updates inventory.
- Saves sales history.
- Creates receipt.

---

# Common Problems

---

## Product Not Added

### Cause

Product stock may be zero.

### Solution

Increase stock quantity.

---

## Wrong Total Amount

### Cause

Incorrect quantity or tax.

### Solution

Verify:

- Quantity
- Price
- Tax %
- Discount %

---

## Checkout Button Not Working

### Cause

Cart is empty.

### Solution

Add products before checkout.

---

## Stock Not Updated

### Cause

Sale was not completed successfully.

### Solution

Repeat checkout.

---

## Customer Information Missing

### Cause

Fields were left blank.

### Solution

Enter:

- Name
- Phone number
- Address

---

# Best Practices

### Verify Quantity

Always check quantities before checkout.

---

### Confirm Prices

Ensure rates are correct.

---

### Apply Discounts Carefully

Large discounts affect profits.

---

### Maintain Customer Information

Accurate customer records improve service.

---

### Review Total Before Printing

Verify:

- Tax
- Discount
- Grand Total

---

# Frequently Asked Questions

---

## Is customer information mandatory?

No.

Sales can be completed without customer details depending on configuration.

---

## Can I change quantity?

Yes.

Quantity can be adjusted before checkout.

---

## Is tax calculated automatically?

Yes.

Tax percentage is configured in Cart Settings.

---

## Can discounts be applied?

Yes.

Discount percentage may be entered.

---

## What happens after checkout?

The system:

1. Generates an invoice.
2. Saves sales history.
3. Reduces stock.
4. Creates receipt.

---

## Can I clear the cart?

Yes.

Click:

```
Clear Cart
```

to remove all items.
