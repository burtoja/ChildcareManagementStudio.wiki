## Install and Use Information
* Executable file to run the application is found on the [current release page](https://github.com/jburton6/ChildcareManagementStudio/releases/latest).  Just click on the `Setup.exe` file to download and then run the file.  The application should install and execute when that file is run locally on a Windows machine.
* Username and password are prefilled for development convenience.  This will be removed when deployed.  
The testing username and password are as follows: Username: `mmouse` and  Password: `mickey`

## Summary of Completed Items From Iteration 1
* 

## Test Report for Iteration 2
### Model classes:
The automated testing for the model classes was performed in a Unit Test Project using the .NET Framework.  All functionality that went beyond built-in logic was tested.  Composite properties (e.g., a person's full name) were tested to ensure that they return the appropriate value.  Input validation (e.g., ensuring that a person's social security number is valid) was also tested.  A list of properties that were tested is shown below.  
* 

### DAL and Controller classes:
The automated testing for the DAL & controller classes was also performed in a Unit Test Project using the .NET Framework.  At this point in the project, simple unit tests were written based on the current state of the production database.  A list of methods that were tested is shown below.
* 

### View
Views were tested manually using the following general process:
* Tab switching for both vertical (main) and horizontal (teacher) tab views
* Tab order verified on all UCs and forms
* Submit button functions verified with valid entries on all UCs and forms
* Cancel and close window (X) buttons verified
* Submit button functions with invalid entries verified (proper messages)

## Scope of Iteration 3 (relevant user stories highlighted in user story document found on page 5 of this wiki)
* 