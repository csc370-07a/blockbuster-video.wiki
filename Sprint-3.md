# Goal 1: Logging and Recovery

**Apply a database log to restore a potentially inconsistent database**
   We will simulate a hypothetical situation where a user has a favourite movie that should be rated at least as high as any other movie they rate. Assume that they currently give Star Wars a rating of 8 and, for simplicity, that they've only given it 1 rating.

```sql
   START TRANSACTION;
   
   SET @FavouriteMovieRating = 
       (SELECT `RatingValue`
        FROM Ratings
        JOIN Movies ON Movies.Id = Ratings.MovieId
        WHERE Movies.Title LIKE "Star Wars" and Ratings.UserId = 1234;)

   SET @NewRating = 9

   UPDATE Ratings
   SET RatingValue = @NewRating
   WHERE id = 5678;

   if @NewRating > @FavouriteMovieRating THEN
      UPDATE Ratings
      JOIN Movies ON Movies.Id = Ratings.MovieId
      SET RatingValue = @NewRating
      WHERE Movies.Title LIKE "Star Wars" and Ratings.UserId = 1234;

   COMMIT;
   ```
Given this transaction, if the power goes out before the Star Wars rating is written to disk, then the user will have a rating higher than their Star Wars rating. This can also be seen if we write the transaction in terms of primitive operations, using an Undo Logging Approach (looking at only read/write primitives for simplicity):

| Operation | Memory NewRating | Memory FavouriteMovieRating | Disk NewRating | Disk FavouriteMovieRating | Log |
|----|--------|------|-----|-----|-----|
| | | | | | < START T> |
| WRITE(NewRating, 9) | 9 | 8 | 0 | 8 | < T, NewRatingValue, 0 > |
| WRITE(FavouriteMovieRating, 9) | 9 | 9 | 0 | 8 | < T, FavouriteMovieRating, 8 > |
| OUTPUT(NewRating) | 9 | 9 | 9 | 8 | |
| OUTPUT(FavouriteMovieRating) | 9 | 9 | 9 | 9 | |
| | | | | | < COMMIT T> |
| FLUSH LOG | | | | | |

Looking at the operations, we can see that the aforementioned inconsistent state would be reached if the power were to go out between the two OUTPUT operations. Using the accompanying log however, the changes could be reverted by returning the user's new RatingValue to its original value of 0, and their Star Wars RatingValue to its value of 8, at which point the transaction could be retried.

# Goal 2: Views

**Create a View for Frequent Rentals:**
   Create a view that shows users who have rented more than a certain number of movies. This view can help store managers identify frequent customers for promotional activities.

   ```sql
   CREATE VIEW FrequentRenters AS
   SELECT u.Id AS UserId, u.Username, COUNT(r.Id) AS RentalCount
   FROM Users u
   JOIN Rentals r ON u.Id = r.UserId
   GROUP BY u.Id, u.Username
   HAVING COUNT(r.Id) > 5;
   ```

**Grant Select Privilege to Clerks:**
   Grant select privilege on the view to clerks so they can access the information without seeing other sensitive user data.

   ```sql
   GRANT SELECT ON FrequentRenters TO 'clerk'@'localhost';
   ```

**Insert into Base Table via View:**
   Create a view that allows inserting new rentals. Ensure the insertion reflects in the base `Rentals` table.

   ```sql
   CREATE VIEW NewRentals AS
   SELECT r.Id, r.UserId, r.MovieId, r.ClerkId, r.RentalDate
   FROM Rentals r;
   ```

   Grant appropriate privileges for inserting.

   ```sql
   GRANT INSERT ON NewRentals TO 'clerk'@'localhost';
   ```

   Example of inserting a new rental via the view:

   ```sql
   INSERT INTO NewRentals (UserId, MovieId, ClerkId, RentalDate)
   VALUES (1, 2, 1, CURDATE());
   ```

   ***

**Create a View for User Ratings:**
   Create a view that shows the ratings given by users to specific movie titles, including only the rating and username.

   ```sql
   CREATE VIEW UserRatings AS
   SELECT m.Title, u.Username, r.RatingValue
   FROM Ratings r
   JOIN Movies m ON r.MovieId = m.Id
   JOIN Users u ON r.UserId = u.Id;
   ```

