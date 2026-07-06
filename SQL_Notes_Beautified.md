# SQL Notes

## Database Setup

``` sql
CREATE DATABASE ORG;

SHOW DATABASES;

USE ORG;

CREATE TABLE Worker (
    WORKER_ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    FIRST_NAME CHAR(25),
    LAST_NAME CHAR(25),
    SALARY INT(15),
    JOINING_DATE DATETIME,
    DEPARTMENT CHAR(25)
);

INSERT INTO Worker
    (WORKER_ID, FIRST_NAME, LAST_NAME, SALARY, JOINING_DATE, DEPARTMENT)
VALUES
    (001, 'Monika', 'Arora', 100000, '14-02-20 09.00.00', 'HR'),
    (002, 'Niharika', 'Verma', 80000, '14-06-11 09.00.00', 'Admin'),
    (003, 'Vishal', 'Singhal', 300000, '14-02-20 09.00.00', 'HR'),
    (004, 'Amitabh', 'Singh', 500000, '14-02-20 09.00.00', 'Admin'),
    (005, 'Vivek', 'Bhati', 500000, '14-06-11 09.00.00', 'Admin'),
    (006, 'Vipul', 'Diwan', 200000, '14-06-11 09.00.00', 'Account'),
    (007, 'Satish', 'Kumar', 75000, '14-01-20 09.00.00', 'Account'),
    (008, 'Geetika', 'Chauhan', 90000, '14-04-11 09.00.00', 'Admin');
    
    INSERT INTO Worker
    (WORKER_ID, FIRST_NAME, LAST_NAME, SALARY, JOINING_DATE, DEPARTMENT)
VALUES
    (009, 'Monika', 'Arora', 100000, '14-02-20 09.00.00', NULL);
    
    CREATE TABLE Bonus (
    WORKER_REF_ID INT,
    BONUS_AMOUNT INT(10),
    BONUS_DATE DATETIME,
    FOREIGN KEY (WORKER_REF_ID)
        REFERENCES Worker(WORKER_ID)
        ON DELETE CASCADE
);

INSERT INTO Bonus
    (WORKER_REF_ID, BONUS_AMOUNT, BONUS_DATE)
VALUES
    (001, 5000, '16-02-20'),
    (002, 3000, '16-06-11'),
    (003, 4000, '16-02-20'),
    (001, 4500, '16-02-20'),
    (002, 3500, '16-06-11');
    
    CREATE TABLE Title (
    WORKER_REF_ID INT,
    WORKER_TITLE CHAR(25),
    AFFECTED_FROM DATETIME,
    FOREIGN KEY (WORKER_REF_ID)
        REFERENCES Worker(WORKER_ID)
        ON DELETE CASCADE
);
INSERT INTO Title
    (WORKER_REF_ID, WORKER_TITLE, AFFECTED_FROM)
VALUES
    (001, 'Manager', '2016-02-20 00:00:00'),
    (002, 'Executive', '2016-06-11 00:00:00'),
    (008, 'Executive', '2016-06-11 00:00:00'),
    (005, 'Manager', '2016-06-11 00:00:00'),
    (004, 'Asst. Manager', '2016-06-11 00:00:00'),
    (007, 'Executive', '2016-06-11 00:00:00'),
    (006, 'Lead', '2016-06-11 00:00:00'),
    (003, 'Lead', '2016-06-11 00:00:00');
    
    
    
    
    
    
    
    
    SHOW TABLES;
    
    SELECT FIRST_NAME,SALARY FROM Worker WHERE SALARY > 30000;
    
    -- BETWEEN - range
    SELECT FIRST_NAME,SALARY FROM Worker WHERE SALARY BETWEEN 80000 AND 100000;
    
    -- IN -> reduce OR statements 
    SELECT * FROM Worker WHERE DEPARTMENT = 'HR' OR DEPARTMENT = 'Account';
    SELECT * FROM Worker WHERE DEPARTMENT IN ("HR",'Account');
    
```

