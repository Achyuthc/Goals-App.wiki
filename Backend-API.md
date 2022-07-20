urlsfor CRUD operations



used express router for routing URLs


# 1. routes:
* '/' for register user

* '/login' for login user

# 2. models:

* goal model contains goal information such as
* user ,goal text
* include the timestamps

* user model contains user information such as
* name ,email,encrypted password
* includes timestamps

# 3. middleware 
* contains authMiddleware for checking authentication and error handling

# 4.controllers

* goal Controllers 
  * getGoals function return all the goals of a particular user.
  * set goal function sets the goal if goal creation is successful then returns with goal 
    information with 200 status code that the goal is created.
  * updateGoal to update perticular type of goal by ID, returns updated goal.
  * deleteGoal to delete the goal by id, return ID.

* user controllers
  * register user function to register the user into the database and store the 
   information in the database.store password by hashing the password using bcryptj. 
   returns the user created or already exits in the database.
  * login user function handles whether the user is authenticated or not
  

   
  


  