**Grant Select Privilege to Application User:**
   Grant select privilege on the view to the application user so it can access the ratings data.

   ```sql
   GRANT SELECT ON UserRatings TO 'app_user'@'localhost';
   ```

# Goal 3: ACID Properties

Since there may be several users accessing and making changes simultaneously, it's critical that our database conforms to the ACID properties. For example, consider two users who want to rent the same movie: 

 
```sql

INSERT INTO Movies (Id, Title, Genre, Director, LeadActor) VALUES  
('3', Star Wars, 'Sci-Fi', 'George Lucas', 'Mark Hamill'); 
INSERT INTO Rentals (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES  
('3', '3', '2024-01-01', '2024-01-07', 0.00); 
INSERT INTO Rentals (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES  
('3', '4', '2024-01-01', '2024-01-07', 0.00); 

```

Due to constraints based on inventory, we know that this is not allowed and should not be possible. Allowing both to occur would violate the isolation principle, which is why there is a foreign key reference from the ID in the rentals table to the Id in the movies table. If a transaction is used, it will ensure the first insert statement is fully completed, allowing both the Id value to autoincrement, as well as the corresponding movie to already be referenced by a foreign key from an entry in the Rentals table all before the next insert starts. 

 
```sql
START TRANSACTION; 

INSERT INTO Rentals (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES  
('3', '3', '2024-01-01', '2024-01-07', 0.00); 
INSERT INTO Rentals (Id, UserId, MovieId, RentalDate, DueDate, LateFees) VALUES  
('3', '4', '2024-01-01', '2024-01-07', 0.00); 

COMMIT; 
```
 

Similarly, another example of satisfying the ACID properties is the constraint put in place on the Ratings table. Since the rating feature is meant to have each movie be able to receive a rating on a scale of one to ten, entries that give a rating outside of this range will be rejected due to the constraint set on the RatingValue attribute in the Ratings table. This demonstrates consistency in our database, since having any values that don’t fall into the specified range would cause a violation and would not be allowed in the database. 


# Goal 4: Indexes



# Goal 5: Managing Access

Creating an administration user account and granting them all privileges: 
```sql
CREATE USER ‘admin_user’@’localhost’ IDENTIFIED BY ‘password’ 
GRANT ALL PRIVILEGES ON MovieRentals TO 'admin_user'@'localhost' WITH GRANT OPTION; 
```
Granting a customer account privileges to the Ratings table: 
```sql
CREATE USER ‘app_user’@’localhost’ IDENTIFIED BY ‘password’ 
GRANT SELECT, INSERT ON Ratings TO 'app_user'@'localhost'; 
```
Now, the user can run queries to view and insert entries into the ratings table. For example, they could view all entries in the Ratings table where the listed rating value is 8. 
```sql
SELECT * FROM Ratings WHERE RatingValue = 8; 
```
**insert example 
**revoke insert privileges 

# Recapping Sprint 3 Goals

- [x] Restrict/Grant data privileges (to admins/users) in the database using the GRANT and REVOKE statements
- [x] Identify and address scenarios in which ACID properties being violated would results in problems for the user
- [x] Apply a database log to restore a potentially inconsistent database
- [x] Views
- [x] Indexes

# Planning for Sprint 4

TODO:

Advanced Conceptual Design:

* Uses inheritance notions: Incorporate inheritance and weak entity sets into database design

* Evaluates quality: Evaluate an ERD with respect to a canonical set of design principles

* Minimality, Readability, Extensibility, maybe a couple more

Advanced Relational Design:

* Connects conceptual-logical: Read FD's out of an ERD and reverse engineers relations to an ERD

* Simplifies FD's: Calculate a minimal basis for a set of FD's

* Preserves FD's: Check if a decomposition preserves FD's and decompose into third normal form (3NF) if appropriate

* Preserves MVD's: Check if a decomposition preserves multi-value dependencies (MVD's) and decompose into 4NF if appropriate
