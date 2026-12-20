# SQL Injection - UNION Attack: Determining the Number of Columns

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Difficulty:** Apprentice
- **Lab Status:** Solved

## Objective

The objective of this lab was to exploit a SQL injection vulnerability using the `UNION` operator and determine the number of columns returned by the original SQL query.

## Vulnerability Overview

SQL Injection occurs when an application incorporates untrusted user input into SQL queries without proper handling.

The SQL `UNION` operator allows an attacker to combine the results of two or more `SELECT` statements.

For a `UNION` operation to work:

- Both queries must return the same number of columns.
- Corresponding columns must contain compatible data types.

## Exploitation Methodology

### 1. Identifying the Injection Point

The initial request was captured using Burp Suite:

```http
GET /filter?category=Gifts HTTP/2