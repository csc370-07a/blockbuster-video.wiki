# Goal 1: Third Normal Form

For the purpose of our project, our schema is in BCNF and therefore is also in
3NF. We have no transitive dependencies, and have ensured that the left-hand
side of every functional dependency is a superkey.

We think that this level of normalization is an appropriate balance of
simplicity and performance and we can achieve additional performance
improvement on regular queries if necessary through the use of other techniques such
as indexing and views.

Here is a schema evaluation of our database:

**Schema Evaluation for 3NF**

**Users**

**Attributes:** Id (PK), Username (unique), Email (unique), Password

**Functional Dependencies:**

- Id → Username, Email, Password
- Username → Id, Email, Password
- Email → Id, Username, Password

**Candidate Keys:** Id, Username, Email
**1NF:** Yes
**2NF:** Yes
**3NF:** Yes

**Movies**

**Attributes:** Id (PK), Title (not null), Year (with check constraint)

**Functional Dependencies:**

- Id → Title, Year
- Title → Id, Year

**Candidate Keys:** Id, Title
**1NF:** Yes
**2NF:** Yes
**3NF:** Yes

**Clerks**

**Attributes:** Id (PK), Username (unique), Password

**Functional Dependencies:**

- Id → Username, Password
- Username → Id, Password

**Candidate Keys:** Id, Username
**1NF:** Yes
**2NF:** Yes
**3NF:** Yes

**Ratings**

**Attributes:** Id (PK), UserId (FK to Users), MovieId (FK to Movies), RatingValue (with check constraint)

**Functional Dependencies:**

- Id → UserId, MovieId, RatingValue
- UserId, MovieId → RatingValue

**Candidate Keys:** Id, (UserId, MovieId)
**1NF:** Yes
**2NF:** Yes
**3NF:** Yes

**Rentals**

**Attributes:** Id (PK), UserId (FK to Users), MovieId (FK to Movies), ClerkId (FK to Clerks), RentalDate (default now), DueDate (default +14 days)

**Functional Dependencies:**

- Id → UserId, MovieId, ClerkId, RentalDate, DueDate

**Candidate Keys:** Id
**1NF:** Yes
**2NF:** Yes
**3NF:** Yes

---

# Goal 2: Fourth Normal Form

We will focus on the `Movies` table here for brevity. Looking at our current ERD from Sprint 4, we can see that there are no multi-valued dependencies, and since we converted to BCNF in a Sprint 2, it is therefore already in 4NF. However, if we ignore the fact that `Movies.Id` is a primary key and therefore prevents duplicate rows, our current ERD would have a multi-valued dependency in the `Movies` table. We can imagine a situation where a movie would be assigned multiple genres and multiple (co) directors. For instance, the movie "The Matrix" may want to be assigned genres of "Sci-Fi" and "Action", and was directed by both Lana and Lilly Wachowski. This could result in many tuples with duplicate data, as seen below:

| Title      | Genre  | Director        | Year |
| ---------- | ------ | --------------- | ---- |
| The Matrix | Action | Lana Wachowski  | 1999 |
| The Matrix | Sci-Fi | Lana Wachowski  | 1999 |
| The Matrix | Action | Lilly Wachowski | 1999 |
| The Matrix | Sci-Fi | Lilly Wachowski | 1999 |

Given this situation, we can see that there are 2 MVDs:

Title Year ->> Genre \
Title Year ->> Director

To trivialize these MVDs, we would need to split this into 2 tables: `Genres(Title, Year, Genre)`, and `Directors(Title, Year, Director)`. These changes would ensure that our design would still adhere to 4NF.

---

# Goal 3: Check Constraints and Triggers

We will begin by implementing a check constraint in the Movies table. We want to ensure that no row in the Movies table has a Year value less than 1888 (first motion picture film). We can express this constraint using relational algebra: 

$\sigma_{year<1888}$(Movie) = $\emptyset$ 

