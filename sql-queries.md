# SQL Queries — Data Verification

Practice database: W3Schools sample database (tables `Customers`, `Orders`, `Products`).

| # | Task | Query | Result |
| --- | --- | --- | --- |
| 1 | Count all customers | `SELECT * FROM Customers;` | 91 records |
| 2 | Customers from Germany (name and country) | `SELECT CustomerName, Country FROM Customers WHERE Country = 'Germany';` | 11 records |
| 3 | Same count, verified with COUNT | `SELECT COUNT(*) FROM Customers WHERE Country = 'Germany';` | 11 — matches query #2 |
| 4 | Products over 50, most expensive first | `SELECT ProductName, Price FROM Products WHERE Price > 50 ORDER BY Price DESC;` | 7 records; most expensive: Côte de Blaye, 263.5 |
| 5 | Products priced 10–20 inclusive | `SELECT * FROM Products WHERE Price BETWEEN 10 AND 20;` | 29 records |
| 6 | Minimum and maximum price | `SELECT MIN(Price), MAX(Price) FROM Products;` | 2.5 / 263.5 |
| 7 | Average price | `SELECT ROUND(AVG(Price), 2) FROM Products;` | 28.87 |
| 8 | All orders with customer names | `SELECT Orders.OrderID, Orders.OrderDate, Customers.CustomerName FROM Orders JOIN Customers ON Orders.CustomerID = Customers.CustomerID;` | 196 records |
| 9 | Orders of customers from Germany | same as #8 + `WHERE Customers.Country = 'Germany'` | 25 records |
| 10 | Number of orders of one customer | `SELECT COUNT(*) FROM Orders JOIN Customers ON Orders.CustomerID = Customers.CustomerID WHERE Customers.CustomerName = 'Ernst Handel';` | 10 |

## Why QA uses SQL

- Verify that an action in the UI (order, registration) is correctly saved in the database.
- Cross-check counts shown on the site against the database.
- Check that related records are linked correctly (an order belongs to the right customer).
