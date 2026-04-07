# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

---
A data type defines what kind of data a column can store, such as text, numbers, or dates. It matters because the database uses the type to validate data, perform calculations, and store values efficiently. For example, if you store a price as TEXT instead of NUMERIC, you cannot calculate the total sales correctly because arithmetic operations won’t work.

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

---
A constraint is a rule applied to a column or table to enforce data integrity. Two common constraints are:

NOT NULL – ensures that a column cannot have empty values.
UNIQUE – ensures that all values in a column or a combination of columns are distinct.

Constraints prevent invalid or duplicate data from being inserted into the table.

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

---
WHERE filters rows before grouping or aggregation, while HAVING filters groups after aggregation. You can use both in the same query. For example, WHERE could select only orders over $50, and HAVING could then filter for customers whose total spending exceeds $100.

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

---
A seed file is a SQL script that populates a database with initial data. Seeding is important when working on a team because it ensures everyone has the same dataset to test queries, avoid errors, and maintain consistency during development.
## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
```SELECT customer_name, SUM(total) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
