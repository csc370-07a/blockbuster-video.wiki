# Goal 1: Inheritance and Weak Entity Sets

Inheritance is a method used to represent a subset of entries in an entity set. When some entries need or should have additional attributes, using inheritance will allow for them to inherit all attributes from the parent table, while also maintaining additional attributes specific only to their subset. 

For example, in our database if we wanted to specify that some clerks are also managers, we could create a table for managers that inherits from clerks. The `Managers` table could have its primary key be int `Id`, which would also be a foreign key reference to the `Clerks` table. Another attribute, such as wage, could be included as well: 
```sql
CREATE TABLE Managers (Id int PRIMARY KEY, Wage float, FOREIGN KEY (Id) REFERENCES Clerks (Id));

INSERT INTO Managers (Username, Password, Wage) VALUES (‘John Doe’, ‘password’, 23.50); 
```
 
Weak entity sets are a form of inheritance in which the entity set inheriting from a parent must use a combination of attributes from the parent as well as their own attributes to create a unique identifier. 

For example, if we were to implement a membership option for children of registered users, it could be represented by an entity set that inherits from the Users table, but also includes a birthday attribute, so that children can receive a free rental on their birthday. However, having each child's `Id` be a foreign key reference to their parent is not enough to be unique, since parents may have multiple children who are registered users. As a result, we must also use the name of the child to create a primary key. 

```sql
CREATE TABLE Children(ParentId int, Birthdate DATE, Name VARCHAR(60), PRIMARY KEY(ParentId, Name), FOREIGN KEY (ParentId) REFERENCES Users (Id));  

INSERT INTO Children (Username, Password, Email, Birthdate, Name) VALUES (JimmyD, password2, jdoe@gmail.com, 2009-10-21, ‘Jim Doe’);
```

# Goal 2: Database Design Quality

Zak

# Goal 3: Minimal Bases for FD's

Tristan

# Recapping Sprint 4 Goals

- [x] Describe and identify, using a diagram or in words, some examples of weak entity sets and inheritance that exist in our current ERD/Database design
- [x] Construct arguments for 2 aspects of our existing schemata (why we should keep/change) based on the 8 principles of quality design
- [x] Demonstrate the process of computing a minimal basis for an existing relation in our schemata (or use a related but modified relation for demonstration purposes)

# Sprint 5 Goals

Tristan

1. **Third Normal Form**: Check that our ERD conforms to 3NF; perform normalization or justification for not normalizing where applicable.

1. **Fourth Normal Form**: Check that our ERD conforms to 4NF; perform normalization or justification for not normalizing where applicable.

1. **Check Constraints and Triggers**: Implement at least one check and at least one trigger into our current system.

1. **NULL Values**: Incorporate NULL values into one or more of our relations and demonstrate how different query logic operates on these attributes when NULL vs. when valued.

1. **Testing SQL**: Construct an input domain model for a simplified version of one of our relations, and devise a set of unit tests to cover the entire domain for a given query.
