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
select * from(
select employee_name,salary,dense_rank(order by salary desc) rank1
from Employee
) emp where rank=3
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


