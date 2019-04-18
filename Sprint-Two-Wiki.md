# Feature Backlog
## Boards to Use
We will be using 3 Quark D2000 Microcontrollers from Intel in order to run our software, running through a Leshan server.  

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

View House Overview
* The User should be able to view all information regarding the current state of the system if authenticated
* Information should be presented in a meaningful and visually appealing way

# Revised ERD
(need to add device info at least)
# System Necessities

# Software Component Interaction
(may not need to change anything)
# Visual of User Interaction Components
(Insert picture of boards/devices working)
# DB Creation Update
(need to tweak with ERD)
# Unit Tests to be Created