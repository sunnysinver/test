# Complete SQL Server Practice Question Bank

Use these questions with the five CSV tables in this pack: `Customers`, `Products`, `Orders`, `OrderItems`, and `Employees`. Unless a question says otherwise, treat revenue as `OrderItems.Quantity * OrderItems.UnitPrice`. For sales reporting, exclude orders whose status is `Cancelled` or `Returned`. This is a question bank only; no solutions are included.

## A. SELECT and result shaping
1. Return every column and row from `Customers`.
2. Return only product name, category, and price.
3. Give `ProductName` the output alias `Product` and `UnitPrice` the alias `Price`.
4. Return each distinct customer country.
5. Return the first 5 products with `TOP`, without sorting; then explain why the selected rows aren't guaranteed.
6. Return the 5 most expensive products with a deterministic tie-breaker.
7. Sort customers by country, then city, then customer name.
8. Sort products by price descending, with product name ascending when prices tie.
9. Return the 3 most recent orders using `TOP` and an appropriate order.
10. Return order items with a calculated line total and a clear alias.

## B. Filtering and predicates
11. Find products with prices from 500 through 5,000 inclusive.
12. Find products below 500 or above 20,000.
13. Find customers in India, UK, or France using `IN`.
14. Find orders not in Shipped status.
15. Find products whose name begins with `M`.
16. Find products whose name contains `o` and ends with `e`.
17. Find customer names matching a pattern with `LIKE`; try `%`, `_`, and a bracket expression.
18. Find products with a price not between 1,000 and 10,000.
19. Find employees whose manager ID is missing.
20. Find employees whose manager ID is present.
21. Find orders from a chosen date onward, using a date literal that SQL Server parses unambiguously.
22. Find orders in a date range using a half-open range (start inclusive, next period exclusive).
23. Find active products (not discontinued) in Electronics or Accessories.
24. Use parentheses to combine a country condition with either of two city conditions; compare with a version lacking parentheses.
25. Find OrderItems where quantity is at least 2 and unit price is at most 1,000.

## C. Expressions, NULL, and conversion
26. Display employee manager IDs as text, showing `No manager` when absent (`COALESCE` or `ISNULL`).
27. Use `CASE` to label products Budget (<1,000), Mid-range (1,000–10,000), or Premium (>10,000).
28. Use `CASE` to label each order as Open, Completed, or Not Proceeding based on status.
29. Round each calculated line total to 0, 1, and 2 decimal places; compare results.
30. Concatenate customer name and city safely with `CONCAT`.
31. Use `CAST` or `CONVERT` to display a price as text; explain why this is usually not desired for numeric calculations.
32. Use `TRY_CONVERT` on a text literal that is a valid decimal and one that is invalid; observe NULL behavior.
33. Find rows with NULLs in any nullable column; explain why `= NULL` is not the right test.
34. Compare `ISNULL` and `COALESCE` on a nullable employee manager field.

## D. Aggregates and grouping
35. Count all customers.
36. Count customers per country, highest count first.
37. Count orders per status.
38. Find the minimum, maximum, average, and total current product price per category.
39. Calculate total quantity sold per product, including products with zero sales.
40. Calculate revenue per order, including orders with no order items if any are added later.
41. Calculate revenue per customer, keeping customers with no qualifying orders.
42. Find average order value for qualifying orders.
43. Count distinct customers who placed qualifying orders.
44. Group orders by year and month and count them.
45. Group sales revenue by order status.
46. Use `HAVING` to show categories with average price above 5,000.
47. Find customers with at least 2 orders using `HAVING`.
48. Find products whose total quantity sold exceeds 5.
49. Show each salesperson's order count and qualifying revenue; include salespeople with no orders.
50. Compare `COUNT(*)` with `COUNT(nullable_column)` on a left join.

## E. Joins
51. Join Orders to Customers and list order ID, date, status, customer name, and city.
52. Join OrderItems to Products and show product, quantity, unit price, and line total.
53. Join Orders, Customers, OrderItems, and Products to make a detailed order report.
54. Use a LEFT JOIN to show every customer and any orders, including customers with no orders.
55. Find products that have never appeared in OrderItems using LEFT JOIN and `IS NULL`.
56. Find products that have never appeared in OrderItems using `NOT EXISTS`.
57. Use an INNER JOIN to show only customers who have orders.
58. Join Orders to Employees to show salesperson names.
59. Self-join Employees to show each employee and their manager's name.
60. Join three tables to show every order's salesperson and customer.
61. Intentionally create a many-to-many multiplication by joining Orders directly to OrderItems and Products; explain the row count, then correct the join path.
62. Move a filter on the right-side table between `ON` and `WHERE` in a LEFT JOIN; observe which customers disappear.
63. Use table aliases consistently in a query that joins all five tables.
64. Find customers who bought a Laptop using joins and `DISTINCT`.
65. Find customers who bought both a Laptop and a Mouse.

