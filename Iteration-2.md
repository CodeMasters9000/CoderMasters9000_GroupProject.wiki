# Scheduling
Nov 1-7: Planning\
Oct 10-11: Construct a DB\
Oct 12-23: Program Coding\
Oct 24: Testing implementations\
Oct 26-28: Complete documentation and hand in\
Note: due to a member withdrawing from the class, we had to take a day to replan our schedule and features.
Our features were finished 24th and everything was pushed back accordingly.
# Developer Responsibilities
~~Jacky: View Bills and add a new Bill with server and reservation ~~(5 marks)~~\
Parham: Edit and view server information such as personal info and passwords ~~(5 marks)~~ (10 marks)\

# Use Cases
## Edit Table Status

Edit table status feature, is the feature which allows the waiters/hosts to edit a table's info including what bill a specific table is associated with, which server is in charge of that table and etc. The process of this feature starts with the user sending "/tables" request which will be responded by the controller and then the user will be shown the tables.jsp page which includes available and unavailable tables which are retrieved from h2 database and then organized in the controller method in the controller class. This page also includes links that send "/editTables" request asscoiated with the corresponding table id as the parameter of the controller method. Controller method will then retrieve the table object with the corresponding id from the database and then adds the tables object a model attribute which can later be used in editTable.jsp. "editTable.jsp" is actually the response page that the controller method will return in response to editTables get request. Thereafter, in edit Table page user will be shown a form to modify the information of the table. And when the submit button is clicked /editTable post request is sent to the controller class and the controller method that is in charge, will get the form elements as method parameters. Then it will build a table object using that info and will pass it to update table method in the DAO. If that method runs successfully a success message and a failure message in case of failure will be send to the tables page as a model attribute. "tables.jsp" is actually the response to the post request.
