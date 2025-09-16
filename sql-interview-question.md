### How to get second/third/nth no highest salary of a employee
https://www.programiz.com/sql/online-compiler/
```sql
-- Create the employee table
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    salary DECIMAL(10, 2)
);

-- Insert 10 records into the employee table
INSERT INTO employee (employee_id, employee_name, salary) VALUES
    (1, 'John Doe', 60000.00),
    (2, 'Jane Smith', 70000.00),
    (3, 'Bob Johnson', 55000.00),
    (4, 'Alice Williams', 80000.00),
    (5, 'Charlie Brown', 65000.00),
    (6, 'Eva Davis', 75000.00),
    (7, 'Frank Miller', 50000.00),
    (8, 'Grace Wilson', 90000.00),
    (9, 'David Lee', 62000.00),
    (10, 'Sophia White', 72000.00);

-- Create Departments table
CREATE TABLE Departments (
    DeptId INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

-- Insert sample departments
INSERT INTO Departments (DeptId, DeptName) VALUES
(10, 'HR'),
(20, 'Finance'),
(30, 'IT'),
(40, 'Sales'),
(50, 'Marketing'); -- extra department with no employees yet

```
* using limit and offset
```sql
select employee_name,salary
from Employee
order by salary desc
limit 1 offset 2
```
* using rank/windows function
```sql
--department wise (2nd largest)
select * from (
select e.EmpName, d.DeptName, row_number () over(partition by e.DeptId order by Salary desc) row
  from Employees as e
join departments d on e.DeptId=d.DeptId
 )  where row=2
```
*Using Subqueries:
```sql
SELECT TOP 1 Salary
FROM EmployeeSalary
WHERE Salary NOT IN (
   SELECT TOP 2 Salary
   FROM EmployeeSalary
   ORDER BY Salary DESC
)
ORDER BY Salary DESC;

```
### Find and delete duplicate records

```sql
-- Create the  table
CREATE TABLE student (
    ID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Gender CHAR(1)
);

-- Insert some sample data with duplicates
INSERT INTO student VALUES
(1, 'John', 'Doe', 'M'),
(2, 'Jane', 'Smith', 'F'),
(3, 'Bob', 'Johnson', 'M'),
(4, 'Alice', 'Williams', 'F'),
(5, 'John', 'Doe', 'M'),  -- Duplicate
(6, 'Jane', 'Smith', 'F'); -- Duplicate

```
* use a common table expression (CTE) 
```sql
--Find
select * from (
select ID,FirstName,LastName,Gender, row_number() over(partition by FirstName,LastName,Gender order by ID ) row 
from student
) cte where row > 1

with stdcte as (
select ID,FirstName,LastName,Gender, row_number() over(partition by FirstName,LastName,Gender order by ID ) row 
from student
) 
select * from stdcte where row > 1
--delete from stdcte where row > 1
```

### Reverse the gender
using case
```sql
--select Firstname,case when gender='F' then 'M' else 'F' end from student

update Student set gender= case when gender='F' then 'M' else 'F' end
```

### Ranking function 

```sql
CREATE TABLE scores (
    student_name VARCHAR(50),
    score INT
);

INSERT INTO scores VALUES ('Alice', 90);
INSERT INTO scores VALUES ('Bob', 85);
INSERT INTO scores VALUES ('Charlie', 90);
INSERT INTO scores VALUES ('David', 92);
INSERT INTO scores VALUES ('Eva', 85);

```
#### ROW_NUMBER():
Assigns a unique number to each row within a partition of a result set.
```sql
SELECT
    student_name,
    score,
    ROW_NUMBER() OVER (ORDER BY score DESC) AS row_number
FROM
    scores;

```
#### RANK():
assign a unique rank to each distinct row within a partition of a result set.
```sql
SELECT
    student_name,
    score,
    RANK() OVER (ORDER BY score DESC) AS rank
FROM
    scores;
```
#### DENSE_RANK():
Similar to RANK(), but without gaps between the rank values. If two rows have the same values, they receive the same rank, and the next rank is skipped.
```sql
SELECT
    student_name,
    score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS rank
FROM
    scores;
```
### Reverse the gender

```sql
```






