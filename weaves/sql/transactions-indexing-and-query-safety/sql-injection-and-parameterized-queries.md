---
id: "3daa3348-1788-564c-8708-02803a97c867"
slug: sql-injection-and-parameterized-queries
title: SQL injection and parameterized SQL
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/transactions-indexing-and-query-safety/sql-injection-and-parameterized-queries
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: owasp-sqli
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: SQL Injection Prevention Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: pg-prepare
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: PREPARE'
    url: https://www.postgresql.org/docs/current/sql-prepare.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-bind
    publisher: SQLite Consortium
    title: 'SQLite C Interface: Binding Values To Prepared Statements'
    url: https://www.sqlite.org/c3ref/bind_blob.html
    accessed: "2026-12-09"
    license: Public Domain
---

# SQL injection and parameterized SQL

## In plain words

SQL injection occurs when an application concatenates untrusted user input directly into a SQL command string, allowing input characters to alter the query's grammar and clauses. Parameterized queries (prepared statements) compile the SQL template separately from bound parameter values so bound parameter values are passed as data rather than parsed as SQL tokens. [src:owasp-sqli] [src:pg-prepare]

## Picture

```quarry-visual
caption: Prepared statements prepare the SQL template with placeholders first (returning a statement handle or acknowledgment depending on the interface), then bind parameter values that cannot change the SQL syntax and execute the statement. [src:owasp-sqli] [src:sqlite-bind] [src:pg-prepare]
alt: 'A sequence diagram between App and Database: App prepares SQL with ?, Database returns a statement handle or acknowledgment depending on the interface, App binds parameter values that cannot change the SQL syntax and executes the prepared statement, and Database returns result rows.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant A as App
        participant D as Database
        A->>D: Prepare SQL with ?
        D-->>A: Statement handle or ack
        A->>D: Bind parameter values
        A->>D: Execute prepared statement
        D-->>A: Return result rows
    title: Prepared statement protocol
  alt: 'Sequence diagram: App prepares SQL with ?, Database returns a statement handle or acknowledgment depending on the interface, App binds parameter values (which cannot change the SQL syntax) and executes the prepared statement, and Database returns result rows.'
```

![Sequence diagram: App prepares SQL with ?, Database returns a statement handle or acknowledgment depending on the interface, App binds parameter values (which cannot change the SQL syntax) and executes the prepared statement, and Database returns result rows.](./assets/diagrams/sql-injection-and-parameterized-queries-picture-1.svg)

## Why it works

When an application builds SQL with string concatenation (such as interpolating user input between quotes in `WHERE username = '...'`), a quote character in the input closes the string literal and allows trailing characters to be parsed as SQL operators or clauses. [src:owasp-sqli]

Parameterized queries (`?` in SQLite, `$1` in PostgreSQL) separate SQL parsing from value binding: the database parses the statement template with placeholders first, then binds each parameter as a typed data value before executing the statement. Because placeholders bind data values only (not table names, column names, or sort directions), dynamic identifiers are mapped through a closed server-side allowlist of fixed constants. [src:pg-prepare] [src:sqlite-bind]

## The rule

Pass every untrusted value through prepared-statement placeholders (`?` or `$1`), never string concatenation or f-strings. For dynamic column names or `ORDER BY` directions that placeholders cannot bind, map the input through a strict allowlist of fixed constants. [src:owasp-sqli] [src:sqlite-bind]

## How to do it

1. Write SQL statements with driver placeholders (`SELECT id, role FROM users WHERE username = ?` or `$1`) and pass values in the separate parameter array.
2. Never interpolate request fields into SQL strings, even inside `LIKE`, `IN`, or `LIMIT` clauses; bind the `LIKE` pattern (such as `'%' || ? || '%'`), one placeholder per `IN` list element (such as `IN (?, ?)`), and the integer `LIMIT` value through placeholders instead. [src:owasp-sqli] [src:sqlite-bind]
3. When an endpoint lets users pick a sort column or direction, map the requested key through a closed `CASE` or application allowlist table to fixed identifiers.
4. Connect applications using a least-privilege database role that holds only the `SELECT`, `INSERT`, `UPDATE`, and `DELETE` permissions it needs. [src:owasp-sqli]

## Worked example

