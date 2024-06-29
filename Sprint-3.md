TODO: You should plan for the upcoming sprint to cover lessons and competencies up to and including the first two lessons of Advanced Relational Design.

# Basic Security and Views

1. **Create a View for Frequent Rentals:**
   Create a view that shows users who have rented more than a certain number of movies. This view can help store managers identify frequent customers for promotional activities.

   ```sql
   CREATE VIEW FrequentRenters AS
   SELECT u.Id AS UserId, u.Username, COUNT(r.Id) AS RentalCount
   FROM Users u
   JOIN Rentals r ON u.Id = r.UserId
   GROUP BY u.Id, u.Username
   HAVING COUNT(r.Id) > 5;
   ```

2. **Grant Select Privilege to Clerks:**
   Grant select privilege on the view to clerks so they can access the information without seeing other sensitive user data.

   ```sql
   GRANT SELECT ON FrequentRenters TO 'clerk'@'localhost';
   ```

3. **Insert into Base Table via View:**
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

4. **Create a View for User Ratings:**
   Create a view that shows the ratings given by users to specific movie titles, including only the rating and username.

   ```sql
   CREATE VIEW UserRatings AS
   SELECT m.Title, u.Username, r.RatingValue
   FROM Ratings r
   JOIN Movies m ON r.MovieId = m.Id
   JOIN Users u ON r.UserId = u.Id;
   ```

5. **Grant Select Privilege to Application User:**
   Grant select privilege on the view to the application user so it can access the ratings data.

   ```sql
   GRANT SELECT ON UserRatings TO 'app_user'@'localhost';
   ```

# ACID Properties and Transactions

TODO: Add content for ACID properties and transactions.Acid Properties and Transactions

# Complex SQL Queries

TODO: Add content for complex SQL queries.

# Sprint 3 Goals

    Restrict/Grant data privileges (to admins/users) in the database using the GRANT and REVOKE statements

    Identify and address scenarios in which ACID properties being violated would results in problems for the user

    Apply a database log to restore a potentially inconsistent database

    Views

    Indexes
