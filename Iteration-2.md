# Scheduling
Nov 1-3: Planning and analysis of the feature at hand\
Nov 4-7: Creating DAO, Mapper, and view for tables status\
Nov 7-9: Creating the controller\
Nov 10-12: Fixing the referential integrity and other bugs related to database\
Nov 12-14: Unit and Integration testing\
Nov 14-18: Documentation

# Developer Responsibilities
~~Jacky: Checkout (5 marks)~~\
Parham: Edit table status to reserve a table ~~(5 marks)~~ (10 marks)\

# Use Cases
## Edit Table Status Feature



**Use case: Changing the status of a table in the restaurant.**

**Iteration:** 2, Last modification: November 17, 2020 by Parham Shagerdmootab.

**Primary Actor:** The server of the restaurant

**Goal in the context:** Change the availability of a specific table in the restaurant with the corresponding information.

**Preconditions:** The server must be logged in with his/her credentials.

**Trigger:** The server decides to change the status of a table in a given scenario

**Scenario:**

1. The server is logged into the system and is on the tables page.
2. A customer walks into the restaurant and is assigned a table by the server. The server chooses an available table from the list of available tables on the tables page.
3. The customer is seated at the table and server selects the edit link of the available table to change the status of that table.
4. The server is redirected to the change status page in which he will enter the information about that table.
5. The server clicks submit and will be redirected back to the tables page with the unavailable table in the unavailable list.
6. The customer orders and server select the edit link of the table to assign the certain bill to the table.
7. Customer checks out and server selects the edit link again to change the availability of the table to available.
8. Then the server will be redirected to tables page and will see the table in the available tables list again.

**Exception:**

1. In the edit table page for an available table, the server enters a reservation id that doesn&#39;t exist in the database-System will show the appropriate alert message.
2. The maximum and the minimum time for entering a walk-in time in the available table edit section is from 11am to 11pm – Page will not accept any other time out of that range.
3. In the edit table page for an unavailable table, the server enters a bill ID that doesn&#39;t exist - System will show the appropriate alert message.

**Priority:** High priority, to be implemented in reservation feature in iteration 3.

**Channel to actor:** Via PC based and internet connection

**Secondary actors:** Manager of the restaurant

**Open issues:**

1. How to protect the system from other servers to not modify someone else&#39;s assigned table?
2. Will we provide higher quality so that servers can change the status of tables from a link on the map of the restaurant? This way they don&#39;t have to look for the table Id in the list of tables.



# Sequence Diagrams

## Tables page
![SeqDiagram1](https://user-images.githubusercontent.com/70051867/99515337-a99a3200-2941-11eb-8583-092c3fd3ee13.JPG)

## Editing Table's status
![SeqDiagram2](https://user-images.githubusercontent.com/70051867/99515366-b61e8a80-2941-11eb-946c-eda72b4b2d30.JPG)


# Risk Register
![Risk Register](https://user-images.githubusercontent.com/70051867/99525652-fa645780-294e-11eb-9606-df4712e9bcb9.JPG)

