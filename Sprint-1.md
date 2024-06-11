For this sprint we start with a prioritization technique called the MoSCoW method where we decided which business requirements were the most important for this sprint.

| **Must Have**                                      | **Should Have**                                      |
|----------------------------------------------------|------------------------------------------------------|
| CREATE/INSERT and SELECT FROM User table:          | CREATE/INSERT Inventory and/or Rentals table:        |
| - Sign up a new user/member                        | - Mark an item as purchased                          |
|                                                    | - Mark an item as rented (track return dates too)    |
| CREATE/INSERT and SELECT FROM Movie + Inventory:   | - Process a late fee                                 |
| - Browse by movie category (genre)                 | - Process a damage fee (the customer buys it)        |
| - Browse by rating                                  |                                                      |
| - Browse by director                                | CREATE/INSERT Ratings table:                         |
| - Browse by lead actor                              | - Rate a movie                                       |
| - Provide an average rating for a title            |                                                      |
| **Could Have**                                     | **Won’t Have**                                       |
|----------------------------------------------------|------------------------------------------------------|
| - Waive a late fee                                 | - Administrative User                                |
| - Provide a discount                               | - Edit User                                          |
| - Permissions/Security Roles                       | - Delete User                                        |
| - Update a movie rating                            | - View user personal information                     |
| - Remove a movie rating                            | - Multi-location management                          |
|                                                    | - Delete Ratings                                     |
|                                                    | - Modify Ratings                                     |
|                                                    | - Blacklist customers                                |
|                                                    | - Rewards/loyalty program                            |\


As a result of this prioritization technique we knew that a Movies, User, Inventory, Rating, Transaction, and Clerk tables/entities were necessary.
___

# ERD #

From there we explored collaborative ERD tooling and settled on Lucid.app where we produced this ERD:

![Database ER diagram - Sprint 1](https://github.com/csc370-07a/blockbuster-video/assets/35816999/dcb27ee9-79eb-46db-b5f9-1205eba2ccf3)

___


# SQL Queries #
Additionally, the queries used in the video can be found below:

```sql
CREATE DATABASE MovieRentals;
USE MovieRentals;

```
```sql
CREATE TABLE Users (
    Id VARCHAR(36),
    Username VARCHAR(100),
    Password VARCHAR(100),
    Email VARCHAR(100),
    Rating INT
);

CREATE TABLE Movies (
    Id VARCHAR(36),
    Title VARCHAR(200),
    Genre VARCHAR(100),
    Director VARCHAR(100),
    LeadActor VARCHAR(100)
);

CREATE TABLE Rentals (
    Id VARCHAR(36),
    UserId VARCHAR(36),
    MovieId VARCHAR(36),
    RentalDate DATE,
    DueDate DATE,
    LateFees DECIMAL(5,2)
);

CREATE TABLE Ratings (
    Id VARCHAR(36),
    UserId VARCHAR(36),
    MovieId VARCHAR(36),
    RatingValue INT
);

CREATE TABLE Clerks (
    Id VARCHAR(36),
    Username VARCHAR(100),
    Password VARCHAR(100)
);

CREATE TABLE Transactions (
    Id VARCHAR(36),
    ClerkId VARCHAR(36),
    TransactionDate DATE,
    Description TEXT
);

```
```sql
INSERT INTO Users (Id, Username, Password, Email, Rating) VALUES 
('1', 'Alice', 'password123', 'alice@example.com', 5),
('2', 'Bob', 'password456', 'bob@example.com', 4);

INSERT INTO Movies (Id, Title, Genre, Director, LeadActor) VALUES 
('1', 'Inception', 'Sci-Fi', 'Christopher Nolan', 'Leonardo DiCaprio'),
('2', 'The Matrix', 'Sci-Fi', 'Wachowski Sisters', 'Keanu Reeves');

INSERT INTO Rentals (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES 
('1', '1', '1', '2023-01-01', '2023-01-07', 0.00),
('2', '2', '2', '2023-01-03', '2023-01-10', 2.50);

INSERT INTO Ratings (Id, UserId, MovieId, RatingValue) VALUES 
('1', '1', '1', 5),
('2', '2', '2', 4);

INSERT INTO Clerks (Id, Username, Password) VALUES 
('1', 'Clerk1', 'clerkpass123'),
('2', 'Clerk2', 'clerkpass456');

INSERT INTO Transactions (Id, ClerkId, TransactionDate, Description) VALUES 
('1', '1', '2023-01-02', 'Rental transaction for Inception'),
('2', '2', '2023-01-04', 'Rental transaction for The Matrix');

```
```sql
SELECT * FROM Users;
SELECT * FROM Movies WHERE Genre = 'Sci-Fi';

```
```sql
UPDATE Rentals SET LateFees = 5.00 WHERE Id = '2';
DELETE FROM Users WHERE Username = 'Bob';

```
```sql
SELECT Users.Username, Movies.Title 
FROM Users
JOIN Rentals ON Users.Id = Rentals.UserId
JOIN Movies ON Rentals.MovieId = Movies.Id;

```

___
# Kick off Retrospective #

Requirements for Submission: 

1. Progress towards completing goals set at previous sprint

    a. Describe and construct a valid ERD with basic elements

        i. Create ERD (in lucid)

        ii. Describe the ERD (e.g., movie vs inventory)

    b. Store data in MySQL tables

        i. Generate sample data for tables

        ii. Create scripts to load data

    c. Retrieve data from MySQL tables: filter, sort, join ...

        i. Create scripts to demonstrate functionality

    d. Describe multiplicity of binary/multiway relationships

        i. ??

# Goals for Sprint 2 #

| Module                    | Lecture/Competency                   | Plan/Actions                                                  |
|---------------------------|--------------------------------------|---------------------------------------------------------------|
| The Relational Data Model | Determining Keys                     | * Incorporate keys and foreign keys in SQL
|                           |                                      | * Use ALTER TABLE statements |
|                           | BCNF Normalization                   | * Check that our ERD conforms to BCNF, perform normalization if applicable |
|                           | Referential Integrity                | * Come up with a list of constraints |
|                           |                                      | * Express a couple using relational algebra |
|                           |                                      | * Express a couple SQL queries in relational algebra |
| Complex SQL Queries       | Grouping and Aggregation             | * Incorporate GROUP BY queries
|                           |                                      | * Incorporate aggregation functions like COUNT and MAX |
|                           | SQL DML                              | * Use ALTER TABLE statements (e.g., for adding keys) |
|                           | Extra SQL Lesson                     | * Incorporate JOINs and sub-queries |