# Welcome to ICP 12 Wiki!

## Details of the Group: 
### Mobile ICP 12 :
<br>ICP Group number : 23 
<br>Name : Lakshmi Manjusha Namburi
<br>Email : mnb2v@umsystem.edu

### Partner Details : 
<br>Partner Name : Shravya Sri Kanchi
<br>Partner Email : skff4@umsystem.edu
<br>Partner's Repository : https://github.com/UMKC-APL-WebMobileProgramming/ICP12-shravyakanchi

## Given Task :  For this ICP we have been asked to do the following: 
* Add the following functionalities to the given Sql lite source code : 
1. Deleting employee or employer details.
2. Updating employee details.

* Add the following functionalities to the given Firebase source code : 
1. Logout feature.
2. Delete feature.

### Description about the "Employee/Employer" with SQL lite Task: 
* Initially we are provided with the source code for an application that contains Employee and Employer activity.
* The Employer activity application consists of the following fields : Company Name, Description, Established date and the Employee activity consists of  the following fields : Employee first name, Employee Last name, Date Of Birth, Job Role, Joining Date and Company Name.
* In order to implement the delete functionality, I have added the deleteFromDB() function in order to delete the records from the database.
* I have created an instance for the database and used the Where clause to select the record to be deleted.
* I have also added UpdatetoDB() function for updating the employee records then I have created an instance for the database and used the Where clause to select the record to be updated as well.

### The below screen shots are the code snippets for the SQLite task:
#### The below is the screenshot for activity page
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP12/Screenshots/SQLite_activity_code.PNG)

### The screen shots of code snippets for this task : 
#### The below are the screenshots for Update and Delete code : 
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP12/Screenshots/SQLite_code.PNG)

### The screen shots below are the output of the SQLite task : 
#### The below is the screenshot of the Home screen of the "Employee/Employer" Activity Page: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_homepage.PNG)

#### The below is the screenshot of the screen for entering Employer Details
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_employer.PNG)

#### The below is the screenshot of the screen for entering Employee Details :
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_employee.PNG)


### Description about the "Signing/Signup" with Firebase Task: 
* I have added Logout Feature to the application.
* In the Java file I have added the functionality for Logout button which when clicked we will get redirected from home page to sign in page. 

## Description of how the SignUp/SignIn Application works:
* Initially, the Home Screen has the SignUp/SignIn buttons which when clicked the user can enter the respective details. 
* After the details are entered, an account will be created for the user.
* Then it takes the user to the SignIn page.
* Once the user signs in, he/she can update the name and phone number using the Update button.
* I have included the Logout which when clicked, it redirects user to the SignIn/SignUp page. Similarly using the delete button, the account can be deleted and the user will be redirected to the SignIn page.
* Using Firebase we have created the Delete and logout buttons to the existing user details page which when clicked the user can delete the details of the user as well as logout after signing in.

### Below are the screenshots of the output for the Mobile application: 

#### The below is the screenshot of the Home Screen: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_home.PNG)

#### The below is the screenshot of the database: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_database.PNG)

#### The below is the screenshot of the Realtime database: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_realtimedatabase.PNG)

#### The below is the screenshot of the Sign in screen: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_signin.PNG)

#### The below is the screenshot of the Sign up screen:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_signup.PNG)

#### The below is the screenshot of the Logout and Delete screen:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_update_delete.PNG)