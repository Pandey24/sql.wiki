<details>
 <summary> <b> How to pass list in store procedure? </b> </summary>
 * (i have to insert whole csv data, with columns condition)
<html>
<body>
<p>In <strong>SQL Server</strong>, the <strong>correct &amp; scalable way</strong> to pass a list (or whole CSV rows) to a stored procedure is <strong>Table-Valued Parameters (TVP)</strong>.<br>This is exactly what interviewers expect 👍</p><hr><h2>✅ Best Approach: Table-Valued Parameter (TVP)</h2><h3>1️⃣ Create a User-Defined Table Type</h3><p>This defines the structure of your CSV data.</p><pre><code class="language-sql">CREATE TYPE CsvDataType AS TABLE
(
    Name NVARCHAR(100),
    Age INT,
    City NVARCHAR(100)
)
</code></pre><hr><h3>2️⃣ Create Stored Procedure</h3><p>You can apply <strong>column conditions</strong> inside the SP.</p><pre><code class="language-sql">CREATE PROCEDURE InsertCsvData
    @CsvData CsvDataType READONLY
AS
BEGIN
    INSERT INTO Employee (Name, Age, City)
    SELECT Name, Age, City
    FROM @CsvData
    WHERE Age &gt; 18   -- column condition
END
</code></pre><p>📌 <code inline="">READONLY</code> is <strong>mandatory</strong> for TVP.</p><hr><h3>3️⃣ Pass List from C# (.NET)</h3><p>Used when inserting <strong>whole CSV file data</strong>.</p><pre><code class="language-csharp">DataTable dt = new DataTable();
dt.Columns.Add("Name", typeof(string));
dt.Columns.Add("Age", typeof(int));
dt.Columns.Add("City", typeof(string));

dt.Rows.Add("Rahul", 25, "Delhi");
dt.Rows.Add("Amit", 17, "Indore"); // will be skipped

SqlCommand cmd = new SqlCommand("InsertCsvData", con);
cmd.CommandType = CommandType.StoredProcedure;

SqlParameter param = cmd.Parameters.AddWithValue("@CsvData", dt);
param.SqlDbType = SqlDbType.Structured;
param.TypeName = "CsvDataType";

cmd.ExecuteNonQuery();
</code></pre><hr><h2>🔹 Why TVP is Best</h2><ul><li><p>✔ Fast (bulk insert)</p></li><li><p>✔ Secure (no SQL injection)</p></li><li><p>✔ Clean logic inside SP</p></li><li><p>✔ Ideal for CSV / Excel upload</p></li><li><p>✔ Interview-preferred answer</p></li></ul><hr><h2>❌ Alternatives (Not Recommended for CSV)</h2>
Method | Why Not
-- | --
Comma separated string | Slow, parsing needed
XML | Heavy & verbose
JSON | Extra parsing
Loop insert | Very slow

<hr><h2>🧠 Interview One-Liner</h2><blockquote><p><em>To pass a list or CSV data to a stored procedure in SQL Server, we use Table-Valued Parameters (TVP), which allow bulk data insertion with conditions efficiently.</em></p></blockquote><p>If you want, I can also show:</p><ul><li><p>CSV → TVP mapping</p></li><li><p>JSON → SQL insert</p></li><li><p>BulkCopy vs TVP comparison</p></li></ul>
</body>
</html>

<html>
<body>

Feature | Normal Table | Table Type (TVP)
-- | -- | --
Stores data permanently | ✅ Yes | ❌ No
Has physical storage | ✅ Yes | ❌ No
Used in SELECT / INSERT directly | ✅ Yes | ❌ No
Can be passed to Stored Procedure | ❌ No | ✅ Yes
Exists without procedure execution | ✅ Yes | ❌ No
Acts like a variable | ❌ | ✅ Yes


</body>
</html>
</details>

<details>
 <summary> <b>
### SQL Isolation lavel
</b> </summary>
<html>
<body>

Isolation Level | Prevents Dirty Read | Prevents Non-repeatable Read | Prevents Phantom Read | Notes
-- | -- | -- | -- | --
Read Uncommitted | ❌ | ❌ | ❌ | Fastest, risky
Read Committed (default) | ✅ | ❌ | ❌ | Default in SQL Server
Repeatable Read | ✅ | ✅ | ❌ | Locks read rows
Serializable | ✅ | ✅ | ✅ | Strictest, may block
Snapshot | ✅ | ✅ | ✅ | No blocking, row-versioned


</body>
</html>

Example
-- Transaction 1
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRAN
SELECT * FROM Orders WHERE CustomerID = 1  -- Sees 5 orders
-- Transaction 2 inserts a new order and commits
SELECT * FROM Orders WHERE CustomerID = 1  -- Still sees 5 orders (snapshot)

###  Handle Lists in Stored Procedures

```sql
CREATE TYPE IdList AS TABLE
(
    Id INT
);

CREATE PROCEDURE GetEmployeesByIds
    @Ids IdList READONLY
AS
BEGIN
    SELECT * 
    FROM Employees
    WHERE EmployeeID IN (SELECT Id FROM @Ids);
END

```
</details>

<details>
 <summary> <b> Update records when it have value in Store procedure </b></summary>

```sql

UPDATE Employees
SET
    Name = CASE WHEN @Name IS NOT NULL THEN @Name ELSE Name END,
    Email = CASE WHEN @Email IS NOT NULL THEN @Email ELSE Email END,
    Salary = CASE WHEN @Salary IS NOT NULL THEN @Salary ELSE Salary END,
    DeptId = CASE WHEN @DeptId IS NOT NULL THEN @DeptId ELSE DeptId END
WHERE EmpId = @EmpId;

---or

CREATE PROCEDURE UpdateEmployee
(
    @EmpId INT,
    @Name NVARCHAR(100) = NULL,
    @Email NVARCHAR(100) = NULL,
    @Salary DECIMAL(10,2) = NULL,
    @DeptId INT = NULL
)
AS
BEGIN
    UPDATE Employees
    SET
        Name = COALESCE(@Name, Name),
        Email = COALESCE(@Email, Email),
        Salary = COALESCE(@Salary, Salary),
        DeptId = COALESCE(@DeptId, DeptId)
    WHERE EmpId = @EmpId;
END

```
</details>
### How to get second/third/nth no highest salary of a employee
https://www.programiz.com/sql/online-compiler/
```sql
-- Create the employee table
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    salary DECIMAL(10, 2)
);

-- call sql
DECLARE @myIds IdList;
INSERT INTO @myIds VALUES (1), (3), (5);

EXEC GetEmployeesByIds @myIds;

2. Comma-Separated String (Quick & Dirty Way)
  @IdList NVARCHAR(MAX)
--calll EXEC GetEmployeesByIds '1,3,5';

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
## Difference between

  * Indexes (cluster vs non-cluster)
  * temp #temp vs ##temp vs table variable
  * What are mazic tables (inserted & deleted)
  * cte vs temp table