```quarry-example
- id: sql/transactions-indexing-and-query-safety/sql-injection-and-parameterized-queries/bound-value-literal
  title: Compare attack-shaped text as a plain string value in SQLite
  code: |-
    CREATE TABLE users (
      id INTEGER PRIMARY KEY,
      username TEXT NOT NULL UNIQUE,
      role TEXT NOT NULL
    );
    INSERT INTO users VALUES
      (1, 'ana', 'admin'),
      (2, 'ben', 'member');

    /* Application code prepares: SELECT COUNT(*) AS matched_rows FROM users WHERE username = ?
       and binds the raw string "' OR '1'='1" through the driver before executing.
       Standalone SQLite SQL has no host driver, so this query passes that exact text
       as an escaped string literal to show the value-comparison semantics. */
    SELECT COUNT(*) AS matched_rows
    FROM users
    WHERE username = ''' OR ''1''=''1';
  stdin: ""
  output: "matched_rows\n------------\n0           \n"
  text: 'In application code, the driver prepares `WHERE username = ?`, binds `'' OR ''1''=''1` separately from the SQL grammar, and executes the prepared statement. Because standalone SQLite SQL has no host driver to bind placeholders, this query models the same comparison with an escaped string literal: SQLite compares `username` against the literal text `'' OR ''1''=''1` instead of parsing `OR` as a SQL operator, matching 0 rows against `''ana''` and `''ben''`. [src:owasp-sqli] [src:sqlite-bind]'
- id: sql/transactions-indexing-and-query-safety/sql-injection-and-parameterized-queries/allowlist-dynamic-sort
  title: Map dynamic ORDER BY choices through a closed allowlist
  code: |-
    CREATE TABLE products (
      sku TEXT PRIMARY KEY,
      title TEXT NOT NULL,
      price INTEGER NOT NULL
    );
    INSERT INTO products VALUES
      ('MUG-1', 'Camp Mug', 12),
      ('BAG-2', 'Field Bag', 25),
      ('PEN-4', 'Pocket Pen', 4);

    /* Map a caller's sort key through a closed allowlist rather than
       concatenating raw input into ORDER BY. */
    WITH req(sort_by) AS (VALUES ('price'))
    SELECT p.sku, p.title, p.price
    FROM products AS p
    CROSS JOIN req
    ORDER BY
      CASE req.sort_by
        WHEN 'price' THEN p.price
      END ASC,
      CASE req.sort_by
        WHEN 'title' THEN p.title
        ELSE p.sku
      END ASC;
  stdin: ""
  output: "sku   | title      | price\n------+------------+------\nPEN-4 | Pocket Pen | 4    \nMUG-1 | Camp Mug   | 12   \nBAG-2 | Field Bag  | 25   \n"
  text: Because SQL placeholders bind values rather than column identifiers, mapping `req.sort_by` through fixed `CASE` branches (or a fixed server-side dictionary) selects `price` when requested and falls back to `sku` for any unrecognized input. [src:owasp-sqli]
```

## Trace

```quarry-trace
caption: Comparing concatenated SQL against a parameterized query for the same untrusted input [src:owasp-sqli]
columns:
- Approach
- SQL parsed by engine
- Result
rows:
- cells:
  - String concatenation
  - WHERE username = '' OR '1'='1'
  - Grammar altered; predicate is always TRUE
  text: Input breaks out of the string literal and injects a new OR branch.
- cells:
  - Parameterized query
  - 'WHERE username = ?  [param: "'' OR ''1''=''1"]'
  - Grammar unchanged; matches only rows whose username equals the complete supplied string
  text: Preparation fixes the SQL template with a placeholder, and binding passes the raw string as a data value that cannot change the SQL syntax.
```

## The trap

Attempting to bind a table or column name with a placeholder (such as `ORDER BY ?`) treats the placeholder as a constant text string rather than a column name, silently disabling sorting without throwing an error. Never fall back to concatenating raw input; use a strict allowlist map that translates known option names to hard-coded SQL identifiers. [src:owasp-sqli] [src:sqlite-bind]

## Quick checks

```quarry-quick
- id: sql/transactions-indexing-and-query-safety/sql-injection-and-parameterized-queries/qc-why-params-work
  q: Why do parameterized queries keep quotes or semicolons in user input from changing the SQL query's structure?
  a: The database compiles the SQL syntax tree from the fixed query template first and binds user input strictly as typed data values, never as SQL tokens.
  why: Because the statement is parsed with placeholders before parameter values are bound, bound characters are treated as data values rather than SQL tokens.
  cite: owasp-sqli
- id: sql/transactions-indexing-and-query-safety/sql-injection-and-parameterized-queries/qc-dynamic-column
  q: Can a SQL placeholder (`?` or `$1`) bind a dynamic column name in `ORDER BY ?`?
  a: No. Placeholders bind data values only; dynamic identifiers must be selected through a strict allowlist.
  why: The database needs fixed table and column names during parsing and planning before parameters are bound.
  cite: owasp-sqli
```
