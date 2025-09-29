# sql_library_project
A SQL-based Library Management System that demonstrates database design, record management, and advanced querying. Explore table creation, data manipulation, and queries.

## 1)Database Setup ##
**Library Management System**

### ERD ###
<img width="4058" height="1652" alt="image" src="https://github.com/user-attachments/assets/5e3cb4ae-c788-488b-84e8-5810a9fb9959" />

**Here’s the code showcasing the database design: tables for branches, employees, members, books, issued status, and return status have been created, each with the necessary columns and relationships.**
### CODE: ###
```sql
DROP TABLE If EXISTS branch;
CREATE TABLE branch
(
 branch_id VARCHAR(10) PRIMARY KEY, 
 manager_id VARCHAR(10),
 branch_address VARCHAR(55),
 contact_no VARCHAR(10)
 );

ALTER TABLE branch
ALTER COLUMN contact_no TYPE VARCHAR(20);

DROP TABLE If EXISTS employees;
CREATE TABLE employees
(
emp_id VARCHAR(10) PRIMARY KEY,
emp_name VARCHAR(25),
position VARCHAR(10),
salary INT,
branch_id VARCHAR(25) --FK
);
ALTER TABLE employees
ALTER COLUMN salary TYPE FLOAT;

DROP TABLE If EXISTS books;
CREATE TABLE books
(
isbn VARCHAR(25) PRIMARY KEY,
book_title VARCHAR(75),
category VARCHAR(10),
rental_price FLOAT,
status VARCHAR(15),
author VARCHAR(35),
publisher VARCHAR(55)
);
ALTER TABLE books
ALTER COLUMN category TYPE VARCHAR(20)
;
DROP TABLE If EXISTS members;
CREATE TABLE members
(
member_id VARCHAR(20) PRIMARY KEY,	
member_name VARCHAR(25),	
member_address VARCHAR(75),	
reg_date DATE
);

DROP TABLE If EXISTS return_status;
CREATE TABLE return_status
(
return_id VARCHAR(10) PRIMARY KEY,
issued_id VARCHAR(10), --FK
return_book_name VARCHAR(75),
return_date DATE,
return_book_isbn VARCHAR(10) --FK
);

DROP TABLE If EXISTS issued_status;
CREATE TABLE issued_status
(
issued_id VARCHAR(10) PRIMARY KEY,
issued_member_id VARCHAR(10), --FK
issued_book_name VARCHAR(75),	
issued_date Date,
issued_book_isbn VARCHAR(35), --FK	
issued_emp_id VARCHAR(15) --FK
);

-- FORIEGN KEY
ALTER TABLE issued_status
ADD CONSTRAINT fk_members
FOREIGN KEY (issued_member_id)
REFERENCES members(member_id);

ALTER TABLE issued_status
ADD CONSTRAINT fk_books
FOREIGN KEY (issued_book_isbn)
REFERENCES books(isbn);

ALTER TABLE issued_status
ADD CONSTRAINT fk_employees
FOREIGN KEY (issued_emp_id )
REFERENCES employees(emp_id);

ALTER TABLE employees
ADD CONSTRAINT fk_branch
FOREIGN KEY (branch_id )
REFERENCES branch(branch_id);


ALTER TABLE return_status
ADD CONSTRAINT fk_issued_status
FOREIGN KEY (issued_id )
REFERENCES issued_status(issued_id);
```

## 2)CRUD OPERATIONS ##
Here we perform Create, Read, Update, and Delete operations on the data.

**Task 1. Create a New Book Record -- "978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co**

```sql
INSERT INTO books( isbn, book_title, category, rental_price, status, author, publisher )

VALUES
('978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co')
SELECT * FROM books;
```

**Task 2: Update an Existing Member's Address**

```sql
Select * FROM members 
UPDATE members
SET member_address = '125 main st'
WHERE members.member_id = 'C101'
```

**Task 3: Delete a Record from the Issued Status Table**
-- Objective: Delete the record with issued_id = 'IS121' from the issued_status table.

```SQL
DELETE FROM issued_status
WHERE issued_id ='IS121'
```

**Task 4: Retrieve All Books Issued by a Specific Employee**
-- Objective: Select all books issued by the employee with emp_id = 'E101'.