## AND/OR/NOT

``` sql
    -- AND/OR/NOT
    SELECT * FROM Worker WHERE DEPARTMENT = 'HR' AND DEPARTMENT='Admin';
    SELECT * FROM Worker WHERE DEPARTMENT = 'HR' OR DEPARTMENT='Admin';
    SELECT * FROM Worker WHERE DEPARTMENT NOT IN ("HR",'Account');
    
```

## IS NULL

``` sql
    -- IS NULL
    SELECT * FROM Worker WHERE DEPARTMENT IS NULL;
    
```

## WILDCARD \\ PATTERN SEARCH

``` sql
    -- WILDCARD \\ PATTERN SEARCH
    SELECT FIRST_NAME FROM Worker WHERE FIRST_NAME LIKE '%k_'; -- LAST SECOND LETTER IS K
    
    SELECT FIRST_NAME FROM Worker WHERE FIRST_NAME LIKE '%k%'; -- STRING CONTAINS A K LETTER
    
```

## SORTING = ORDER BY

``` sql
    -- SORTING = ORDER BY
    SELECT * FROM Worker ORDER BY SALARY ASC; -- or desc, BY DEFAULT ASC
    
```

## DISTCINCT

``` sql
    -- DISTCINCT
    SELECT DISTINCT DEPARTMENT FROM Worker ;
    
```

## GROUP BY

``` sql
    -- GROUP BY
    SELECT DEPARTMENT,COUNT(*) AS DEPT_CT FROM Worker GROUP BY DEPARTMENT;
    SELECT DEPARTMENT,SUM(SALARY) FROM Worker GROUP BY DEPARTMENT;
    SELECT DEPARTMENT,AVG(SALARY) AS AVG_SAL FROM Worker GROUP BY DEPARTMENT ORDER BY AVG_SAL;
    SELECT DEPARTMENT,MIN(SALARY) FROM Worker GROUP BY DEPARTMENT;
    SELECT DEPARTMENT,MAX(SALARY) FROM Worker GROUP BY DEPARTMENT;
    
```

## HAVING

``` sql
    -- HAVING
    SELECT DEPARTMENT, SUM(SALARY) AS TOATL_SAL FROM Worker GROUP BY DEPARTMENT HAVING TOATL_SAL>300000 ORDER BY TOATL_SAL DESC;
    
```

## DEPT WHERE NUMBER OF PEOPLE \> 2

``` sql
    -- DEPT WHERE NUMBER OF PEOPLE > 2
    SELECT DEPARTMENT, COUNT(DEPARTMENT) FROM Worker GROUP BY DEPARTMENT HAVING COUNT(DEPARTMENT) >2;
    
    
```

## DLL CONTRAINTS

``` sql
    -- DLL CONTRAINTS
    
```

## PRIMARY KEY

``` sql
    -- PRIMARY KEY
     CREATE TABLE TEST (id INT PRIMARY KEY, name CHAR(10));
     CREATE TABLE TEST2 (id INT , name CHAR(10),PRIMARY KEY(id));
     
     -- foreign key
     CREATE TABLE TEST4 (id INT PRIMARY KEY, date DATE,cust_id INT, FOREIGN KEY (cust_id) REFERENCES TEST(id));
     
```

## UNIQUE

``` sql
     -- UNIQUE
     CREATE TABLE TEST5 (id INT PRIMARY KEY, name VARCHAR(25) UNIQUE);
     INSERT INTO TEST5 VALUES(1,"PSG");
     SELECT * FROM TEST5;
     INSERT INTO TEST5 VALUES(2,"PSG");
     
```

## CHECK

``` sql
     -- CHECK
     CREATE TABLE TEST6 (ID INT PRIMARY KEY, AGE INT, CONSTRAINT AGE_CHECK CHECK(AGE>18));
     INSERT INTO TEST6 VALUES(1,19);
     INSERT INTO TEST6 VALUES(1,18);
     
```

