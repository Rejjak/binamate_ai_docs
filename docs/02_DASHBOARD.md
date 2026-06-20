# Dashboard Module

## Overview

The Dashboard is the home page of the Binamate Store Management System. It provides a quick overview of business performance and visual insights into sales trends.

The dashboard allows users to monitor daily, monthly, and yearly sales data without navigating through multiple sections.

---

# Purpose

The Dashboard helps users:

- Monitor business performance.
- Analyze sales trends.
- Track revenue growth.
- Identify high-sales periods.
- Make informed decisions.

---

# Dashboard Components

The Dashboard contains the following sections:

1. Today's Sales
2. Monthly Sales
3. Yearly Sales
4. Daily Sales Chart
5. Monthly Sales Chart
6. Navigation Menu
7. User Profile
8. Shopping Cart
9. Theme Switcher
10. Logout

---

# Today's Sales

## Description

This card displays the total sales amount generated for the current day.

Example:

```
Today
₹0.00
(June 20, 2026)
```

---

## Purpose

Allows users to quickly check daily revenue.

---

## Information Displayed

- Current date
- Total amount sold today

---

# Monthly Sales

## Description

Displays the total revenue generated during the current month.

Example:

```
This Month
₹236.00
(June 2026)
```

---

## Purpose

Helps users evaluate monthly performance.

---

## Information Displayed

- Current month
- Monthly revenue

---

# Yearly Sales

## Description

Displays total sales generated during the current year.

Example:

```
This Year
₹236.00
(2026)
```

---

## Purpose

Provides yearly business statistics.

---

## Information Displayed

- Current year
- Total yearly revenue

---

# Daily Sales Chart

## Description

The Daily Sales Chart displays sales distribution throughout the month.

Each point represents sales for a particular day.

---

## Purpose

Helps identify:

- High-sales days.
- Low-sales days.
- Business activity patterns.

---

## Chart Data

X-axis:

- Days of the month (1–31)

Y-axis:

- Sales amount

---

## Example

A spike on day 13 indicates that significant sales occurred on that day.

---

# Monthly Sales Chart

## Description

Displays revenue generated across months of the year.

---

## Purpose

Useful for:

- Identifying seasonal trends.
- Comparing monthly performance.
- Tracking business growth.

---

## Chart Data

X-axis:

- January to December

Y-axis:

- Sales amount

---

## Navigation Sidebar

The left sidebar provides access to:

- Dashboard
- Products
- Categories
- Brands
- Sales
- AI Assistant
- Settings

---

# Top Navigation Bar

The top-right area contains:

## Shopping Cart

Opens the billing cart.

---

## User Profile

Displays the current user's profile picture.

---

## Theme Toggle

Allows switching between themes.

---

# Logout

The Logout button exits the current session and returns the user to the Login screen.

---

# How Dashboard Data Is Calculated

### Today's Sales

Calculated from invoices created today.

---

### Monthly Sales

Calculated from invoices generated during the current month.

---

### Yearly Sales

Calculated from invoices created in the current year.

---

# Common Problems

## Dashboard Shows Zero Sales

### Cause

No invoices have been generated.

### Solution

Create sales invoices from the Cart module.

---

## Graph Is Empty

### Cause

No sales data exists.

### Solution

Generate invoices and refresh the dashboard.

---

## Statistics Are Incorrect

### Cause

Database corruption.

### Solution

Restore the database from backup.

---

## Dashboard Loads Slowly

### Cause

Large database size.

### Solution

Optimize the database or restart the application.

---

# Frequently Asked Questions

## Why are all values zero?

No sales have been recorded.

---

## When does the dashboard update?

The dashboard updates automatically when new invoices are generated.

---

## Can I manually refresh the dashboard?

Yes.

Reloading the application or reopening the Dashboard refreshes the statistics.

---

## What do the graphs represent?

Daily graph:

Sales distribution throughout the month.

Monthly graph:

Sales distribution throughout the year.
