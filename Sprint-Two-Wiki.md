# Feature Backlog
## Boards to Use
We will be using 3 Quark D2000 Microcontrollers from Intel in order to run our software, running through a Leshan server.  

## [Deployment Info/How To](https://github.com/computationalmystic/Zephyr-group2/wiki/Sprint-2-Deployment)
## Languages
* html
* javascript
* C (zephyr libraries)

# Functional Requirement Specs
## System Requirements
* Webserver to host UI 
* Database to store user information and routines
* Microcontrollers for each device 
* Raspberry Pi to serve as central hub 

## Use Case Requirements

### Disable/Enable Appliances
* System and User should be able to tell whether an appliance is enabled or disabled
* User should be able to toggle the system if authenticated
* User should not be allowed to toggle the system if they don’t have the proper credentials to do so
* System should have a protocol for handling enabled/disabled appliances if the system goes offline (i.e if offline, the oven is automatically turned off, lights are turned on, etc.)

### Remove User
* User should be able to see who all is a user in their system
* User should be able to remove user from system if they have the proper credentials
* User should not be able to remove a user from the system if they don’t have the proper credentials

### Add User
* User should be able to see who all is a user in their system
* User should be able to add user to system if they have the proper credentials
* User should not be able to add a user to the system if they don’t have the proper credentials

### Arm System (Similar to Use Case one but different and important enough to have its own Use Case)
* User should be able to arm/disarm system if authenticated
* System should be able to follow a protocol if an intruder is detected (sound alarm, notify all users, etc)
* System should be able to contact law enforcement if armed and intruder is detected
* System should save camera footage (if applicable) from right before an intruder is detected to when the system is disabled

### View House Overview
* The User should be able to view all information regarding the current state of the system if authenticated
* Information should be presented in a meaningful and visually appealing way

# Revised ERD
![ERD Diagram](https://github.com/computationalmystic/Zephyr-group2/blob/master/Sprint2/DB/updatedERD.png?raw=true)
# System Necessities

## Disable/Enable Appliances
* Data Sources: System Owner/Administrator (aka parents), devices in the house that are applied in this feature (devices you can enable and disable), device enable/disable schedule (a prewritten schedule written for when each device should be enabled/disabled)
* Reasoning: The use case’s triggers come from one of two places: directly from the authenticated user, or through a predetermined schedule written by an authenticated user.  While in the end, both data sources are coming from the same place (authenticated user), within the scope of the use case they’re different sources, so they have to be treated as such.  The only other source of data necessary is the devices that are being used, so that the system knows what it’s actually toggling. 

* Functions: `getData(data?), establishConnection(), enable(device), disable(device), killConnection()`
* Reasoning: getData() will serve as the entry point to the use case (and possibly as the ‘main’ function, and it will retrieve the data from the sources (data? Is listed as a parameter because I’m not sure if it will go out and retrieve the data, or if it will be passed in from another class, with the other class calling it).  establishConnection() will then establish a connection to the user’s home system, and if the connection is successful, getData will determine if the device is on or off.  If it’s on, disable(device) will be called, otherwise enable(device) will be called.  Finally, killConnection() will be called, and then getData() will terminate.

## Remove User
* Data Sources: current database, initiating user
* Reasoning: The current database is needed so that once the action is initiated, the software can find the user trying to be removed, and make sure they exist/can be removed.  The current database is also needed to verify the user that is doing the removing has the credentials to do so.  The initiating user is also a needed source, since they’ll be providing which user needs to be removed, as well as references to check the database for their own credentials and the to be removed user.  

* Functions: `removeUser(), checkCredentials(), deleteFromDatabase()`
* Reasoning: removeUser() will serve as entry point and main function for this use case.  removeUser() will call checkCredentials() to make sure both the removing user and the to be removed user is allowed, and if it returns true, deleteFromDatabase() will be called.  deleteFromDatabase() will trigger the SQL (or call a function outside this scope to do it) to remove the user.  removeUser() will then terminate.

## Add Users
* Data Sources: current database, initiating user
* Reasoning: The current database is needed so that once the action is initiated, the software can find the user trying to be add, and make sure they don’t exist yet.  The current database is also needed to verify the user that is doing the adding has the credentials to do so.  The initiating user is also a needed source, since they’ll be providing which user needs to be added, as well as a reference to check the database for their own credentials.  

* Functions: `addUser(), checkCredentials(), addToDatabase()`
* Reasoning: addUser() will serve as entry point and main function for this use case.  addUser() will call checkCredentials() to make sure the adding user is authenticated, and if it returns true, addToDatabase() will be called.  addToDatabase() will trigger the SQL (or call a function outside this scope to do it) to add the user.  addUser() will then terminate.

## Arm System
* Data Sources: local law enforcement, house system, initiating user
* Reasoning: House system is a required data source, so the software knows the current status of the security.  Local law enforcement info is also a necessary data source, so the software knows who to contact if the system is armed, and an intruder enters.  Initiating user is also needed so the software can verify they have the authority to 

* Functions: `armSystem(), verifyUser(), connectToSystem(), enableSystem(), killConnection()`
* Reasoning: armSystem() is the entry point/main function for this use case.  verifyUser() checks the user has the authority to arm the system.  connectToSystem() then establishes a connection to the home system.  If the system isn’t already enabled, enableSystem() is called, which is the function that actually turns on and arms the system.  killConnection() is then called, then armSystem() terminates.  

## View House Overview
* Data Sources: user database, house system
* Reasoning: The user database is needed to verify the user is authenticated to view the system.  Once the user is authenticated, all that’s needed is the house system, which has all the information to be displayed to the user.

* Functions: `viewSystem(), verifyUser(), getInformation()`
* Reasoning:  viewSystem() will serve as the main function/entry point to this use case.  viewSystem() will call verifyUser() to make sure the user is allowed to view the system.  If viewSystem() returns successfully, getInformation() is then called to connect to the house database and retrieve all the data.  viewSystem() is then terminated.

# Software Component Interaction
[How Software Components Interact (I know this isn't in MD but for some reason the image I was trying to insert was acting odd)](https://docs.google.com/document/d/1EL49j3wXngtlJh-4Db6v3GyXLfREyJGsnSf9UItA-v0/edit)
# Visual of User Interaction Components
(Insert picture of boards/devices working)
# DB Creation Update
See sprint2 folder in code

# Unit Tests to be Created
`testVerifyUser() //input: a user id who is in the database and one that's not, expected output: 'true' and 'false'

testGetData() //input: data id(? if necessary), expected output: current state of the system`