## DEFAULT

``` sql
     -- DEFAULT
     DROP TABLE TEST7;
     CREATE TABLE TEST7(ID INT PRIMARY KEY AUTO_INCREMENT,BALANCE INT DEFAULT 0);
     INSERT INTO TEST7 (ID)VALUES (1);
     INSERT INTO TEST7 ()VALUES ();
     SELECT * FROM TEST7;
     
     
```

## ALTER TABLE

``` sql
     -- ALTER TABLE
     CREATE TABLE TEST7(ID INT PRIMARY KEY AUTO_INCREMENT,BALANCE INT DEFAULT 0);
```

## ADD -\> ADDS COLUMN TO TABLE

``` sql
     -- ADD -> ADDS COLUMN TO TABLE
     ALTER TABLE TEST7 ADD COL1 CHAR(4), ADD COL3 INT UNIQUE;
     INSERT INTO TEST7 VALUES(3,10,'E',8);
     SELECT * FROM TEST7;
     DESCRIBE TEST7;
     
```

## MODIFY modifies datatype of a column

``` sql
     -- MODIFY => modifies datatype of a column
     ALTER TABLE TEST7 MODIFY COL1 VARCHAR(6);
     SELECT * FROM TEST7;
     DESCRIBE TEST7;
     
```

## CHANGE COLUMN changes column name as well as datatype

``` sql
     -- CHANGE COLUMN => changes column name as well as datatype 
     ALTER TABLE TEST7 CHANGE COLUMN COL3 COL_CHANGED BIGINT;
     ALTER TABLE TEST7 CHANGE COLUMN COL_CHANGED COL_CHANGED2 BIGINT;
     
```

## DROP COLUMN delete a full col

``` sql
     -- DROP COLUMN => delete a full col
     ALTER TABLE TEST7 DROP COLUMN COL_CHANGED2;
     
```

## RENAME TO RENAMES A TABLE

``` sql
     -- RENAME TO => RENAMES A TABLE 
     ALTER TABLE TEST7 RENAME TO TEST77;
     SHOW TABLES;
     
```

## RENAME COLUMN RENAMES COLUMN WITHOUT NEEDING DATATYPE

``` sql
     -- RENAME COLUMN=> RENAMES COLUMN WITHOUT NEEDING DATATYPE
    DESCRIBE TEST7;
    ALTER TABLE TEST7 RENAME COLUMN COL1 TO COL6;
    
```

## DML

``` sql
    -- DML =>
    
```

## INSERT

``` sql
    -- INSERT 
    DESC TEST7;
    INSERT INTO TEST7 (ID,BALANCE,COL6) VALUES (11,11,'PP'),(12,23,'OO');
    INSERT INTO TEST7 (ID,BALANCE) VALUES (14,11),(15,23); -- SET DEFAULT VALUES WHERE NEEDED
    SELECT * FROM TEST7;
    
```

## UPDATE change some values

``` sql
    -- UPDATE => change some values
    UPDATE TEST7 SET COL6='ADDEDD' WHERE ID=14 OR ID=15;
    SET SQL_SAFE_UPDATES=0;
    UPDATE TEST7 SET BALANCE = BALANCE+1; -- MULTIPLE ROW CHANGE
    
```

## DELETE A ROW

``` sql
    -- DELETE A ROW
    DELETE FROM TEST7 WHERE ID=11;
    DELETE FROM TEST7; -- DELETE ALL ROWS
    
```

## ON DELETE CASCADE

