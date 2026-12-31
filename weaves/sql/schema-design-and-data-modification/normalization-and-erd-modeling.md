---
id: "3845b180-2e8a-5f7e-8ad4-7981c9161907"
slug: normalization-and-erd-modeling
title: Normalization (1NF-3NF) and ERDs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/schema-design-and-data-modification/normalization-and-erd-modeling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: aalto-normalization
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Normalization: From Anomalies to Normal Forms'
    url: https://opencs.aalto.fi/en/courses/databases/part-8/4-normalization
    accessed: "2026-12-25"
    license: All rights reserved
  - id: pg-fk
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 5.5.5 Foreign Keys'
    url: https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: aalto-er-diagrams
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Entity-Relationship Diagrams'
    url: https://opencs.aalto.fi/en/courses/databases/part-5/7-entity-relationship-diagrams
    accessed: "2026-12-25"
    license: All rights reserved
  - id: aalto-anti-patterns
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Design Patterns and Anti-Patterns'
    url: https://opencs.aalto.fi/en/courses/databases/part-5/10-design-patterns-and-anti-patterns
    accessed: "2026-12-25"
    license: All rights reserved
  - id: aalto-denormalization
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Denormalization as a Deliberate Trade-Off'
    url: https://opencs.aalto.fi/en/courses/databases/part-8/5-denormalization-as-a-deliberate-trade-off
    accessed: "2026-12-25"
    license: All rights reserved
  - id: adobe-order-items
    publisher: Adobe
    title: 'Commerce Intelligence User Guide: sales_order_item Table'
    url: https://experienceleague.adobe.com/en/docs/commerce-business-intelligence/mbi/analyze/tables/sales-flat-order-item-table
    accessed: "2026-12-25"
    license: All rights reserved
  - id: pg-index-types
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 11.2 Index Types'
    url: https://www.postgresql.org/docs/current/indexes-types.html#INDEXES-TYPES-BTREE
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: "11.2.1 B-Tree"
  - id: pg-pattern-matching
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.7 Pattern Matching'
    url: https://www.postgresql.org/docs/current/functions-matching.html#FUNCTIONS-LIKE
    accessed: "2026-12-25"
    license: PostgreSQL License
    section: "9.7.1 LIKE"
---

# Normalization (1NF-3NF) and ERDs

## In plain words

Normalization organizes columns into linked tables so each independent fact is stored in one table rather than repeated across rows. First Normal Form requires atomic cell values, Second Normal Form removes partial dependencies on composite keys, and Third Normal Form removes transitive dependencies through non-key columns, modeled visually with entity-relationship diagrams. [src:aalto-normalization] [src:aalto-er-diagrams]

## Picture

```quarry-visual
caption: A many-to-many relationship splits into a junction table (ENROLL) with a composite primary key (stud_id, crs_id) referencing STUDENT and COURSE. [src:pg-fk]
alt: An entity-relationship diagram showing STUDENT (id PK, name) one-to-many to ENROLL (stud_id PK,FK, crs_id PK,FK, grade) and COURSE (id PK, title) one-to-many to ENROLL.
drawing:
  kind: mermaid
  params:
    source: |-
      erDiagram
        STUDENT ||--o{ ENROLL : takes
        COURSE ||--o{ ENROLL : lists
        STUDENT {
          int id PK
          text name
        }
        ENROLL {
          int stud_id PK,FK
          int crs_id PK,FK
          text grade
        }
        COURSE {
          int id PK
          text title
        }
    title: M:N junction table in 3NF
  alt: 'ER diagram: STUDENT (id PK, name) takes ENROLL (stud_id PK,FK, crs_id PK,FK, grade), and COURSE (id PK, title) lists ENROLL.'
```

![ER diagram: STUDENT (id PK, name) takes ENROLL (stud_id PK,FK, crs_id PK,FK, grade), and COURSE (id PK, title) lists ENROLL.](./assets/diagrams/normalization-and-erd-modeling-picture-1.svg)