We will add this check constraint to the Movies table with the following query: 
```sql
ALTER TABLE Movies ADD CONSTRAINT chk_year CHECK (Year > 1888);
```

We can remove the constraint like so:
```sql
ALTER TABLE Movies DROP CONSTRAINT chk_year;
```

SQL Output:

<img width="802" alt="Screenshot 2024-07-28 at 7 09 07 PM" src="https://github.com/user-attachments/assets/587d11ab-f61c-447b-9b06-a4fe756f29af">


Next we will implement a trigger to update the average rating for a movie when a new review is added. Note that the AverageRating attribute does not currently exist in the schema, rather this trigger outlines the conceptual approach that could be implemented.

```sql
CREATE TRIGGER update_movie_rating
AFTER INSERT ON Ratings
FOR EACH ROW
BEGIN
    DECLARE avg_rating FLOAT;
    SELECT AVG(RatingValue) INTO avg_rating FROM Ratings WHERE MovieID = NEW.MovieID;
    UPDATE Movies SET AverageRating = avg_rating WHERE MovieID = NEW.MovieID;
END;
```
---

# Goal 4: NULL Values

Incorporating the use of null values into our database can change the way that queries interact with the data. Since null values are the lack of information, we can see how they impact results when queried over. For example, consider the boolean values `KidFriendly` and `Coloured` being added to the Movies Table:

```sql
ALTER TABLE Movies
ADD KidFriendly bool;

ALTER TABLE Movies
ADD Coloured bool;

INSERT INTO Movies (Title, KidFriendly, Coloured)
VALUES ('Star Wars', true, NULL);

SELECT * FROM Movies
WHERE (KidFriendly = true AND Coloured = true);

SELECT * FROM Movies
WHERE (KidFriendly = true AND Coloured = false);
```

SQL Output:

<img width="667" alt="Screenshot 2024-07-28 at 7 19 09 PM" src="https://github.com/user-attachments/assets/5a1e2793-d178-4641-a937-2a7e98194de7">


As Expected, these queries do not match any entries in the table since the Coloured value is Null for all entries. However, the same query that uses the OR operator instead means that if one of the boolean values is true, it does not matter that the value of the other attribute is unknown.

```sql
SELECT * FROM Movies
WHERE (KidFriendly = true OR Coloured = true);
```

SQL Output:

<img width="640" alt="Screenshot 2024-07-28 at 7 19 59 PM" src="https://github.com/user-attachments/assets/aeecb167-d0f3-4123-8167-316e4291f836">


This query returns the entry we added prior since the Coloured attribute being NULL does not matter if the KidFriendly attribute being true is enough to determine the outcome of the truth value. This demonstrates how NULL values operate as an unknown, where we cannot treat them as any particular value but must assume it could take on any form.

---

# Goal 5: Testing SQL

Using our `Users` relation as an example and given the following signture for this entity:

**Users(Id, Username, Email, Password)**

We can construct our Input Domain Model. First we identify the different valid
and invalid inputs for the attributes in this relation:

1. Id: Id is n where $n \in \mathbb{Z} \setminus \{0, \text{NULL}\}$. Id
   belongs to the set of all Integers excluding 0 and NULL. However, there isn't
   need for domain testing on this attribute as it is restricted by constraints on
   the entity and auto-increments.
2. Username: `(^\w(?:\w|[.-](?=\w)){3,31}$)` which is regex matching
   alphanumeric strings between 4-32 characters in length including `_`, `.` & `-`.
3. Email: `(^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$)` which is regex
   borrowed from <https://emailregex.com/> which claims to the be 99.99% perfect for
   most email used in the world.
4. Password: `(^(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@$ %^&*-]).{8,}$)`
   which is regex from <https://ihateregex.io/expr/password/> that required at least
   8 characters, one uppercase, one lowercase, one number and one special character.

Given the following mySQL parameterized query:

```sql
INSERT INTO `Users` (Username, Email, Password) VALUES (%s, %s, %s);
```