``` sql
    -- ON DELETE CASCADE
    
    CREATE TABLE PARENT(id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(25),cash INT);
    DESC PARENT;
    INSERT INTO PARENT VALUES(1,"SHYAM",10);
    SELECT * FROM PARENT;
    CREATE TABLE CHILD (c_id INT PRIMARY KEY AUTO_INCREMENT, date DATE, p_id INT, FOREIGN KEY(p_id) REFERENCES PARENT(id));
    INSERT INTO CHILD VALUES(100,"2025-06-26",10); -- YOU CANNOT INSERT VALUE OF P_ID WHICH DONOT EXIST IN PARENT TABLE
    INSERT INTO CHILD VALUES(100,"2025-06-26",1); 
    
    DELETE FROM PARENT WHERE id=1; -- THIS WILL NOT WORK BECAUSE AN EMTRY CORRESSPONDING TO ID=1 IS IN CHILD TABLE
    SELECT* FROM CHILD;
    DESC CHILD;
    
    
    DROP TABLE PARENT;
    DROP TABLE CHILD;
    
    CREATE TABLE PARENT(id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(25),cash INT);
    INSERT INTO PARENT VALUES(1,"SHYAM",10);
    SELECT * FROM PARENT;
    CREATE TABLE CHILD (c_id INT PRIMARY KEY AUTO_INCREMENT, date DATE, p_id INT, FOREIGN KEY(p_id) REFERENCES PARENT(id) ON DELETE CASCADE);
    INSERT INTO CHILD VALUES(100,"2025-06-26",10); -- YOU CANNOT INSERT VALUE OF P_ID WHICH DONOT EXIST IN PARENT TABLE
    INSERT INTO CHILD VALUES(100,"2025-06-26",1); 
    
    SELECT * FROM PARENT;
    SELECT * FROM CHILD;
```

## BOTH ENTRIES FROM CHILD AND PARENT WILL BE DELETED

``` sql
    -- BOTH ENTRIES FROM CHILD AND PARENT WILL BE DELETED
    DELETE FROM PARENT WHERE id=1;
    
```

## IF PARENT ROW GET DELETED THE CHILD TABLES ROW CORRESPONDING TO THAT GETS NULL VALUES

``` sql
-- IF PARENT ROW GET DELETED THE CHILD TABLES ROW CORRESPONDING TO THAT GETS NULL VALUES  
DROP TABLE CHILD;
  INSERT INTO PARENT VALUES(1,"SHYAM",10);  
    CREATE TABLE CHILD (c_id INT PRIMARY KEY AUTO_INCREMENT, date DATE, p_id INT, FOREIGN KEY(p_id) REFERENCES PARENT(id) ON DELETE SET NULL); 
   INSERT INTO CHILD VALUES(100,"2025-06-26",1); 
   SELECT * FROM CHILD;
   DELETE FROM PARENT WHERE id=1;
   
```

## ON UPDATE CASCADE

``` sql
   -- ON UPDATE CASCADE
   DROP TABLE PARENT;
    DROP TABLE CHILD;
    
    CREATE TABLE PARENT(id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(25),cash INT);
    INSERT INTO PARENT VALUES(1,"SHYAM",10);
    SELECT * FROM PARENT;
    CREATE TABLE CHILD (c_id INT PRIMARY KEY AUTO_INCREMENT, date DATE, p_id INT, FOREIGN KEY(p_id) REFERENCES PARENT(id) ON UPDATE CASCADE);
    INSERT INTO CHILD VALUES(100,"2025-06-26",10); -- YOU CANNOT INSERT VALUE OF P_ID WHICH DONOT EXIST IN PARENT TABLE
    INSERT INTO CHILD VALUES(100,"2025-06-26",1); 
    
    SELECT * FROM PARENT;
    SELECT * FROM CHILD;
    
    UPDATE PARENT SET id=2 WHERE id=1; -- IT CHANGES ID IN PARENT AS WELL AS CHILD ROW CORRESPONDING TO THAT PARENT ID
    
```

## REPLACE WORK AS UPDATE IF ENTRY PRESENT OTHERWISE WORK AS INSERT

