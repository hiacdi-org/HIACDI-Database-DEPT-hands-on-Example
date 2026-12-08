## Hands-on Class Activity
###  Speeding up Queries with Indexes

---
### Part 1
First, try running this query without an index:
```sql
SELECT 
    employeeNumber, 
    lastName, 
    firstName
FROM
    employees
WHERE
    jobTitle = 'Sales Rep';
```
Use the **CREATE INDEX** statement to create a new index for a table.

Now create an index to make the search faster:
```sql
CREATE INDEX idxTitle ON employees(jobTitle);
```
Check if the index was created:
```sql
SHOW INDEXES FROM employees;
```
Test the performance plan:
```sql
EXPLAIN SELECT 
    employeeNumber, 
    lastName, 
    firstName
FROM
    employees
WHERE
    jobTitle = 'Sales Rep';
```
---
### Part 2:
### MySQL DROP INDEX statement
Use the **DROP INDEX** statement to remove an existing index.
```sql
DROP INDEX idxTitle ON employees;
```
---
### Part 3:
### MySQL CREATE USER statement
To create a new user in the MySQL database, you use the **CREATE USER** statement.

Let’s create a new user:
```sql
CREATE USER fatuma@localhost IDENTIFIED BY '1234';
```
To show the users on the current MySQL Server:
```sql
SELECT user FROM mysql.user;
```
---
### Part 4:
### Change MySQL User Password
To change the password of the a user use the **ALTER** … IDENTIFIED BY statement
```sql
ALTER USER fatuma@localhost IDENTIFIED BY 'abcd'; -- new password
```
###  MySQL RENAME USER statement
The **RENAME USER** statement allows you to rename one or more existing user accounts.
```sql
RENAME USER 'fatuma'@'localhost' TO 'najma'@'localhost';
```
###  MySQL DROP USER statement
To remove a user account from the MySQL Server, you use the **DROP USER** statement as follows:
```sql
DROP USER najma@localhost;
```
---
### Part 5
###  MySQL GRANT statement
You use the **GRANT** statement to assign one or more privileges to a user account.

**Global Privileges**

To grant all privileges in all databases in the current database server
```sql
GRANT ALL ON *.* TO fatuma@localhost;
```
To show the privileges assigned to fatuma
```sql
SHOW GRANTS FOR fatuma@localhost;
```
**Database Privileges**

Apply to all objects within a specific database (all tables, views, etc. in that database).
```sql
-- create a new user
CREATE USER mercy@localhost IDENTIFIED BY '1234';
-- giving access to one database only
GRANT SELECT, INSERT, UPDATE, DELETE ON salesdb.* TO 'mercy'@'localhost';
```
**Table Privileges**

Apply to specific tables within a database.
```sql
-- create a new user
CREATE USER gerald@localhost IDENTIFIED BY '1234';
-- giving access to only one table inside the database.
GRANT SELECT, INSERT ON salesdb.customers TO 'gerald'@'localhost';
```
---