## Why it works

Storing customer addresses, product names, and comma-separated item lists in a single flat table produces three structural anomalies: changing a product's price requires editing every order row that repeats it (update anomaly), inserting a new product requires a matching order row (insertion anomaly), and deleting the last order removes the product record (deletion anomaly). [src:aalto-normalization]

Each normal form sets a structural rule: 1NF stores one atomic value per cell (no comma-separated lists); 2NF requires every non-key attribute in a composite-key table to depend on the whole key rather than only part of it; and 3NF requires non-key attributes to depend directly on a candidate key rather than transitively through another non-key column. [src:aalto-normalization]

## The rule

Model each distinct entity as its own table, store one atomic value per cell (1NF), remove partial dependencies on composite keys (2NF) and transitive dependencies between non-key columns (3NF), and resolve every many-to-many relationship with a junction table holding both foreign keys. [src:aalto-normalization] [src:pg-fk]

## How to do it

1. List the core entities (nouns such as students, courses, products, orders) and draw their cardinalities (1:1, 1:N, or M:N) on an ERD.
2. Check 1NF: split any comma-separated list or repeating numbered columns (`tag1, tag2, tag3`) into a child table with one row per item.
3. Check 2NF and 3NF: move columns that depend on only part of a composite key or on another non-key attribute into their own parent table referenced by a foreign key.
4. For every M:N relationship, create a junction table with a composite `PRIMARY KEY (left_id, right_id)` plus any attributes belonging to the pair itself (such as `grade` or `qty`).

## Worked example

```quarry-example
- id: sql/schema-design-and-data-modification/normalization-and-erd-modeling/junction-table-mn
  title: Model a many-to-many student-course schema with a junction table
  code: |-
    PRAGMA foreign_keys = ON;
    CREATE TABLE students (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL
    );
    CREATE TABLE courses (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL
    );
    CREATE TABLE enrollments (
      student_id INTEGER NOT NULL
        REFERENCES students(id) ON DELETE RESTRICT,
      course_id INTEGER NOT NULL
        REFERENCES courses(id) ON DELETE RESTRICT,
      grade TEXT NOT NULL,
      PRIMARY KEY (student_id, course_id)
    );
    INSERT INTO students (id, name) VALUES (1, 'Ana'), (2, 'Ben');
    INSERT INTO courses (id, title) VALUES (101, 'SQL'), (102, 'Python');
    INSERT INTO enrollments (student_id, course_id, grade) VALUES
      (1, 101, 'A'),
      (1, 102, 'B'),
      (2, 101, 'A');

    SELECT s.name, c.title, e.grade
    FROM enrollments AS e
    INNER JOIN students AS s ON s.id = e.student_id
    INNER JOIN courses AS c ON c.id = e.course_id
    ORDER BY s.id, c.id;
  stdin: ""
  output: "name | title  | grade\n-----+--------+------\nAna  | SQL    | A    \nAna  | Python | B    \nBen  | SQL    | A    \n"
  text: Each student and course is stored once, `grade` depends on the whole `(student_id, course_id)` composite key (2NF), and the composite primary key rejects duplicate enrollments. [src:aalto-normalization] [src:pg-fk]
- id: sql/schema-design-and-data-modification/normalization-and-erd-modeling/third-normal-form-products
  title: Separate products from order_items so unit_price lives in one row
  code: |-
    PRAGMA foreign_keys = ON;
    CREATE TABLE products (
      sku TEXT NOT NULL PRIMARY KEY,
      title TEXT NOT NULL,
      unit_price INTEGER NOT NULL
    );
    CREATE TABLE order_items (
      order_id INTEGER NOT NULL,
      sku TEXT NOT NULL
        REFERENCES products(sku) ON DELETE RESTRICT,
      qty INTEGER NOT NULL CHECK (qty > 0),
      PRIMARY KEY (order_id, sku)
    );
    INSERT INTO products (sku, title, unit_price) VALUES
      ('MUG-1', 'Camp Mug', 12),
      ('BAG-2', 'Field Bag', 25);
    INSERT INTO order_items (order_id, sku, qty) VALUES
      (501, 'MUG-1', 2),
      (501, 'BAG-2', 1),
      (502, 'MUG-1', 3);

    SELECT sku, unit_price
    FROM products
    WHERE sku = 'MUG-1';

    UPDATE products SET unit_price = 14 WHERE sku = 'MUG-1';

    SELECT o.order_id, p.title, o.qty, p.unit_price * o.qty AS subtotal
    FROM order_items AS o
    INNER JOIN products AS p ON p.sku = o.sku
    ORDER BY o.order_id, o.sku;
  stdin: ""
  output: "sku   | unit_price\n------+-----------\nMUG-1 | 12        \n\norder_id | title     | qty | subtotal\n---------+-----------+-----+---------\n501      | Field Bag | 1   | 25      \n501      | Camp Mug  | 2   | 28      \n502      | Camp Mug  | 3   | 42      \n"
  text: The first `SELECT` previews the row to change. Because `unit_price` is stored once in `products`, updating `MUG-1` changes the joined `subtotal` for both order 501 and order 502 from a single `UPDATE`. [src:aalto-normalization] (When historical invoice prices must freeze at purchase time, store `paid_unit_price` as a column on `order_items` itself.) [src:aalto-denormalization] [src:adobe-order-items]
```