``` sql
    -- REPLACE => WORK AS UPDATE IF ENTRY PRESENT OTHERWISE WORK AS INSERT
    SELECT * FROM TEST7;
    
    REPLACE INTO TEST7 (ID,BALANCE,COL6) VALUES(13,5000,"LLL");
    REPLACE INTO TEST7 VALUES(13,9797,'NEWLY'); -- 13 WAS ALREADY PRESENT SO IT WILL UPDATE ITS VALUES
    
    REPLACE TEST7 SET BALANCE=9999; -- NEW ENTRY SINCE ID AUTO INCREMENT AND COL6 AS NULL
    REPLACE TEST7 SET ID=99,BALANCE=9999,COL6="UU"; -- ADDED NEW TUPLE
    REPLACE TEST7 SET ID=99,BALANCE=9999,COL6="UPDATED"; -- VALUES ALREADY PRENSENT TO UPDATE IT
    
    
```

## HERE SELECT WILL GIVE VALUES OD ID AND COL6 FROM THE TABLE TEST7 WHERE THE ID IS

``` sql
    -- HERE SELECT WILL GIVE VALUES OD ID AND COL6 FROM THE TABLE TEST7 WHERE THE ID IS 
```

## 99 AND THESE 2 VALUES WILL BE SAME AS IT WAS BUT BALANCE WILL BE SET TO NULL BUT SINCE ITS DEFAULT VALUE MUST BE 0 IT WILL BE SET TO 0

``` sql
    -- 99 AND THESE 2 VALUES WILL BE SAME AS IT WAS BUT BALANCE WILL BE SET TO NULL BUT SINCE ITS DEFAULT VALUE MUST BE 0 IT WILL BE SET TO 0

    REPLACE INTO TEST7 (ID,COL6) SELECT ID, COL6 FROM TEST7 WHERE ID=99; 
    
    
   
```

## Inner Join

``` sql
    -- Inner Join
    USE ORG;
    SHOW TABLES;
    DESC Worker;
    
    -- retrive all rows matching the foreign key values
    SELECT w.*,b.* FROM Worker AS w INNER JOIN Bonus AS b ON w.WORKER_ID=b.WORKER_REF_ID;
    
```

## Outer Join

``` sql
    -- Outer Join
    -- 1. Left join
    SELECT * FROM Worker AS w LEFT JOIN Bonus AS b ON w.WORKER_ID=b.WORKER_REF_ID;
    
    -- 2. Right join
    SELECT * FROM Worker AS w RIGHT JOIN Bonus AS b ON w.WORKER_ID=b.WORKER_REF_ID;
    
```

## 3. Full Join

``` sql
    -- 3. Full Join
    SELECT * FROM Worker AS w LEFT JOIN Bonus AS b ON w.WORKER_ID=b.WORKER_REF_ID
    UNION
    SELECT * FROM Worker AS w RIGHT JOIN Bonus AS b ON w.WORKER_ID=b.WORKER_REF_ID;
    
```

## Cross Join

``` sql
    -- Cross Join
    SELECT * FROM Worker CROSS JOIN Bonus;
    
```

## Self Join

``` sql
    -- Self Join
    SELECT * FROM Worker AS w1 INNER JOIN Worker AS w2 ON w1.WORKER_ID=w2.WORKER_ID;
    
    
```

## QUESTIONS

