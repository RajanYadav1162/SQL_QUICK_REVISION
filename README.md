# SQL_QUICK_REVISION
- Created this small repo for revising sql concepts before interviews or exam
- with these concepts, one can solve all the basic tagged SQL problems**(100% sure, tried and tasted**)


# MySQL Learning Summary

This document outlines key concepts and functions learned in MySQL, from core functions to advanced patterns and debugging tips.

## 🔹 1. Core Aggregation Functions

This section covers the fundamental functions used to perform calculations on sets of rows and return a single summary value. They are essential for data analysis and reporting.

* **`COUNT()`** - Counts rows. `COUNT(*)` includes all rows, while `COUNT(column)` ignores `NULL`s in that column.

* **`SUM()`** - Adds all non-`NULL` numeric values in a column. Example: `SUM(salary)`.

* **`AVG()`** - Calculates the average of all non-`NULL` numeric values. Example: `AVG(population)`.

* **`MAX() / MIN()`** - Finds the highest or lowest value in a column. Example: `MAX(age)`.

* **`ROUND(x, d)`** - Rounds a number `x` to `d` decimal places. Example: `ROUND(AVG(salary), 2)`.

* **`FLOOR(x)`** - Rounds a number down to the nearest integer. Example: `FLOOR(5.9)` returns `5`.

* **`CEIL(x) / CEILING(x)`** - Rounds a number up to the nearest integer. Example: `CEIL(5.1)` returns `6`.

**⚠️ Important Notes:** `SUM()` and `AVG()` ignore `NULL` values. `COUNT(*)` counts all rows, including those with `NULL`s.

## 🔹 2. Filtering & Sorting

Learn how to control which data is returned and in what order. These clauses are fundamental for refining your queries to get precisely the information you need.

* **`WHERE`**: Filters rows *before* any grouping occurs.

* **`HAVING`**: Filters groups *after* `GROUP BY` has been applied.

* **`GROUP BY`**: Groups rows into summary rows.

* **`ORDER BY`**: Sorts the final result set (`ASC`/`DESC`).

* **`LIMIT`**: Restricts the number of rows returned.

* **`OFFSET`**: Skips a specified number of rows.

**✅ Example:** Use `HAVING` to filter groups with more than one member.

```sql
HAVING COUNT(*) > 1
```

## 🔹 3. String Functions

Manipulating text data is a common task. MySQL provides a rich set of functions for formatting, extracting, and modifying strings within your queries.

* **`UPPER()`, `LOWER()`**: Converts a string to upper or lower case.

* **`LENGTH()`**: Returns the length of a string in bytes.

* **`LEFT(str, n)`**: Extracts the first `n` characters from a string.

* **`RIGHT(str, n)`**: Extracts the last `n` characters from a string.

* **`SUBSTR(str, start, len)`**: Extracts a substring of a specific length from a starting position.

* **`CONCAT(a, ' ', b)`**: Joins two or more strings together.

* **`REPLACE(str, 'old', 'new')`**: Replaces all occurrences of a substring with another.

**🎯 Tip**: Use `LOWER()` or `UPPER()` on both sides of a `WHERE` clause comparison to perform case-insensitive filtering.

## 4. JOINs – Linking Tables

JOINs are the key to unlocking the power of relational databases. They allow you to combine rows from two or more tables based on a related column between them.

* **`INNER JOIN`**: Returns only the rows where the join condition is met in both tables.

* **`LEFT JOIN`**: Returns all rows from the left table, and the matched rows from the right table. If there's no match, the right side columns are `NULL`.

* **`RIGHT JOIN`**: Returns all rows from the right table, and the matched rows from the left table. If there's no match, the left side columns are `NULL`.

