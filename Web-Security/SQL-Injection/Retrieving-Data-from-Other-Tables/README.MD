
# SQL Injection UNION Attack - Retrieving Data from Other Tables

## Overview

This lab demonstrates how a SQL Injection vulnerability can be exploited using a UNION-based attack to retrieve sensitive information from other database tables.

The objective was to identify the number of columns returned by the original query and use the UNION operator to retrieve usernames and passwords from the `users` table.

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Vulnerability:** UNION-based SQL Injection
- **Difficulty:** Practitioner
- **Status:** Solved

## Initial Request

The vulnerable parameter was identified in the following request:

```http
GET /filter?category=Pets HTTP/2
```

The `category` parameter was vulnerable to SQL Injection.

## Identifying the Number of Columns

The first step was to determine how many columns the original query returned.

The following payload was tested:

```sql
Pets' UNION SELECT NULL,NULL-- 
```

The application returned HTTP 200 OK, indicating that a UNION query with two columns was compatible with the original query.

## Exploitation

After identifying the number of columns, the next step was to retrieve information from another database table.

The `users` table was identified as the target, and the following columns were selected:

- `username`
- `password`

### Final Payload

```sql
Pets' UNION SELECT username,password FROM users--
```

### HTTP Request

```http
GET /filter?category=Pets'UNION+SELECT+username,password+FROM+users--+ HTTP/2
```

The application returned the contents of the selected columns, exposing usernames and passwords stored in the `users` table.

The retrieved credentials allowed authentication as the administrator account, completing the lab.

## Technical Explanation

The UNION operator combines the results of two SELECT statements.

For a UNION query to work:

- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.
- The selected columns must exist in the referenced tables.

In this lab, both queries returned two columns, allowing the application to display the contents of the `users` table.

## Security Impact

An attacker exploiting this vulnerability could:

- Retrieve sensitive information from database tables.
- Expose usernames and passwords.
- Compromise user accounts.
- Potentially gain administrative access.
- Access information beyond the intended functionality of the application.

## Remediation

Recommended security measures include:

- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL queries with untrusted input.
- Apply strict input validation.
- Follow the principle of least privilege for database accounts.
- Never store passwords in plaintext; use secure password hashing algorithms.

## Key Takeaways

- UNION-based SQL Injection can retrieve information from other database tables.
- The number of columns must match between both SELECT statements.
- Corresponding column data types must be compatible.
- Database table and column names are important when constructing UNION queries.
- SQL Injection can lead to sensitive data exposure and account compromise.

## Disclaimer

This documentation describes a controlled educational exercise performed in the PortSwigger Web Security Academy environment.

All testing was conducted within the authorized lab environment.
