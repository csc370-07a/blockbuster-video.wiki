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

___

From there we explored collaborative ERD tooling and settled on Lucid.app where we produced this ERD:

![Database ER diagram - Sprint 1](https://github.com/csc370-07a/blockbuster-video/assets/35816999/dcb27ee9-79eb-46db-b5f9-1205eba2ccf3)

___


Finally, we produced a video that highlights some queries that demonstrate the competencies that we have developed thus far which can be found here.

Additionally, the queries used in the video can be found here.