## Trace

```quarry-trace
caption: Normalizing an order sheet for 1NF and 2NF, plus a separate employee-department example for 3NF
columns:
- Normal form
- Problem spotted
- Structural fix
rows:
- cells:
  - "1NF"
  - items column stores 'MUG-1, BAG-2'
  - Move each item to its own row in order_items
  text: Makes every cell atomic so SQL can join and sum directly.
- cells:
  - "2NF"
  - sku alone determines product_title, so product_title depends on a proper subset of the composite key (order_id, sku)
  - Move product_title into products(sku)
  text: Eliminates the partial dependency on the composite key (move catalog unit_price there only if sku determines it, keeping order-specific prices in order_items).
- cells:
  - "3NF"
  - 'Separate employee-department example: dept_location depends transitively on employee_id via non-key dept_name (employee_id -> dept_name -> dept_location)'
  - Move dept_name (UNIQUE) and dept_location into departments(dept_id) referenced by employees
  text: Removes the transitive dependency so dept_location depends directly on departments' key while dept_name remains unique.
```

## The trap

Storing a comma-separated list of IDs or tags in one text column (breaking 1NF) [src:aalto-normalization] prevents a foreign key on each item, keeps an ordinary index from finding one item in the list, and invites `LIKE '%12%'` searches that also match `'120'`. [src:aalto-anti-patterns] [src:pg-index-types] [src:pg-pattern-matching] Always put multi-valued attributes into a normalized child or junction table. [src:aalto-anti-patterns]

## Quick checks

```quarry-quick
- id: sql/schema-design-and-data-modification/normalization-and-erd-modeling/qc-1nf-violation
  q: A `books` table has a single `authors` column holding `'Ana Li, Ben Cho'`. Which normal form does this violate first?
  a: First Normal Form (1NF).
  why: "1NF requires each table cell to hold one atomic value rather than a repeating comma-separated list."
  cite: aalto-normalization
- id: sql/schema-design-and-data-modification/normalization-and-erd-modeling/qc-3nf-transitive
  q: In `employees(emp_id, dept_id, dept_building)` where `emp_id` is the sole candidate key, multiple employees can share a `dept_id` (so `dept_id` is not a superkey), and `dept_id` determines `dept_building`, which normal form is violated?
  a: Third Normal Form (3NF).
  why: Because emp_id is the only candidate key and dept_id is a non-key attribute, dept_building depends transitively on emp_id through dept_id; moving dept_building into a departments table removes the transitive dependency.
  cite: aalto-normalization
```
