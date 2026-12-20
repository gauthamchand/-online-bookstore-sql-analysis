# Online Bookstore SQL Analysis

A SQL assignment using PostgreSQL on an online bookstore database with three tables: `Books`, `Customers` and `Orders`.

## Skills Covered

- Creating tables with primary and foreign keys
- Importing CSV data with `COPY`
- Filtering with `WHERE`, `BETWEEN` and `DISTINCT`
- Aggregations: `SUM`, `AVG`, `COUNT`
- `JOIN`, `LEFT JOIN`, `GROUP BY` and `HAVING`
- `ORDER BY` with `LIMIT` and `COALESCE`

## Questions Solved

**Basic (1-10)**
- Fiction books, books published after 1950, customers from Canada
- Orders in November 2023, total stock, most expensive book
- Orders with quantity above 1 or total above $20, all genres, lowest stock

**Advanced (11-20)**
- Total revenue and books sold per genre
- Average price of Fantasy books
- Customers with at least 2 orders
- Most frequently ordered book
- Top 3 most expensive Fantasy books
- Books sold per author
- Cities of customers who spent over $30
- Top-spending customer
- Stock remaining after all orders

## Files

- `sql_assignment.sql`: table creation, data import and all 20 queries
- `data/`: CSV files (Books, Customers, Orders)

## How to Run

1. Create the database in PostgreSQL.
2. Run the table creation statements.
3. Update the file paths in the `COPY` commands to where your CSVs are saved.
4. Run the queries.
