# Scheduling
Nov 20-23: Migrating to Spring boot, separating controller classes, and solving the related errors.\
Nov 24-27: Creating the login feature.\
Nov 27-30: Creating a web service integration for the project.\
Dec 1-3: Blackbox testing, Maintenance, and Documentation.


# Developer Responsibilities

Parham: Login and homepage feature (10 marks)

# Use Cases
## Edit Table Status Feature



**Use case: Login Feature**

**Iteration:3** , Last modification: Dec 2nd, 20202  by Parham Shagerdmootab.

**Primary Actor:** The server or the host of the restaurant** 

**Goal in the context:** Add a level of security to the system so not just anyone could modify the settings of the restaurant. 

**Preconditions:** The server/host must have a profile in the system or basically a row in the server table in the database. 

**Trigger:** When a server/host decides to use the application 

**Scenario:**    
1- User runs the program.  
2- He/She goes to login page and enters his/her credentials and logs into the system.(Inputs on the log in page is case sensitive)  
3- He/she can use any feature of the system that he/she needs.  
4- He/She doesn't need to login again until he/she selects the logout button on the homepage.  
5- Lets say, his/her shift ends and would like to log out of the system, he/she logs out
and no one else has access to the system under his/her name.  


**Exception:**    
1-If the user enters wrong information to log in an error message will be shown and is prevented to login.  
2-If the user is not logged in and tries to access the system pages using context, he/she will be redirected to the log in page and is asked to log in first.  


**Priority:**
It is of high priority to make sure the right user is logged in.  
**Channel to actor:**
Via PC based and internet connection  
**Secondary actors:** 
Developer of this feature.  
**Open issues:**
No open issues  


# Blackbox Test
![BlackBoxTest](https://user-images.githubusercontent.com/70051867/100970791-7d0e1a80-34ea-11eb-8be5-07f157db07ca.JPG)
