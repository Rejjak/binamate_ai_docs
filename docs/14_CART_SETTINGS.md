# Cart Settings Module

## Overview

The Cart Settings Module controls how billing calculations are performed inside Binamate. It allows users to configure discounts and tax percentages that affect invoice totals.

These settings are applied during checkout and influence every generated invoice.

---

# Purpose

The Cart Settings module helps users:

- Configure discount percentages.
- Configure GST or tax percentages.
- Automate billing calculations.
- Maintain pricing consistency.
- Simplify invoice generation.

---

# Components

Cart Settings contains:

- Discount Percentage
- GST / Tax Percentage

---

# Discount Settings

## Description

Discount reduces the total invoice amount.

---

## Example

Subtotal:

```
₹1000
```

Discount:

```
10%
```

Discount Amount:

```
₹100
```

Final Amount:

```
₹900
```

---

## Formula

```
Discount Amount =
Subtotal × Discount Percentage
```

---

# Purpose Of Discount

Discounts help:

- Promote products.
- Increase sales.
- Reward customers.
- Support wholesale pricing.

---

# GST / Tax Settings

## Description

Tax percentage is added to the invoice total.

---

## Example

Subtotal:

```
₹1000
```

Tax:

```
18%
```

Tax Amount:

```
₹180
```

Total:

```
₹1180
```

---

## Formula

```
Tax Amount =
Subtotal × Tax Percentage
```

---

# Combined Calculation

Example:

Subtotal:

```
₹1000
```

Discount:

```
10%
```

Tax:

```
18%
```

---

### Step 1

Discount:

```
₹1000 × 10%
=
₹100
```

---

### Step 2

Remaining amount:

```
₹1000 - ₹100
=
₹900
```

---

### Step 3

Tax:

```
₹900 × 18%
=
₹162
```

---

### Final Total

```
₹900 + ₹162
=
₹1062
```

---

# How To Configure Cart Settings

### Step 1

Open:

```
Settings
```

---

### Step 2

Select:

```
Cart Settings
```

---

### Step 3

Configure:

- Discount Percentage
- Tax Percentage

---

### Step 4

Save settings.

---

### Step 5

Generate a new invoice.

The new settings are applied automatically.

---

# Workflow

```
Settings
      ↓
Cart Settings
      ↓
Configure Discount
      ↓
Configure Tax
      ↓
Save
      ↓
Checkout
      ↓
Invoice Generated
```

---

# Discount Examples

### No Discount

```
0%
```

---

### Small Discount

```
5%
```

---

### Promotional Discount

```
10%
```

---

### Wholesale Discount

```
15%
```

---

# Tax Examples

### No Tax

```
0%
```

---

### GST

```
18%
```

---

### Reduced Tax

```
5%
```

---

# Common Problems

---

## Invoice Total Is Incorrect

### Cause

Wrong discount or tax configuration.

### Solution

Verify:

- Discount Percentage
- GST Percentage

---

## Tax Not Applied

### Cause

Tax value is zero.

### Solution

Configure GST percentage.

---

## Discount Not Applied

### Cause

Discount disabled or value set to zero.

### Solution

Set the required discount percentage.

---

## New Settings Not Affecting Invoices

### Cause

Old invoice already generated.

### Solution

Generate a new invoice.

---

## Customer Complains About Wrong Total

### Cause

Incorrect billing configuration.

### Solution

Review Cart Settings and recalculate.

---

# Best Practices

### Use Reasonable Discounts

Examples:

```
5%
10%
15%
```

Avoid excessive discounts.

---

### Verify Tax Rates

Ensure GST percentages comply with local regulations.

---

### Test Invoice Calculations

Print a sample invoice after changing settings.

---

### Maintain Consistency

Use the same tax structure across all sales.

---

# Frequently Asked Questions

---

## Can I disable discounts?

Yes.

Set Discount Percentage to:

```
0%
```

---

## Can I disable GST?

Yes.

Set Tax Percentage to:

```
0%
```

---

## Do Cart Settings affect old invoices?

No.

Only future invoices use new settings.

---

## Can different invoices have different taxes?

Depends on configuration, but Cart Settings define the default tax behavior.

---

## Does changing Cart Settings affect stock?

No.

Stock quantity is managed separately.