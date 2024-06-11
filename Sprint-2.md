```sql
USE MovieRental;
SET GLOBAL local_infile=1;

LOAD DATA LOCAL INFILE 'Downloads/movies.csv'
INTO TABLE Movie
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Movie LIMIT 5;

SET GLOBAL local_infile=0;

```

```sql
USE MovieRental;
SET GLOBAL local_infile=1;

LOAD DATA LOCAL INFILE 'Downloads/users.csv'
INTO TABLE User
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM User LIMIT 5;

SET GLOBAL local_infile=0;

```

```sql
USE MovieRental;
SET GLOBAL local_infile=1;

LOAD DATA LOCAL INFILE 'Downloads/clerks.csv'
INTO TABLE Clerk
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Clerk LIMIT 5;

SET GLOBAL local_infile=0;

```