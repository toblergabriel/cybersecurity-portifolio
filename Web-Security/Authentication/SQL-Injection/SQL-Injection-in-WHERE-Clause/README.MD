# SQL Injection in WHERE Clause — Retrieval of Hidden Data

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Difficulty:** Apprentice
- **Vulnerability:** SQL Injection
- **Status:** Solved

## Objective

Exploit a SQL Injection vulnerability in the product category filter to retrieve products that should not be displayed.

## Vulnerability Overview

The application uses the `category` parameter in the URL to filter products.

The vulnerability occurs because user-controlled input is incorporated into a SQL query without proper protection.

This allows an attacker to manipulate the query logic and bypass the condition responsible for hiding unreleased products.

## Exploitation Methodology

### 1. Identifying the Injection Point

During the initial inspection, the following request was identified:

```http
GET /filter?category=Accessories HTTP/2
```

The `category` parameter was selected for testing because it directly influenced the displayed products.

### 2. Testing for SQL Injection

A single quote was appended to the parameter:

```http
GET /filter?category=Accessories' HTTP/2
```

**Observed result:**

- HTTP Status: `500 Internal Server Error`
- The application returned an internal server error.

This behavior suggested that the input might be interfering with SQL query syntax.

### 3. Boolean-Based Testing

Two conditions were tested to evaluate how the application handled SQL logical operators.

**True condition:**

```sql
Accessories' AND '1'='1
```

Result:
- HTTP Status: `200 OK`
- Three products were displayed.
- Content-Length: 4935 bytes.

**False condition:**

```sql
Accessories' AND '1'='2
```

Result:
- HTTP Status: `200 OK`
- No products were displayed.
- Content-Length: 3746 bytes.

The different responses indicated that the injected conditions were influencing the SQL query logic.

### 4. Bypassing the Original Filter

The following payload was used:

```sql
Accessories' OR 1=1--
```

This introduced an always-true condition and commented out the remaining part of the SQL statement.

**Result:**

- The application returned products from multiple categories.
- Hidden products became accessible.
- The lab was successfully solved.

## Impact

An attacker exploiting this vulnerability could manipulate the application's database query and retrieve information that should not be accessible through the normal application interface.

Depending on the affected query and database permissions, SQL Injection may lead to unauthorized data disclosure and potentially more severe consequences.

## Remediation

Recommended security measures include:

- Use parameterized queries or prepared statements.
- Never concatenate untrusted user input directly into SQL statements.
- Apply server-side input validation as an additional security measure.
- Use database accounts with the minimum required privileges.
- Avoid exposing detailed database errors to end users.

## Key Takeaways

- Identified a SQL Injection entry point through a URL parameter.
- Used single-quote testing to investigate query behavior.
- Applied Boolean-based testing with `AND` and `OR`.
- Understood how SQL comments can affect the remaining query.
- Successfully bypassed a product filtering condition and retrieved hidden data.

## Disclaimer

This exercise was performed exclusively in the PortSwigger Web Security Academy training environment for educational purposes.