## F. Subqueries and set operators
66. Find products priced above the overall average product price.
67. Find products priced above their category's average price (correlated subquery).
68. Find orders whose total exceeds the average order total.
69. Find customers with at least one order using `EXISTS`.
70. Find customers with no orders using `NOT EXISTS`.
71. Find products with any order item quantity greater than 5 using `EXISTS`.
72. Use `IN` to find customers with orders; compare behavior with `EXISTS`.
73. Use `UNION` to combine customer cities and a second compatible location list; compare with `UNION ALL`.
74. Use `EXCEPT` to find customer countries not represented by another chosen list from the same data.
75. Use `INTERSECT` to find cities shared between two compatible queries over the dataset.
76. Use a derived table to calculate totals per order, then filter those totals in the outer query.

## G. Dates and time
77. Return each order's year, month number, and month name.
78. Count orders per month in chronological order.
79. Find orders placed in the first half of 2025 using a sargable date range.
80. Find the number of days between each order date and a chosen date using `DATEDIFF`.
81. Use `DATEADD` to calculate a date 30 days after each order.
82. Find each customer's first order date.
83. Find each customer's most recent order date.
84. Group revenue by quarter using `DATEPART` or a date range approach.
85. Return an ISO-style date representation with `CONVERT`; compare with the underlying DATE value.
86. Explain why applying `YEAR(OrderDate)` in a WHERE clause may be less index-friendly than a range predicate.

## H. CTEs, views, and reusable query logic
87. Use a CTE to calculate revenue per order and return orders above 20,000.
88. Create a multi-CTE query for customer revenue and rank customers by revenue.
89. Create a view for qualifying order totals, then query the view by date.
90. Create a view that joins orders to customers; explain what happens if underlying data changes.
91. Use a recursive CTE to display the employee reporting hierarchy starting at the top manager.
92. Add a recursion limit with `MAXRECURSION` to a recursive CTE.

## I. Window functions and ranking
93. Rank all products by price using `ROW_NUMBER`, `RANK`, and `DENSE_RANK`; compare ties.
94. Rank products by price within category using `PARTITION BY`.
95. Show each order's revenue and the customer's average order revenue using a windowed `AVG`.
96. Calculate a running revenue total by order date.
97. Calculate a running order count per salesperson.
98. Use `LAG` to show each order's revenue and the previous order's revenue in date order.
99. Use `LEAD` to show the next order date per customer.
100. Find each customer's latest order using `ROW_NUMBER` in a CTE.
101. Return the top 2 products by price in each category.
102. Calculate each product's share of total revenue using `SUM() OVER`.
103. Use `NTILE(4)` to divide products into price quartiles.
104. Compare grouped monthly revenue with a running monthly total.

## J. DML: INSERT, UPDATE, DELETE, transactions
105. Insert a new test product with an unused ID and valid values.
106. Insert several test order items with one INSERT statement; ensure referenced IDs exist.
107. Update one product price inside a transaction, verify it, then roll back.
108. Update the discontinued flag for one test product using a precise WHERE clause.
109. Delete a test row inside a transaction, verify the effect, then roll back.
110. Demonstrate why omitting a WHERE clause from UPDATE or DELETE can affect every row; do not execute the unqualified statement.
111. Use `OUTPUT inserted` to display the row affected by an update.
112. Use `OUTPUT deleted` to inspect a row removed inside a transaction, then roll back.
113. Use `BEGIN TRANSACTION`, `COMMIT`, and `ROLLBACK` in a safe test scenario.
114. Use `TRY...CATCH` and `XACT_STATE()` around a transaction that may fail.
115. Explain what a foreign key prevents when deleting a customer who has orders.

## K. DDL, keys, and constraints
116. Write CREATE TABLE statements for the five tables with suitable SQL Server data types.
117. Add primary keys to all tables.
118. Add foreign keys between Customers/Orders, Employees/Orders, Orders/OrderItems, and Products/OrderItems.
119. Add CHECK constraints requiring Quantity > 0 and UnitPrice >= 0.
120. Add a DEFAULT constraint for a new order's status.
121. Make required names, categories, statuses, and dates NOT NULL where appropriate.
122. Choose between `INT`, `SMALLINT`, and `TINYINT` for each numeric key and justify the choice based on current values and future growth.
123. Explain why prices should use `DECIMAL(p,s)` rather than `FLOAT`.
124. Add a unique constraint to a suitable candidate column or column combination and explain the rule it enforces.
125. Add an identity key to a new staging table and compare with the existing CSV IDs.
126. Create an index that could help order date searches; explain the leading key choice.
127. Create a composite index for customer orders and explain which predicates can use its leading column.
128. Add a persisted computed column for line total; compare with computing it in a SELECT.
129. Rename a column with `sp_rename` in a scratch table and identify risks of renaming production columns.
130. Drop a scratch table only after checking it exists.

