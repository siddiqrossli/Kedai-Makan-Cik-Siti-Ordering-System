<div align="center">

# Kedai Makan Cik Siti Ordering System

A restaurant ordering and sales reporting database for a family-run Malaysian restaurant, built in Microsoft Access.

</div>

## Overview

Kedai Makan Cik Siti has served food since 1998 and is known for its Nasi Kerabu. Orders were taken by hand at each table and sales were added up on paper. This project replaces that with a relational database: staff record customers, orders and payments through forms, and the owner gets daily, monthly and yearly sales reports.

It was built as a group project for a database course in the Bachelor of Computer Science (Hons.) at UiTM Terengganu, submitted in January 2024.

## Problem

- Handwritten orders were easy to misread, so customers sometimes got the wrong dish or drink.
- Staff wrote each order down and then passed it to the kitchen or bar, which doubled the work.
- Changing an order or splitting a bill was slow and stressful on paper.
- There was no accurate record of daily, monthly or yearly sales.

## Objectives

- Replace handwritten orders with a digital system to reduce mistakes and keep orders consistent.
- Record daily, monthly and yearly sales accurately, so the owner can see how the business is doing.
- Let customers add to their order at any time without disrupting the system.
- Cut out the duplicated work of copying orders.

## Features

- **Switchboard** menu to open every form and report from one place.
- **Data entry forms:**
  - Customer form for customer details
  - Order form to register an order (dine-in or take away)
  - Ordering form to add meals and quantities to an order
  - Payment form to record the payment method
  - Receipt form
- **Reports:**
  - Total sales per day and per month
  - Customer order history
  - Number of meals ordered
  - Cash payment method report
  - Maximum and minimum orders by day, month and year

## Database design

The schema is normalised to third normal form (3NF).

<img src="docs/erd.png" alt="Entity relationship diagram" width="600" />

| Table | Columns |
| :--- | :--- |
| `OWNER` | **OwnerID**, OwnerName, OwnerPNum, OwnerEmail, OwnerGender |
| `CUSTOMER` | **CustomerID**, CustomerName, CustomerEmail, CustomerPNum, CustomerGender |
| `ORDER` | **OrderID**, OrderDate, *CustomerID*, DiningOption |
| `MENU` | **MealID**, MealName, MealPrice, MealDescription, MealCategory |
| `MENU_ORDER` | ***MealID***, ***OrderID***, Quantity |
| `PAYMENT` | **PaymentID**, PaymentDate, *CustomerID*, PaymentMethod, PaymentRemark |
| `RECEIPT` | **ReceiptID**, ReceiptDate, *PaymentID*, *CustomerID*, *OwnerID* |

**Bold** marks a primary key and *italic* a foreign key. `MENU_ORDER` links menu items to orders, so one order can hold many meals.

### Example queries

The tables were created with SQL in Access, and these queries feed the reports:

- Customers who paid in cash
- Total sales per day
- Price of meals ordered in a month
- Highest total order in a day, a month and a year

```sql
SELECT *
FROM PAYMENT
WHERE PaymentMethod = 'Cash';
```

## Tech stack

| Area | Tools |
| :--- | :--- |
| Database | Microsoft Access (`.accdb`) |
| Logic | SQL queries and Access macros |
| Interface | Access forms, reports and switchboard |

## Getting started

### Prerequisites

- Microsoft Access 2010 or later (Windows), or the free Access Runtime to use the forms and reports

### Open the system

1. Clone or download the repository.
2. Open `Kedai Makan Cik Siti-FINAL.accdb` in Microsoft Access.
3. If Access shows a security warning, click **Enable Content** so the macros can run.
4. Start from the switchboard, or open any form or report from the navigation pane.

## Project structure

```text
.
├── Kedai Makan Cik Siti-FINAL.accdb   # Tables, queries, forms, reports and macros
└── docs/
    └── erd.png                        # Entity relationship diagram
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