```SQL
Select * from issued_status
where issued_emp_id = 'E101'
```

**Task 5: List Members Who Have Issued More Than One Book**
-- Objective: Use GROUP BY to find members who have issued more than one book.

```sql
SELECT issued_emp_id, Count(issued_id) as total_book_issed
From issued_status
Group by issued_emp_id
Having Count(issued_id) > 1;
```
## 3)CTAS(Create Table as Select statement)
**Task 6: Create Summary Tables:**
-- Used CTAS to generate new tables based on query results-each book and total book_issued_cnt**
-- Create this table so you dont have to write code every single time- can use to check monthly orders or weekly orders

```sql
CREATE TABLE books_counts
AS
Select 
 b.isbn, b.book_title,
 COUNT(ist.issued_book_isbn) as no_issued
from books b 
JOIN issued_status ist
on ist.issued_book_isbn = b.isbn
Group by 1,2
```

**Task7: Find Total Rental Income by Category:**

```sql
SELECT b.category, SUM(b.rental_price), Count(*) 
FROM books b
JOIN issued_status ist
on ist.issued_book_isbn = b.isbn
Group by 1
```

**Task 8: List Employees with Their Branch Manager's Name and their branch details:**

```sql
SELECT e1.*, e2.emp_name as Manager, b.manager_id FROM branch b
JOIN employees e1 
on e1.branch_id = b.branch_id
JOIN employees e2 on
b.manager_id = e2.emp_id
```

**Task 9: Create a Table of Books with Rental Price Above a Certain Threshold:**

```sql
Create TABLE expensive_books as
Select * from books
Where rental_price >8
```

**Task 10: Retrieve the List of Books Not Yet Returned**

```sql
SELECT DISTINCT(ist.issued_book_name) FROM issued_status ist
LEFT JOIN return_status rs
ON rs.issued_id= ist.issued_id
Where rs.return_id is null
```
## 4)SQL Queries ##

**TASK 11: Identify Members with Overdue Books**
--Write a query to identify members who have overdue books (assume a 30-day return period).
--Display the member's_id, member's name, book title, issue date, and days overdue.

```sql
SELECT 
ist.issued_member_id, m.member_name, 
bk.book_title, ist.issued_date, rs.return_date,
'2024-08-24'::date - ist.issued_date AS over_dues_days
FROM issued_status ist 
JOIN 
members m
 ON m.member_id = ist.issued_member_id
JOIN 
books bk
 ON bk.isbn = ist.issued_book_isbn
LEFT JOIN 
return_status rs
 ON rs.issued_id = ist.issued_id
WHERE 
 rs.return_date IS NULL
 AND '2024-08-24'::date - ist.issued_date> 30
ORDER BY 1
```

**Task 12: Branch Performance Report**
--Create a query that generates a performance report for each branch, showing the number of books issued, the number of books returned, and the total revenue generated from book rentals.

```sql
Select 
bh.branch_id, 
bh.manager_id,
Count(ist.issued_id) as no_books_issued, 
Count(rs.return_id) as no_books_returned,
SUM(bk.rental_price) as total_revenue
FROM issued_status ist
left join employees ON employees.emp_id = ist.issued_emp_id
left join branch bh 
on bh.branch_id = employees.branch_id
left join books bk
on ist.issued_book_isbn = bk.isbn
left join return_status rs
on rs.issued_id = ist.issued_id 
Group by 1, 2
```

**Task 13: CTAS: Create a Table of Active Members**
--Use the CREATE TABLE AS (CTAS) statement to create a new table active_members containing members who have issued at least one book in the last 2 months.

```sql
CREATE TABLE active_members
AS
Select * FROM members
where member_id in
(
Select 
DISTINCT issued_member_id
from issued_status
where issued_date > '2024-04-10'
) 
```

**Task 14: Find Employees with the Most Book Issues Processed**
-- Write a query to find the top 3 employees who have processed the most book issues. Display the employee name, number of books processed, and their branch.

```sql
SELECT e.emp_name,b.* , COUNT(ist.issued_book_name) as total_books_issued
FROM employees e
JOIN issued_status ist
on e.emp_id = ist.issued_emp_id
JOIN branch b
on e.branch_id = b.branch_id
Group by 1,2 
order by total_books_issued desc
LIMIT 3 
```

