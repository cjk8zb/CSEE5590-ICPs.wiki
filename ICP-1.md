Write a document and include your CQL screen shots for the commands below. Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice. You have the flexibility to change data according to your requirements.

```sql
CREATE KEYSPACE test WITH REPLICATION={'class': 'SimpleStrategy', 'replication_factor': 3};
USE test;
```
![CREATE KEYSPACE](Images/ICP1/Start.png)

1. List the empno, ename, jobtitle, and hiredate of employee from the employee table.

	```sql
	CREATE TABLE employees (
		empno INT PRIMARY KEY, ename TEXT, jobtitle TEXT, hiredate DATE);
		
	INSERT INTO employees (empno, ename, hiredate, jobtitle) 
	VALUES (1, 'Cam', '2018-01-01', 'Clerk');
	
	INSERT INTO employees (empno, ename, hiredate, jobtitle) 
	VALUES (2, 'Billy', '2015-03-22', 'HR');
	
	INSERT INTO employees (empno, ename, hiredate, jobtitle) 
	VALUES (3, 'Joe', '1980-12-17', 'Clerk');
	
	SELECT empno, ename, jobtitle, hiredate FROM employees;
	```

	| empno | ename | jobtitle | hiredate   |
	|------:|------:|---------:|-----------:|
	|     1 |   Cam |    Clerk | 2018-01-01 |
	|     2 | Billy |       HR | 2015-03-22 |
	|     3 |   Joe |    Clerk | 1980-12-17 |

	![Question 1](Images/ICP1/1.png)


2. List the name, salary of the employees who are clerks.

	```sql
	ALTER TABLE employees ADD salary INT;
	UPDATE employees SET salary = 100 WHERE empno = 1;
	UPDATE employees SET salary = 1500 WHERE empno = 2;
	UPDATE employees SET salary = 2500 WHERE empno = 3;
	SELECT ename, salary FROM employees WHERE jobtitle = 'Clerk' ALLOW FILTERING;
	```

	| ename | salary |
	|------:|-------:|
	|   Cam |    100 |
	|   Joe |   2500 |

	![Question 2](Images/ICP1/2.png)


3. List the name, job, salary of every employee joined on 'December 17, 1980'.

	```sql
	SELECT ename, jobtitle, salary FROM employees WHERE hiredate = '1980-12-17' ALLOW FILTERING;
	```

	| ename | jobtitle | salary |
	|------:|---------:|-------:|
	|   Joe |    Clerk |   2500 |

	![Question 3](Images/ICP1/3.png)


4. List name and annual salary of all the employees.

	```sql
	SELECT ename, salary FROM employees;
	```

	| ename | salary |
	|------:|-------:|
	|   Cam |    100 |
	| Billy |   1500 |
	|   Joe |   2500 |

	![Question 4](Images/ICP1/4.png)


5. List the department name & deptno for departments having deptno >= 20

	```sql
	ALTER TABLE employees ADD deptno  INT;
	ALTER TABLE employees ADD deptname TEXT;
	UPDATE EMPLOYEES SET deptno = 1, deptname = 'R&D' WHERE empno = 1;
	UPDATE EMPLOYEES SET deptno = 1, deptname = 'R&D' where empno = 2;
	UPDATE EMPLOYEES SET deptno = 22, deptname = 'Legal' where empno = 3;
	SELECT deptname, deptno FROM employees WHERE deptno >= 20 ALLOW FILTERING;
	```

	| deptname | deptno |
	|---------:|-------:|
	|    Legal |     22 |

	![Question 5](Images/ICP1/5.png)


6. Display employees' names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.

	```sql
	ALTER TABLE employees ADD manager INT;
	UPDATE EMPLOYEES SET manager = 0 WHERE empno = 1;
	UPDATE EMPLOYEES SET manager = 2 WHERE empno = 2;
	SELECT ename, salary, manager FROM employees WHERE salary = 500 ALLOW FILTERING;
	```

	| ename | salary | manager |
	|------:|-------:|--------:|

	![Question 6](Images/ICP1/6.png)


7. Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.
