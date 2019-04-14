**Sprint One Design Docs**

[Functional Requirements Doc](https://docs.google.com/document/d/1IR7RnU6FmIgIWQ0ZCarLKbOvv6x55H-vu3L8cTqH0FA/edit?usp=sharing)

**Use Case Stubs**


````
//Use Case: Disable/Enable Appliances

//Input: data could be an input, depending on how we want to 
//implement the function
//Output: the data regarding the system information
getData(data?)

//Input: no input (assuming network info is already available
//Output: none 
establishConnection()

//Input: the device you want to enable
//Output: none 
enable(device)

//Input: the device you want to disable
//Output: none
disable(device)

//Input: none
//Output: none
killConnection()

//Use Case: Remove User

//Input: A reference to the user removing, and the user being 
//removed
//Output: None
removeUser()

//Input: A reference to the user removing, and the user being 
//removed
//Output: a boolean value as to whether the credentials are 
//valid
checkCredentials()

//Input: a reference to the user to be removed
//Output: none
deleteFromDatabase()

//Use Case Add User

//Input: A reference to the user adding, and the user being 
//added
//Output: None
addUser()

//Input: A reference to the user adding, and the user being 
//added
//Output: a boolean value as to whether the credentials are 
//valid
checkCredentials()

//Input: a reference to the user to be added
//Output: none
addToDatabase()

//Use Case: Arm System

//Input: A reference to the user arming the system
//Output: None
armSystem()

//Input: A reference to the user arming the system
//Output: a boolean value representing if the user is verified
verifyUser()

//Input: None
//Output: boolean value if system is enabled
connectToSystem()

//Input: None
//Output: None
enableSystem()

//Input: None
//Output: None
killConnection()

//Use Case: View House Overview

//Input: a reference to the user trying to view the system
//Output: none
viewSystem()

//Input: a reference to the user trying to view the system
//Output: a boolean value representing if the user is verified
verifyUser()

//Input: None
//Output: System Info? (could also be displayed w/in function)
getInformation()
````


[Use Case Specifics (4.1)](https://docs.google.com/document/d/19rlTnqH2ZN5SNd6TsIEW4cIiNmE-F4A9VZzlDa8v-1I/edit?usp=sharing)

[How Software Components Link Together (4.2)](https://docs.google.com/document/d/1EL49j3wXngtlJh-4Db6v3GyXLfREyJGsnSf9UItA-v0/edit?usp=sharing)