We can build the following test cases:

**Test Case 1: Valid Inputs**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="SecurePass123!"
- **Expected Result:** Success (User inserted)

**Test Case 2: Invalid Username (Empty)**

- **Input:** Username="", Email="<john.doe@example.com>", Password="SecurePass123!"
- **Expected Result:** Failure (Invalid Username)

**Test Case 3: Invalid Username (Invalid Characters)**

- **Input:** Username="John\*Doe", Email="<john.doe@example.com>", Password="SecurePass123!"
- **Expected Result:** Failure (Invalid Username)

**Test Case 4: Invalid Email Format**

- **Input:** Username="JohnDoe", Email="john.doe@com", Password="SecurePass123!"
- **Expected Result:** Failure (Invalid Email)

**Test Case 5: Invalid Password (Too Short)**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="Short1!"
- **Expected Result:** Failure (Invalid Password)

**Test Case 6: Invalid Password (No Uppercase)**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="securepass123!"
- **Expected Result:** Failure (Invalid Password)

**Test Case 7: Invalid Password (No Lowercase)**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="SECUREPASS123!"
- **Expected Result:** Failure (Invalid Password)

**Test Case 8: Invalid Password (No Digit)**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="SecurePass!"
- **Expected Result:** Failure (Invalid Password)

**Test Case 9: Invalid Password (No Special Character)**

- **Input:** Username="JohnDoe", Email="<john.doe@example.com>", Password="SecurePass123"
- **Expected Result:** Failure (Invalid Password)

**Test Case 10: Username Unique Constraint**

- **Setup:** Insert user with Username="JohnDoe", Email="<john.doe@example.com>", Password="SecurePass123!"
- **Input:** Username="JohnDoe", Email="<jane.doe@example.com>", Password="AnotherPass123!"
- **Expected Result:** Failure (Username must be unique)

**Test Case 11: Email Unique Constraint**

- **Setup:** Insert user with Username="JohnDoe", Email="<john.doe@example.com>", Password="SecurePass123!"
- **Input:** Username="JaneDoe", Email="<john.doe@example.com>", Password="AnotherPass123!"
- **Expected Result:** Failure (Email must be unique)

These test cases can then be asserted through some language specific test
library such as JUnit for Java, or unittest for Python.

Here is how you might test the correctness of the input validation in Python with unittest:

```Python
import re
import mysql.connector
from mysql.connector import errorcode

def get_connection():
    config = {
      'user': 'root',
      'password': 'password',
      'host': '127.0.0.1',
      'database': 'testdb',
      'raise_on_warnings': True
    }
    try:
        conn = mysql.connector.connect(**config)
        return conn
    except mysql.connector.Error as err:
        if err.errno == errorcode.ER_ACCESS_DENIED_ERROR:
            print("Something is wrong with your user name or password")
        elif err.errno == errorcode.ER_BAD_DB_ERROR:
            print("Database does not exist")
        else:
            print(err)
        return None

def is_valid_username(username):
    return re.match(r"^\w(?:\w|[.-](?=\w)){3,31}$", username) is not None

def is_valid_email(email):
    return re.match(r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$", email) is not None

def is_valid_password(password):
    return re.match(r"^(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{8,}$", password) is not None

def insert_user(conn, username, email, password):
    if not is_valid_username(username):
        print("Invalid username")
        return False
    if not is_valid_email(email):
        print("Invalid email")
        return False
    if not is_valid_password(password):
        print("Invalid password")
        return False
    try:
        cursor = conn.cursor()
        query = 'INSERT INTO Users (Username, Email, Password) VALUES (%s, %s, %s);'
        cursor.execute(query, (username, email, password))
        conn.commit()
        return True
    except mysql.connector.Error as err:
        print(err)
        return False
```

Finally, define the unit tests like so (leveraging parameterization for concise testing):

