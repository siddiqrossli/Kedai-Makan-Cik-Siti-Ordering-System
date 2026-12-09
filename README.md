<div align="center">

# Kedai Makan Cik Siti Ordering System

A restaurant ordering and sales reporting database for a small Malaysian food stall, built in Microsoft Access.

</div>

## Overview

Kedai Makan Cik Siti needed a simple way to record customers, take orders, accept payment and see how sales were going. This project models the whole flow in one relational database, with forms for staff to enter data and reports for the owner to review daily, monthly and yearly performance.

## Features

- **Relational design:** tables for customers, menu items, orders, order lines (menu to order), payments, receipts and the owner.
- **Data entry forms:** customer, ordering, menu order, payment and receipt forms, linked by macros so staff can move from one step to the next.
- **Sales reports:**
  - Total sales per day and per month
  - Maximum and minimum orders by day, month and year
  - Cash payment method report
  - Customer order history

## Tech stack

| Area | Tools |
| :--- | :--- |
| Database | Microsoft Access (`.accdb`) |
| Logic | Access queries (SQL) and macros |
| Interface | Access forms and reports |

## Getting started

### Prerequisites

- Microsoft Access 2010 or later (Windows), or the free Access Runtime to use the forms and reports

### Open the system

1. Clone or download the repository.
2. Open `Kedai Makan Cik Siti-FINAL.accdb` in Microsoft Access.
3. If Access shows a security warning, click **Enable Content** so the macros can run.
4. Start from the customer or ordering form, or open any report from the navigation pane.

## Project structure

```text
.
└── Kedai Makan Cik Siti-FINAL.accdb   # Tables, queries, forms, reports and macros
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