* **`FULL OUTER JOIN`**: Returns all rows when there is a match in either the left or right table. (Note: MySQL does not have a native `FULL OUTER JOIN`, it's simulated with `UNION`).

**✅ Best Practices:** Always qualify column names with a table alias (e.g., `co.continent`) to avoid ambiguity. Join tables on their primary/foreign key relationships (e.g., `ci.countrycode = co.code`).

## 🔹 5. GROUP BY – Bucket Logic

> "Put rows into buckets, then summarize each bucket."

The `GROUP BY` statement groups rows that have the same values in specified columns into summary rows. It's often used with aggregate functions to perform calculations on each group.

```sql
SELECT
    department,
    AVG(salary)
FROM employees
GROUP BY department;
```

**❌ Caution**: You cannot `SELECT` a non-aggregated column (like `name`) unless it is also listed in the `GROUP BY` clause. This is known as the "only_full_group_by" rule.

## 🔹 6. CASE Statements – Conditional Logic

The `CASE` statement provides `if-then-else` logic within your SQL query. It allows you to create new, conditional values in your result set based on existing data.

```sql
SELECT
    name,
    CASE
        WHEN score >= 90 THEN 'A'
        WHEN score >= 80 THEN 'B'
        ELSE 'Fail'
    END AS grade
FROM students;
```

**✅ Important Notes:** The order of `WHEN` conditions matters, as the statement returns the result for the first condition that evaluates to true. It's perfect for classifying data like grades, occupations, or product categories.

## 🔹 7. Subqueries – Nested Queries

A subquery is a query nested inside another query. They are powerful for performing sequential operations, like finding rows based on a calculated aggregate value.

* **Scalar Subquery**: Returns a single value (one row, one column). Often used in `WHERE` clauses.

* **Multi-row Subquery**: Returns multiple rows. Used with operators like `IN`, `NOT IN`, `ANY`, `ALL`.

* **Correlated Subquery**: An inner query that depends on the outer query for its values. It's evaluated once for each row processed by the outer query.

```sql
-- Example: Find employees with the maximum salary
SELECT name, salary FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

**✅ How they work:** The subquery (the inner query) executes first, and its result is then used by the outer query to complete its operation.

## 🔹 8. Math & Geometry Problems

SQL can be used to solve complex mathematical and geometric problems directly within the database, which can be more efficient than processing the data in an application layer.

* **Range**: `MAX(column) - MIN(column)`

* **Euclidean Distance**: `SQRT(POWER(MAX(x)-MIN(x), 2) + POWER(MAX(y)-MIN(y), 2))`

* **Manhattan Distance**: `ABS(MAX(lat)-MIN(lat)) + ABS(MAX(lon)-MIN(lon))`

* **Triangle Validity**: Check if the sum of any two sides is greater than the third side (`A + B > C`, etc.).

**✅ Tip**: Use `POWER(number, 2)` or `POW(number, 2)` to square a number. When checking for triangle validity, always perform that check first before other classifications.

## 🔹 9. Common Patterns & Templates

Recognizing and using common SQL patterns can save you time and help you write more efficient and readable queries. Here are a few useful templates.

**🧩 Pattern 1: Max/Min Row with Details**

```sql
SELECT name, salary
FROM emp
WHERE salary = (SELECT MAX(salary) FROM emp);
```

**🧩 Pattern 2: Count + Concatenate**

```sql
SELECT CONCAT(occupation, '(', LEFT(occupation, 1), ')')
FROM employees;
```

**🧩 Pattern 3: Fix Broken Data (e.g., remove zeros)**

```sql
AVG(CAST(REPLACE(CAST(salary AS CHAR), '0', '') AS UNSIGNED))
```

**🧩 Pattern 4: First/Last Letter Check**

```sql
-- Names starting with a vowel
WHERE LEFT(name, 1) IN ('a','e','i','o','u')

-- Names ending with a vowel
WHERE RIGHT(name, 1) IN ('a','e','i','o','u')
```

## 🔹 10. Indexing – Speed Up Queries

> "An index is like a book's index — it helps the database find data without searching every row."

An index is a data structure that improves the speed of data retrieval operations on a database table at the cost of additional writes and storage space to maintain the index structure.

Create indexes on columns frequently used in:

* `WHERE` clauses

* `JOIN` conditions

* `ORDER BY` clauses

```sql
CREATE INDEX idx_email ON users(email);
```

**✅ Pros**: Dramatically speeds up `SELECT` queries.
**❌ Cons**: Slows down data modification (`INSERT`, `UPDATE`, `DELETE`).

## 🔹 11. Debugging Tips

Even experienced developers run into issues. Here are some common problems and their solutions to help you debug your queries more effectively.

* **Getting `NULL` from `SUM()`?** This happens if no rows match your `WHERE` clause. Use `COALESCE(SUM(column), 0)` to return `0` instead.

* **Wrong result with `ROUND()`?** `ROUND()` uses standard rounding rules. If you need to always round down or up, use `FLOOR()` or `CEIL()`, respectively.

* **Case mismatch issues?** Comparisons are often case-sensitive by default. Use `UPPER()` or `LOWER()` on both the column and the value to ensure a case-insensitive match.

* **"Ambiguous column" error?** This occurs in `JOIN`s when the same column name exists in multiple tables. Always use a table alias to specify which column you mean (e.g., `employees.id` instead of just `id`).

* **Not handling ties?** When using `LIMIT 1` to get a top/bottom record, you might miss ties. Use a subquery with `RANK()` or `DENSE_RANK()` window functions to handle ties correctly.
