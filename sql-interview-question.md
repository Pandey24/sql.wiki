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

<details>
 <summary> <b>### How to get second/third/nth no highest salary of a employee</b></summary>

```sql
* Best way
SELECT Salary
FROM (
    SELECT Salary,
           RANK() OVER (ORDER BY Salary DESC) AS rn
    FROM Employee
) t
WHERE rn = @N;
```
* Using OFFSET FETCH (SQL Server 2012+)
```sql
SELECT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET @N-1 ROWS
FETCH NEXT 1 ROW ONLY;

```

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
</details>

<details>
 <summary> <b>
### Find and delete duplicate records
</b> </summary>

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
</details>
 </summary> 

<details>
 <summary> <b>
* use a common table expression (CTE) 
</b>
 </summary> 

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
</details>

<details>
 <summary> <b>
* more ...
</b>
 </summary> 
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
</details>

## Difference between

  * Indexes (cluster vs non-cluster)
  * temp #temp vs ##temp vs table variable
  * What are mazic tables (inserted & deleted)
  * cte vs temp table