```Python
import unittest
import mysql.connector

class TestUserInsertion(unittest.TestCase):
    def setUp(self):
        self.conn = get_connection()
        self.conn.cursor().execute('CREATE TABLE IF NOT EXISTS Users (Id INT AUTO_INCREMENT PRIMARY KEY, Username VARCHAR(25) UNIQUE NOT NULL, Email VARCHAR(100) UNIQUE NOT NULL, Password VARCHAR(100) NOT NULL);')
        self.conn.cursor().execute('TRUNCATE TABLE Users;')  # Clear the table before each test

    def tearDown(self):
        self.conn.close()

    def test_valid_inputs(self):
        result = insert_user(self.conn, 'JohnDoe', 'john.doe@example.com', 'SecurePass123!')
        self.assertTrue(result)

    def test_invalid_username_empty(self):
        result = insert_user(self.conn, '', 'john.doe@example.com', 'SecurePass123!')
        self.assertFalse(result)

    def test_invalid_username_invalid_characters(self):
        result = insert_user(self.conn, 'John*Doe', 'john.doe@example.com', 'SecurePass123!')
        self.assertFalse(result)

    def test_invalid_email_format(self):
        result = insert_user(self.conn, 'JohnDoe', 'john.doe@com', 'SecurePass123!')
        self.assertFalse(result)

    def test_invalid_password(self):
        invalid_passwords = [
            '',  # Empty password
            'Short1!',  # Too short
            'securepass123!',  # No uppercase
            'SECUREPASS123!',  # No lowercase
            'SecurePass!',  # No digit
            'SecurePass123'  # No special character
        ]
        for pwd in invalid_passwords:
            with self.subTest(password=pwd):
                result = insert_user(self.conn, 'JohnDoe', 'john.doe@example.com', pwd)
                self.assertFalse(result)

    def test_username_unique_constraint(self):
        insert_user(self.conn, 'JohnDoe', 'john.doe@example.com', 'SecurePass123!')
        result = insert_user(self.conn, 'JohnDoe', 'jane.doe@example.com', 'AnotherPass123!')
        self.assertFalse(result)

    def test_email_unique_constraint(self):
        insert_user(self.conn, 'JohnDoe', 'john.doe@example.com', 'SecurePass123!')
        result = insert_user(self.conn, 'JaneDoe', 'john.doe@example.com', 'AnotherPass123!')
        self.assertFalse(result)

if __name__ == '__main__':
    unittest.main()
```

---

# Goal 6: Simplifying SQL

In order to simplify a query, there are several properties that can be used to improve expressiveness and readability. For example, the property of associativity can be used to simplify a query where two identical operators are being used together. These can be condensed so that the operator only needs to be used once. A query that could be simplified using the associative property would be one in which the selection operator is used twice where it could be modified to only be used once.

```sql
SELECT *
FROM
(
    SELECT *
    FROM Movies
    WHERE Title = 'Superman'
) AS SubQuery
WHERE Genre = 'Action';
```

This query uses an unnecessary sub query, where it will select all entries in the Movie Table that have the specified genre and title. However, separating these selections is not necessary. This forces the sub query to be run on the Movies table to search for entries based on the title, then the resulting table to be searched for entries based on the genre. This adds confusion and can be simplified by combining the selection operators.

```sql
SELECT *
FROM Movies
WHERE Title = 'Superman' AND Genre = 'Action';
```

This query is not only shorter but also is much more readable and expressive. The property of associativity is what allows us to make this improvement.

SQL Output:

<img width="489" alt="Screenshot 2024-07-28 at 7 25 42 PM" src="https://github.com/user-attachments/assets/10fc88f3-bbb5-443c-aacb-f72be3429a0a">


# Sprint '7' Planning

- Identify and implement a database cache to improve the overall application performance
- Interface with the RDBMS on a higher level by leveraging a Object Relational Mapper (like SQLAlchemy for python) to regulate the interaction between the application and the DB
- Conduct preliminary user testing to identify missing features or to refine implementation