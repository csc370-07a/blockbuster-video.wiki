# Modifications to SQL

## Updated ERD

![ERD-Sprint2](https://github.com/csc370-07a/blockbuster-video/assets/60272930/c6f949bc-f24d-46af-9df5-d0ed70e43718)

We made many changes to the Schema. An exhaustive list follows:
- Rename all tables to pluralize
- Update all ID attributes to int with Autoincrement
- Update all attributes with real MariaDB datatypes
- Update all attributes with PK / FK, Not Null, Unique constraints as necessary
- Drop Transactions table (for now, entirely duplicated in Rentals)
- Add RentalDate to Rentals
- Add ClerkId to Rentals
- Drop Ratings from Users
- Drop LeadActor from Movies
- Add Year to Movies
- Drop LateFees, RentalDate from Rentals
- Add TransactionId to Rentals


## Load CSV scripts
```sql
USE MovieRental;
SET GLOBAL local_infile=1;

LOAD DATA LOCAL INFILE 'movies.csv'
INTO TABLE Movie
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Movie LIMIT 5;

LOAD DATA LOCAL INFILE 'users.csv'
INTO TABLE User
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM User LIMIT 5;

LOAD DATA LOCAL INFILE 'rentals.csv'
INTO TABLE Rental
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Rental LIMIT 5;

LOAD DATA LOCAL INFILE 'ratings.csv'
INTO TABLE Rating
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Rating LIMIT 5;

LOAD DATA LOCAL INFILE 'transactions.csv'
INTO TABLE Transaction
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Transaction LIMIT 5;

LOAD DATA LOCAL INFILE 'clerks.csv'
INTO TABLE Clerk
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

SELECT * FROM Clerk LIMIT 5;

SET GLOBAL local_infile=0;

```

## Renaming Tables

```sql
RENAME TABLE User to Users;
RENAME TABLE Movie to Movies;
RENAME TABLE Rental to Rentals;
RENAME TABLE Rating to Ratings;
RENAME TABLE Clerk to Clerks;
RENAME TABLE Transaction to Transactions;

```

## Alter Tables
```sql
ALTER TABLE Users
MODIFY Id INT;
ALTER TABLE Users
ADD PRIMARY KEY (Id);
ALTER TABLE Users
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Users
DROP Rating;
ALTER TABLE Users
MODIFY COLUMN Password VARCHAR(100) NOT NULL;
ALTER TABLE Users
ADD CONSTRAINT u_username UNIQUE (Username);
ALTER TABLE Users
ADD CONSTRAINT u_email UNIQUE (Email);

```
```sql
ALTER TABLE Movies
MODIFY Id INT;
ALTER TABLE Movies
ADD PRIMARY KEY (Id);
ALTER TABLE Movies
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Movies
RENAME COLUMN LeadActor to Year;
ALTER TABLE Movies
MODIFY Year INT;
ALTER TABLE Movies
ADD CONSTRAINT chk_year CHECK (Year > 1888);
ALTER TABLE Movies
MODIFY Title VARCHAR(100);
ALTER TABLE Movies
MODIFY COLUMN Title VARCHAR(100) NOT NULL;

```
```sql
ALTER TABLE Clerks
MODIFY Id INT;
ALTER TABLE Clerks
ADD PRIMARY KEY (Id);
ALTER TABLE Clerks
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Clerks
MODIFY Username VARCHAR(25);
ALTER TABLE Clerks
MODIFY COLUMN Username VARCHAR(25) NOT NULL;
ALTER TABLE Clerks
MODIFY COLUMN Password VARCHAR(25) NOT NULL;
ALTER TABLE Clerks
ADD CONSTRAINT u_username UNIQUE (Username);

```
```sql
ALTER TABLE Ratings
MODIFY Id INT;
ALTER TABLE Ratings
ADD PRIMARY KEY (Id);
ALTER TABLE Ratings
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Ratings
ADD CONSTRAINT chk_rating CHECK (RatingValue BETWEEN 1 AND 10);
ALTER TABLE Ratings
MODIFY UserId INT;
ALTER TABLE Ratings
MODIFY MovieId INT;
ALTER TABLE Ratings
ADD CONSTRAINT fk_users1 FOREIGN KEY (UserId) REFERENCES Users(Id);
ALTER TABLE Ratings
ADD CONSTRAINT fk_movies1 FOREIGN KEY (MovieId) REFERENCES Movies(Id);

```
```sql
ALTER TABLE Transactions
DROP Description;
ALTER TABLE Transactions
ADD COLUMN RentalId INT;
ALTER TABLE Transactions
MODIFY Id INT;
ALTER TABLE Transactions
ADD PRIMARY KEY (Id);
ALTER TABLE Transactions
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Transactions
MODIFY ClerkId INT;
ALTER TABLE Transactions
MODIFY RentalId INT;
ALTER TABLE Transactions
MODIFY COLUMN TransactionDate DATE NOT NULL;
ALTER TABLE Transactions
ADD CONSTRAINT fk_clerks FOREIGN KEY (ClerkId) REFERENCES Clerks(Id);
ALTER TABLE Transactions
ADD CONSTRAINT fk_rentals FOREIGN KEY (RentalId) REFERENCES Rentals(Id);

```
```sql
ALTER TABLE Rentals
MODIFY Id INT;
ALTER TABLE Rentals
ADD PRIMARY KEY (Id);
ALTER TABLE Rentals
MODIFY COLUMN Id INT AUTO_INCREMENT;
ALTER TABLE Rentals
DROP COLUMN LateFees;
ALTER TABLE Rentals
DROP COLUMN DueDate;
ALTER TABLE Rentals
MODIFY UserId INT;
ALTER TABLE Rentals
MODIFY MovieId INT;
ALTER TABLE Rentals
ADD COLUMN TransactionId INT;
ALTER TABLE Rentals
ADD CONSTRAINT fk_users2 FOREIGN KEY (UserId) REFERENCES Users(Id);
ALTER TABLE Rentals
ADD CONSTRAINT fk_movies2 FOREIGN KEY (MovieId) REFERENCES Movies(Id);
ALTER TABLE Rentals
ADD CONSTRAINT fk_transactions FOREIGN KEY (TransactionId) REFERENCES Transactions(Id);

```
```sql
ALTER TABLE Transactions
ADD CONSTRAINT fk_rentals FOREIGN KEY (RentalId) REFERENCES Rentals(Id);


```
# Demoing Advanced SQL Queries

## Sub Queries
```sql
SELECT Title, Genre
FROM Movies
WHERE Id IN (SELECT MovieId FROM Rentals WHERE LateFees > 0);

```
## Group By, Count, Max
```sql
SELECT Genre, COUNT(*) as NumberOfMovies 
FROM Movie 
GROUP BY Genre 
HAVING COUNT(*) > 1;

```
# Relational Algebra
## Constraints using Relational Algebra
We developed several constraints for our database, which we implemented using the above SQL statements. We will use the three following examples to illustrate how these would be expressed with relational algebra:
```sql
ADD CONSTRAINT chk_year CHECK (Year > 1888);
ADD CONSTRAINT chk_rating CHECK (RatingValue BETWEEN 1 AND 10);
ADD CONSTRAINT fk_users1 FOREIGN KEY (UserId) REFERENCES Users(Id);
```
Become, respectively,\
$\sigma_{Year < 1888} = \varnothing$\
$\sigma_{RatingValue \ge 10}(\sigma_{RatingValue \le 1}(Ratings)) = \varnothing$, and\
$\pi_{UserID}(Ratings) \subseteq \pi_{ID}(Users)$

## SQL Queries using Relational Algebra
The following examples outline how different SQL Queries would be expressed with relational algebra.
```sql
SELECT * FROM Movie WHERE Genre = 'Sci-Fi';
```
Becomes $\sigma_{Genre = 'Sci-Fi'}(Movies)$, and

```sql
SELECT User.Username, Movie.Title 
FROM User
JOIN Rental ON User.Id = Rental.UserId
JOIN Movie ON Rental.MovieId = Movie.Id;
```
Becomes $\pi_{Username,Title}(User\bowtie(\rho_{ID,MovieID,Title}(\pi_{UserID,MovieID,Title}(Rental\bowtie\rho_{MovieID,Title}(\pi_{ID,Title}(Movie))))))$

# Sprint 3 Goals

- abc
- 123