``` sql
    -- QUESTIONS
    CREATE TABLE employee (
    id INT PRIMARY KEY,
    fname VARCHAR(50),
    lname VARCHAR(50),
    age INT,
    emailID VARCHAR(100),
    PhoneNo VARCHAR(20),
    City VARCHAR(50)
);

CREATE TABLE client (
    id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    age INT,
    emailID VARCHAR(100),
    PhoneNo VARCHAR(20),
    City VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee(id)
);

CREATE TABLE project (
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    startdate DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee(id),
    FOREIGN KEY (clientID) REFERENCES client(id)
);

INSERT INTO employee (id, fname, lname, age, emailID, PhoneNo, City) VALUES
(1, 'Aman', 'Proto', 32, 'aman@gmail.com', '898', 'Delhi'),
(2, 'Yagya', 'Narayan', 44, 'yagya@gmail.com', '222', 'Palam'),
(3, 'Rahul', 'BD', 22, 'rahul@gmail.com', '444', 'Kolkata'),
(4, 'Jatin', 'Hermit', 31, 'jatin@gmail.com', '666', 'Raipur'),
(5, 'PK', 'Pandey', 21, 'pk@gmail.com', '555', 'Jaipur');

INSERT INTO client (id, first_name, last_name, age, emailID, PhoneNo, City, empID) VALUES
(1, 'Mac', 'Rogers', 47, 'mac@hotmail.com', '333', 'Kolkata', 3),
(2, 'Max', 'Poirier', 27, 'max@gmail.com', '222', 'Kolkata', 3),
(3, 'Peter', 'Jain', 24, 'peter@abc.com', '111', 'Delhi', 1),
(4, 'Sushant', 'Aggarwal', 23, 'sushant@yahoo.com', '45454', 'Hyderabad', 5),
(5, 'Pratap', 'Singh', 36, 'p@xyz.com', '77767', 'Mumbai', 2);

INSERT INTO project (id, empID, name, startdate, clientID) VALUES
(1, 1, 'A', '2021-04-21', 3),
(2, 2, 'B', '2021-03-12', 1),
(3, 3, 'C', '2021-01-16', 5),
(4, 3, 'D', '2021-04-27', 2),
(5, 5, 'E', '2021-05-01', 4);

```

## Q1 LIST ALL EMPLOYE ID'S, NAMES ALONG WITH PROJECT ALLOCATED TO THEM

``` sql
-- Q1 LIST ALL EMPLOYE ID'S, NAMES ALONG WITH PROJECT ALLOCATED TO THEM 

SELECT e.id,e.fname,e.lname,p.* FROM employee AS e INNER JOIN project AS p ON e.id=p.empId; 

-- Q2 Find all the employee id and their contact details who have been working from jaipur with the clients name working in hyderabad
    
    select e.*,c.first_name,c.last_name from employee as e INNER JOIN client as c ON e.id=c.empId where e.city='Jaipur' AND c.city='Hyderabad';
    
-- Q3 Find out each project allocated to each employee
SELECT e.*,p.* FROM  employee AS e LEFT JOIN project AS p ON p.empId=e.id;

-- Q4 List all the project along with employee's name and their respective allocated email id
SELECT p.*,e.* FROM project AS p LEFT JOIN employee AS e ON p.empId=e.id;

```

## Join without Join keyword

``` sql
-- Join without Join keyword
SELECT * FROM project,client WHERE project.clientId=client.id;
```

## Set operations

``` sql
-- Set operations

CREATE TABLE Dept1 (
    empid INT,
    name VARCHAR(50),
    role VARCHAR(50)
);
DROP TABLE Dept1;
INSERT INTO Dept1 (empid, name, role) VALUES
(1, 'A', 'engineer'),
(2, 'B', 'salesman'),
(3, 'C', 'manager'),
(4, 'D', 'salesman'),
(5, 'E', 'engineer');


CREATE TABLE Dept2 (
    empid INT,
    name VARCHAR(50),
    role VARCHAR(50)
);

INSERT INTO Dept2 (empid, name, role) VALUES
(3, 'C', 'manager'),
(6, 'F', 'marketing'),
(7, 'G', 'salesman');

-- Union 
SELECT * FROM Dept1;
SET SQL_SAFE_UPDATES = 1;
UPDATE Dept1 SET role = "manage" WHERE empid='3';
SELECT * FROM Dept1
UNION
SELECT * FROM Dept2; 

-- Interection

SELECT DISTINCT d.empid,d.name,d.role FROM Dept1 AS d INNER JOIN Dept2 USING(empid);
INSERT INTO Dept1 (empid, name, role) VALUES (3, 'D', 'managerrr');
DELETE FROM Dept1 WHERE role='managerrr';
```

