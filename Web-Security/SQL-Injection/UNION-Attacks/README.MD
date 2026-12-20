# SQL Injection - UNION Attack: Determining the Number of Columns

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | SQL Injection |
| Vulnerability | UNION-based SQL Injection |
| Difficulty | Apprentice |
| Tool | Burp Suite Repeater |
| Status | Solved |

## Objective

The objective of this lab was to exploit a SQL injection vulnerability using the SQL `UNION` operator and determine the number of columns returned by the original SQL query.

This technique is an important step in UNION-based SQL injection because the injected query must return the same number of columns as the original query.

## Vulnerability Overview

SQL Injection occurs when an application incorporates untrusted user input into SQL statements without properly handling or parameterizing that input.

The SQL `UNION` operator allows an attacker to combine the results of multiple `SELECT` statements.

For a UNION operation to work correctly:

- Both queries must return the same number of columns.
- Corresponding columns must have compatible data types.

If these requirements are not met, the database may return an error.

## Exploitation Methodology

### 1. Identifying the Injection Point

The first step was to access a product category and intercept the HTTP request using Burp Suite.

Original request:

```http
GET /filter?category=Gifts HTTP/2
```

A single quote (`'`) was appended to the `category` parameter.

The application returned an HTTP 500 Internal Server Error.

This behavior suggested that the user-controlled parameter might be interfering with the underlying SQL query.

### 2. Determining the Number of Columns

After identifying the potential injection point, the next step was to determine how many columns the original SQL query returned.

The `UNION SELECT` technique was used with different numbers of `NULL` values.

**Test 1 - One column**

```sql
' UNION SELECT NULL--
```

Result: HTTP 500.

**Test 2 - Two columns**

```sql
' UNION SELECT NULL,NULL--
```

Result: HTTP 500.

**Test 3 - Three columns**

```sql
' UNION SELECT NULL,NULL,NULL--
```

Result: HTTP 200.

The three-column query was accepted, indicating that the original query returned three columns.

The PortSwigger laboratory confirmed successful completion.

### 3. Understanding NULL and Data Type Compatibility

The `NULL` keyword was used as a placeholder during the column-count investigation.

NULL is useful because it can be compatible with different SQL data types, allowing the tester to investigate the query structure without knowing the original column types.

Additional tests were performed by replacing individual NULL values with the string `'abc'`.

These attempts returned HTTP 500 responses.

Therefore, the exact positions of the text-compatible columns were not confirmed during this exercise.

## Results

The investigation demonstrated the following:

| Test | Number of Columns | HTTP Response |
|---|---:|---|
| Single quote | - | 500 |
| UNION SELECT NULL | 1 | 500 |
| UNION SELECT NULL,NULL | 2 | 500 |
| UNION SELECT NULL,NULL,NULL | 3 | 200 |

**Confirmed finding:** The original SQL query accepts a UNION SELECT statement containing three columns.

## Impact

Depending on the application and the privileges of the database account, a UNION-based SQL Injection vulnerability may allow an attacker to:

- Retrieve information from other database tables.
- Access sensitive application data.
- Expose user information and potentially confidential records.
- Extract information that should not be publicly accessible.

The actual impact depends on the database structure, application behavior, and permissions assigned to the database account.

## Remediation

To prevent SQL Injection vulnerabilities, developers should:

- Use parameterized queries and prepared statements.
- Avoid dynamically concatenating untrusted input into SQL statements.
- Apply appropriate input validation.
- Follow the principle of least privilege for database accounts.
- Avoid exposing detailed database error messages to users.

## Key Takeaways

- Learned how the SQL `UNION` operator works.
- Practiced identifying the number of columns returned by an SQL query.
- Understood the importance of column count compatibility.
- Learned why NULL is useful when investigating unknown column data types.
- Used HTTP responses to analyze SQL query behavior.
- Practiced SQL injection testing with Burp Suite Repeater.

## Disclaimer

This documentation describes a controlled educational exercise performed in the PortSwigger Web Security Academy environment.

All testing was conducted in an authorized laboratory environment.