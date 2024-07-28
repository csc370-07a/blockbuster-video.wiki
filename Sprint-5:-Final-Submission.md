# Sprint 5

Based on our goals set in Sprint 4, we will be focusing on the following areas for Sprint 5:

### Third Normal Form

Check that our ERD conforms to 3NF; perform normalization or justification for not normalizing where applicable.

TODO: Brendon

For the purpose of our project, our schema is in BCNF and therefore is also in
3NF. We have no transitive dependencies, and have ensured that the left-hand
side of every functional dependency is a superkey.

We think that this level of normalization is an appropriate balance of
simplicity and performance and we can achieve additional performance
improvement on regular queries if necessary through the use of other tools such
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

### Fourth Normal Form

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

### Check Constraints and Triggers

Implement at least one check and at least one trigger into our current system.

TODO: Zak

---

### NULL Values

Incorporating the use of null values into our database can change the way that queries interact with the data. Since null values are the lack of information, we can see how they impact results when queried over. For example, consider the boolean values `kidFriendly` and `coloured` being added to the Movies Table:

```sql
ALTER TABLE Movies
ADD KidFriendly bool,
Coloured bool;

INSERT INTO Movies (Title, KidFriendly, Coloured)
VALUES (“Star Wars”, true, NULL);

SELECT * FROM Movies
WHERE (KidFriendly = true AND Coloured = true);

SELECT * FROM Movies
WHERE (KidFriendly = true AND Coloured = false);
```

As Expected, these queries do not match any entries in the table since the Coloured value is Null for all entries. However, the same query that uses the OR operator instead means that if one of the boolean values is true, it does not matter that the value of the other attribute is unknown.

```sql
SELECT * FROM Movies
WHERE (KidFriendly = true OR Coloured = true);
```

This query returns the entry we added prior since the Coloured attribute being NULL does not matter if the KidFriendly attribute being true is enough to determine the outcome of the truth value. This demonstrates how NULL values operate as an unknown, where we cannot treat them as any particular value but must assume it could take on any form.

---

### Testing SQL

Construct an input domain model for a simplified version of one of our relations, and devise a set of unit tests to cover the entire domain for a given query.

TODO: Brendon

---

### Simplifying SQL

In order to simplify a query, there are several properties that can be used to improve expressiveness and readability. For example, the property of associativity can be used to simplify a query where two identical operators are being used together. These can be condensed so that the operator only needs to be used once. A query that could be simplified using the associative property would be one in which the selection operator is used twice where it could be modified to only be used once.

```sql
SELECT *
FROM
(
 SELECT *
FROM Movies
WHERE Title = “Superman”
)
WHERE Genre = “Action”;
```

This query uses an unnecessary sub query, where it will select all entries in the Movie Table that have the specified genre and title. However, separating these selections is not necessary. This forces the sub query to be run on the Movies table to search for entries based on the title, then the resulting table to be searched for entries based on the genre. This adds confusion and can be simplified by combining the selection operators.

```sql
SELECT *
FROM Movies
WHERE Title = “Superman” AND Genre = “Action”;
```

This query is not only shorter but also is much more readable and expressive. The property of associativity is what allows us to make this improvement.