## MINUS

``` sql
-- MINUS

SELECT * FROM Dept1 AS d1 LEFT JOIN Dept2 AS d2 USING(d1.empid) WHERE d2.empid IS NULL;
-- Or
SELECT * FROM Dept1 AS d1 LEFT JOIN Dept2 AS d2 ON d1.empid=d2.empid WHERE d2.empid IS NULL;

-- Q1 list all the employees who work in company
SELECT * FROM Dept1
UNION
SELECT * FROM Dept2; 

-- Q2 show all the employees who work as salesman
SELECT * FROM Dept1 WHERE role='salesman'
UNION
SELECT * FROM Dept2 WHERE role='salesman';
```

## OR

``` sql
-- OR
SELECT * FROM (SELECT * FROM Dept1
UNION
SELECT * FROM Dept2) AS T WHERE T.role='salesman';

-- Q3 List all employees who work for both the departments
-- intersection
select d1.* from Dept1 as d1 inner join Dept2 as d2 on d1.empid=d2.empid; 

-- list all the employees working in dept1 but not in dept 2
SELECT D1.* FROM Dept1 AS D1 LEFT JOIN Dept2 AS D2 ON D1.empid=D2.empid WHERE D2.empid IS NULL; -- DONOT WRITE = NULL
```

## SUBQUERIES

``` sql
-- SUBQUERIES
```

## WHERE CLAUSE IN SAME TABLE

``` sql
-- WHERE CLAUSE IN SAME TABLE
```

## EMPPLOYEES WITH AGE\>18

``` sql
-- EMPPLOYEES WITH AGE>18
SELECT * FROM employee WHERE age IN (SELECT age FROM employee WHERE age>18);
```

## WHERE CLAUSE IN DIFFERENT TABLES

``` sql
-- WHERE  CLAUSE IN DIFFERENT TABLES
```

## EMPLOYEES WHO WORK ON MORE THAN ONE PROJECT

``` sql
-- EMPLOYEES WHO WORK ON MORE THAN ONE PROJECT 
SELECT * FROM employee WHERE id IN (SELECT empId FROM project GROUP BY empId HAVING COUNT(empId)>1);
```

## SINGLE VALUED SUB QUERY

``` sql
-- SINGLE VALUED SUB QUERY
```

## EMP DETAILS HAVING AGE GREATER THAN AVERAGE AGE

``` sql
-- EMP DETAILS HAVING AGE GREATER THAN AVERAGE AGE
SELECT * FROM employee WHERE age >  (SELECT AVG(age) FROM employee);
```

## FROM CLAUSE

``` sql
-- FROM CLAUSE
-- SELECT MAX AGE OF PERSON WHOSE FIRST NAME HAS 'a'

    SELECT * FROM (SELECT * FROM employee WHERE fname LIKE '%a%' ) AS T ORDER BY AGE DESC LIMIT 1;
    SELECT MAX(AGE) FROM ( SELECT * FROM employee WHERE fname LIKE '%a%') AS T;
    
```

## correlated subquery outer query depends on inner and inner depends upon outer

``` sql
-- correlated subquery => outer query depends on inner and inner depends upon outer
USE ORG;
SELECT  * FROM employee AS e1 WHERE 3= (SELECT COUNT(e2.age) FROM employee AS e2 WHERE e2.age>=e1.age);
```

## VIEW

``` sql
-- VIEW
SELECT * FROM employee;
```

## CREATING VIEW

``` sql
-- CREATING VIEW
CREATE VIEW MY_VIEW AS SELECT fname,lname from employee;
```

## VIEWING

``` sql
-- VIEWING
SELECT * FROM MY_VIEW;

    
```
