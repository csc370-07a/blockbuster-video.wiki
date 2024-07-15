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

# Goal 2: Conceptual Database Design Quality

This was our ERD from Sprint 2:
![ERD-Sprint2](https://github.com/user-attachments/assets/d1d4d510-286e-48f4-9591-bcf0f0e184cb)

Using some of the 8 qualities of good conceptual design, and schema transformations, we modified the ERD:
![erd3](https://github.com/user-attachments/assets/27d66938-5a6d-48bb-91d9-532d1995b2f4)

The goal for this sprint is to construct arguments for/against 2 of the 8 aspects of conceptual database design related to our ERD.

1. Readability 

Our initial conceptual design poorly satisfied the readability quality. There was irrelevant information (for the conceptual level), poor distinction of relations, and over-specification of attributes. While the extra information may be desirable in some situations, at the conceptual design level it is counterproductive. 

We applied a incomparable schema transformation to get our schema into the standard form used for this class. We took this opportunity to address the visual aspects of readability by implementing a symmetric grid, and eliminating line crossings. Then we applied a reducing schema transformation to achieve an even greater level of readability, removing excessive information like Id primary key attributes. 

2. Completeness

By referencing our Moscow grid from Sprint 1 submission, we can make the following arguments about the correctness of our conceptual database design:

Must Have: The ERD includes entities and relationships that support crucial functionalities such as user sign-up (Users table), movie browsing by genre, rating, director, and lead actor (Movies table), and average rating calculations (Ratings table). It also supports operations like rental processing (Rentals table) which are necessary for marking items as rented or purchased.

Should Have: The ERD accommodates secondary but important features like rating a movie (Ratings table), ensuring these are captured in the schema to support additional operational requirements.

Our conceptual design satisfies the completeness quality.

# Goal 3: Minimal Bases for FDs

We will use our `Users` relation for this example but exclude the `Password` attribute for brevity. The set of functional dependencies for this relation, and its subsequent closing set, could be written as follows:

Id $\Rightarrow$ Username Email\
Username $\Rightarrow$ Id Email\
Email $\Rightarrow$ Id Username\

{Id} $^{+}$ = {Id Username Email}\
{Username } $^{+}$ = {Id Username Email}\
{Email} $^{+}$ = {Id Username Email}\
{Id Username} $^{+}$ = {Id Username Email}\
{Id Email} $^{+}$ = {Id Username Email}\
{Username Email} $^{+}$ = {Id Username Email}\
{Id Username Email} $^{+}$ = {Id Username Email}

To turn this into a minimal basis, we start by applying the splitting rule so that each FD has a singleton RHS:

Id $\Rightarrow$ Username\
Id $\Rightarrow$ Email\
Username $\Rightarrow$ Id\
Username $\Rightarrow$ Email\
Email $\Rightarrow$ Id\
Email $\Rightarrow$ Username

We then try to remove each FD individually and check the closing set after each removal. In this case, we can see that a cyclical set of 3 FDs will be the smallest possible basis for this relation:

Id $\Rightarrow$ Username\
Username $\Rightarrow$ Email\
Email $\Rightarrow$ Id

We can then double-check the closing set for this new set of FDs:

{Id} $^{+}$ = {Id Username Email}\
{Username } $^{+}$ = {Id Username Email}\
{Email} $^{+}$ = {Id Username Email}\
{Id Username} $^{+}$ = {Id Username Email}\
{Id Email} $^{+}$ = {Id Username Email}\
{Username Email} $^{+}$ = {Id Username Email}\
{Id Username Email} $^{+}$ = {Id Username Email}

Notably, each of these FDs has a singleton RHS, and removing any FD, or any attribute in a given FD, would result in a different closing set. We therefore have a minimal basis for this relation.

# Recapping Sprint 4 Goals

- [x] Describe and identify, using a diagram or in words, some examples of weak entity sets and inheritance that exist in our current ERD/Database design
- [x] Construct arguments for 2 aspects of our existing schemata (why we should keep/change) based on the 8 principles of quality design
- [x] Demonstrate the process of computing a minimal basis for an existing relation in our schemata (or use a related but modified relation for demonstration purposes)

# Sprint 5 Goals

1. **Third Normal Form**: Check that our ERD conforms to 3NF; perform normalization or justification for not normalizing where applicable.

1. **Fourth Normal Form**: Check that our ERD conforms to 4NF; perform normalization or justification for not normalizing where applicable.

1. **Check Constraints and Triggers**: Implement at least one check and at least one trigger into our current system.

1. **NULL Values**: Incorporate NULL values into one or more of our relations and demonstrate how different query logic operates on these attributes when NULL vs. when valued.

1. **Testing SQL**: Construct an input domain model for a simplified version of one of our relations, and devise a set of unit tests to cover the entire domain for a given query.

1. **Simplifying SQL**: simplify a couple example queries by identifying the relational algebra operators present in each and using properties such as associativity and distributivity to make the queries more readable and expressive.
