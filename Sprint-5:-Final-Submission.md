# Sprint 5

### Third Normal Form:

Check that our ERD conforms to 3NF; perform normalization or justification for not normalizing where applicable.

TODO: Brendon

### Fourth Normal Form:

Check that our ERD conforms to 4NF; perform normalization or justification for not normalizing where applicable.

TODO: Tristan

### Check Constraints and Triggers:

Implement at least one check and at least one trigger into our current system.

TODO: Zak

### NULL Values:

Incorporate NULL values into one or more of our relations and demonstrate how different query logic operates on these attributes when NULL vs. when valued.

TODO: Gerry

### Testing SQL:

Construct an input domain model for a simplified version of one of our relations, and devise a set of unit tests to cover the entire domain for a given query.

TODO: Brendon

### Simplifying SQL:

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
```sql

As Expected, these queries do not match any entries in the table since the Coloured value is Null for all entries. However, the same query that uses the OR operator instead means that if one of the boolean values is true, it does not matter that the value of the other attribute is unknown.
```sql
SELECT * FROM Movies 
WHERE (KidFriendly = true OR Coloured = true);
```sql

This query returns the entry we added prior since the Coloured attribute being NULL does not matter if the KidFriendly attribute being true is enough to determine the outcome of the truth value. This demonstrates how NULL values operate as an unknown, where we cannot treat them as any particular value but must assume it could take on any form.