## L. Temporary tables, table variables, and staging
131. Load a small subset of CSV rows into a temporary table and query it.
132. Use a table variable to store a short list of product IDs and join to Products.
133. Compare a temp table and table variable for a multi-step exercise; inspect execution plans if available.
134. Create a staging table with text columns, use `TRY_CONVERT` to find malformed numeric/date values, then insert valid rows into typed tables.
135. Identify duplicate rows in a staging table with `GROUP BY` and `HAVING`.
136. Deduplicate staging data with `ROW_NUMBER` and retain one row per business key.

## M. Import and data quality
137. Choose suitable SQL Server types for every CSV column.
138. Find duplicate primary key values in a staging import before inserting into final tables.
139. Find invalid foreign keys in OrderItems and Orders staging data.
140. Find blank strings and whitespace-only values in text columns.
141. Clean leading/trailing spaces with `LTRIM`/`RTRIM` and compare with `TRIM` where supported.
142. Remove a currency symbol from a staging text price and safely convert to DECIMAL.
143. Use `TRY_CONVERT` to separate valid from invalid dates.
144. Find negative prices or zero/negative quantities before loading.
145. Explain why a numeric CSV field should not include `$` or thousands separators when importing to DECIMAL.
146. Design a process that loads raw CSV into staging, validates it, then inserts into relational tables.

## N. Error handling, dynamic SQL, and stored procedures
147. Create a stored procedure that returns orders for a supplied customer ID.
148. Add optional start and end date parameters to that procedure.
149. Validate a parameter and raise a clear error with `THROW` when invalid.
150. Write a parameterized dynamic SQL query; explain why concatenating user input is unsafe.
151. Use `sp_executesql` with a parameter rather than building a value into the SQL string.
152. Add TRY/CATCH error handling to a stored procedure and rethrow the error.
153. Create a scalar function that calculates a line total, then compare it with an inline expression.
154. Create an inline table-valued function for a customer's orders.

## O. Permissions, metadata, and administration basics
155. Query `INFORMATION_SCHEMA.TABLES` to list user tables in the current database.
156. Query `INFORMATION_SCHEMA.COLUMNS` to inspect column names and types.
157. Inspect foreign key definitions from SQL Server catalog views.
158. Create a database role, grant SELECT on a practice schema, and explain least privilege.
159. Compare `GRANT`, `DENY`, and `REVOKE` in a disposable database.
160. Explain why a login and a database user are separate concepts.

## P. Query performance and execution plans
161. Display the actual execution plan for a query joining Orders and OrderItems.
162. Compare a query filtering OrderDate with a range predicate against one wrapping OrderDate in a function.
163. Create an index for a frequent filter and compare estimated/actual plans before and after.
164. Use `SET STATISTICS IO, TIME ON` for a query and interpret the output.
165. Find a non-sargable predicate and rewrite it.
166. Compare `SELECT *` with selecting only needed columns.
167. Explain why an index may not help a tiny table or a low-selectivity predicate.
168. Inspect whether a sort or hash operation appears in an execution plan and explain its cost implication.

## Q. Transactions and concurrency concepts
169. Demonstrate atomicity by changing two related rows in one transaction and rolling back.
170. Explain the difference between autocommit and an explicit transaction.
171. In a disposable database, inspect the current isolation level.
172. Explain dirty, non-repeatable, and phantom reads with a two-session scenario (describe only; don't use production data).
173. Compare READ COMMITTED and SNAPSHOT conceptually; identify which database option may be needed.
174. Explain why long transactions can hold locks and affect other sessions.

## R. Advanced challenge tasks
175. Build a monthly sales report with one row per month, including months with zero sales for the supplied date span.
176. Find customers whose qualifying spend is above the average qualifying spend per customer.
177. Find the best-selling product by quantity in each category, including tie handling.
178. Find each salesperson's best revenue month and rank salespeople by total revenue.
179. Detect gaps in each customer's order dates using `LAG`.
180. Produce a customer cohort report by signup month and first order month.
181. Pivot revenue by order status into columns; then write the equivalent conditional aggregation.
182. Unpivot a small manually created set of quarterly columns into rows.
183. Use `GROUPING SETS` to report revenue by country, category, and grand total.
184. Use `ROLLUP` for country and city customer counts; explain subtotal rows.
185. Use `CROSS APPLY` to return each customer's latest order.
186. Use `OUTER APPLY` so customers without orders still appear.
187. Use `PIVOT` or conditional aggregation to show monthly order counts by status.
188. Use `STRING_AGG` to list product names purchased per order.
189. Use `JSON_OBJECT`/`FOR JSON PATH` to return a small customer order result as JSON (depending on SQL Server version).
190. Use `OPENJSON` to parse a small JSON array into rows (depending on SQL Server version).

## Suggested study path
Start with 1–25, then 35–76, then dates/CTEs/windows, then DML and table design. Work on staging/import questions before stored procedures and performance. Advanced tasks can be attempted after you are comfortable with joins and aggregates.

**Practice safety:** Do DML, DDL, and permission exercises in a disposable practice database. Use transactions and inspect the affected rows before committing.
