# Sprint 1 #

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

# Video #

Finally, we produced a video that highlights some queries that demonstrate the competencies that we have developed thus far which can be found here.

___

# SQL Queries #
Additionally, the queries used in the video can be found below:

```sql
CREATE DATABASE MovieRental;
USE MovieRental;

CREATE TABLE User (
    Id VARCHAR(36) PRIMARY KEY,
    Username VARCHAR(100),
    Password VARCHAR(100),
    Email VARCHAR(100),
    Rating INT
);

CREATE TABLE Movie (
    Id VARCHAR(36) PRIMARY KEY,
    Title VARCHAR(200),
    Genre VARCHAR(100),
    Director VARCHAR(100),
    LeadActor VARCHAR(100)
);

CREATE TABLE Rental (
    Id VARCHAR(36) PRIMARY KEY,
    UserId VARCHAR(36),
    MovieId VARCHAR(36),
    RentalDate DATE,
    DueDate DATE,
    LateFees DECIMAL(5,2),
    FOREIGN KEY (UserId) REFERENCES User(Id),
    FOREIGN KEY (MovieId) REFERENCES Movie(Id)
);

CREATE TABLE Rating (
    Id VARCHAR(36) PRIMARY KEY,
    UserId VARCHAR(36),
    MovieId VARCHAR(36),
    RatingValue INT,
    FOREIGN KEY (UserId) REFERENCES User(Id),
    FOREIGN KEY (MovieId) REFERENCES Movie(Id)
);

CREATE TABLE Clerk (
    Id VARCHAR(36) PRIMARY KEY,
    Username VARCHAR(100),
    Password VARCHAR(100)
);

CREATE TABLE Transaction (
    Id VARCHAR(36) PRIMARY KEY,
    ClerkId VARCHAR(36),
    TransactionDate DATE,
    Description TEXT,
    FOREIGN KEY (ClerkId) REFERENCES Clerk(Id)
);

INSERT INTO User (Id, Username, Password, Email, Rating) VALUES 
('1', 'Alice', 'password123', 'alice@example.com', 5),
('2', 'Bob', 'password456', 'bob@example.com', 4);

INSERT INTO Movie (Id, Title, Genre, Director, LeadActor) VALUES 
('1', 'Inception', 'Sci-Fi', 'Christopher Nolan', 'Leonardo DiCaprio'),
('2', 'The Matrix', 'Sci-Fi', 'Wachowski Sisters', 'Keanu Reeves');

INSERT INTO Rental (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES 
('1', '1', '1', '2023-01-01', '2023-01-07', 0.00),
('2', '2', '2', '2023-01-03', '2023-01-10', 2.50);

INSERT INTO Rating (Id, UserId, MovieId, RatingValue) VALUES 
('1', '1', '1', 5),
('2', '2', '2', 4);

INSERT INTO Clerk (Id, Username, Password) VALUES 
('1', 'Clerk1', 'clerkpass123'),
('2', 'Clerk2', 'clerkpass456');

INSERT INTO Transaction (Id, ClerkId, TransactionDate, Description) VALUES 
('1', '1', '2023-01-02', 'Rental transaction for Inception'),
('2', '2', '2023-01-04', 'Rental transaction for The Matrix');

SELECT * FROM User;
SELECT * FROM Movie WHERE Genre = 'Sci-Fi';

UPDATE Rental SET LateFees = 5.00 WHERE Id = '2';
DELETE FROM User WHERE Username = 'Bob';

SELECT User.Username, Movie.Title 
FROM User
JOIN Rental ON User.Id = Rental.UserId
JOIN Movie ON Rental.MovieId = Movie.Id;

SELECT Title, Genre 
FROM Movie 
WHERE Id IN (SELECT MovieId FROM Rental WHERE LateFees > 0);

SELECT Genre, COUNT(*) as NumberOfMovies 
FROM Movie 
GROUP BY Genre 
HAVING COUNT(*) > 1;

___

# Goals for Sprint 2 #

| **Module**                                         | **Competency**                                      | **Plan/Actions**
|----------------------------------------------------|------------------------------------------------------|
|  The Relational Data Model                         | Determining Keys         |
|                                                    | BCNF Normalization                           |
|                                                    | Referential Integrity    |
|                                                    |                                                      |
|                                                    |                                                 |
|                                                    |                                                      |
|                                                    |                                                                |
|                                                    |                                                          |
|                                                    |                                                      |
|                                                    |                                                                            |
|----------------------------------------------------|------------------------------------------------------|
| Complex SQL Queries                                | Grouping and Aggregation                                 |
|                                                    | SQL DML                                           |
|                                                    | Extra SQL Lesson                                        |
|                                                    |                                                             |
|                                                    |                                                                  |
|                                                    |                                                                             |
|                                                    |                                                                         |
|                                                    |                                                        |
|                                                    |                                               |\
