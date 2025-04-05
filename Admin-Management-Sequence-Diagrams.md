## Manage User Accounts
### Diagram
![image](https://github.com/user-attachments/assets/f4b91434-9b15-4def-94d5-697e4d0e3f3b)
### Code
```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant ":User" as UserObj
participant "System" as System

Admin -> AdminObj: manageAccounts()
AdminObj -> System: requestUserList()
alt Success
System --> AdminObj: returnUserList()
else System Error
System --> AdminObj: error("Database unavailable")
AdminObj --> Admin: showError("Failed to load users")
return
end

alt Create User
Admin -> AdminObj: createUser(username, email, password)
alt Valid Input
AdminObj -> UserObj: signUp(username, email, password)
alt Unique Username
UserObj -> System: saveUserData()
alt Success
System --> AdminObj: userCreated()
AdminObj --> Admin: showConfirmation("User created")
else Database Error
System --> AdminObj: error("Save failed")
AdminObj --> Admin: showError("Failed to create user")
end
else Duplicate Username
UserObj --> AdminObj: error("Username exists")
AdminObj --> Admin: showError("Username already taken")
end
else Invalid Input
AdminObj --> Admin: error("Invalid data")
AdminObj --> Admin: showError("Invalid user details")
end
else Edit User
Admin -> AdminObj: editUser(userID, newData)
alt User Exists
AdminObj -> UserObj: editProfile(newData)
UserObj -> System: updateUserData()
alt Success
System --> AdminObj: userUpdated()
AdminObj --> Admin: showConfirmation("User updated")
else Update Error
System --> AdminObj: error("Update failed")
AdminObj --> Admin: showError("Failed to update user")
end
else User Not Found
AdminObj --> Admin: error("User not found")
AdminObj --> Admin: showError("User does not exist")
end
else Delete User
Admin -> AdminObj: deleteUser(userID)
alt User Exists
AdminObj -> UserObj: deleteAccount()
UserObj -> System: removeUserData()
alt Success
System --> AdminObj: userDeleted()
AdminObj --> Admin: showConfirmation("User deleted")
else Delete Error
System --> AdminObj: error("Delete failed")
AdminObj --> Admin: showError("Failed to delete user")
end
else User Not Found
AdminObj --> Admin: error("User not found")
AdminObj --> Admin: showError("User does not exist")
end
end

@enduml
```
## Review User Activity
### Diagram
![image](https://github.com/user-attachments/assets/7906e43f-583b-49c9-b6bb-102532d242d0)
### Code
```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant "System" as System

Admin -> AdminObj: reviewUserActivity()
AdminObj -> System: requestActivityLogs(userID)

alt Logs Found and User Exists ' System performs lookup internally
    System --> AdminObj: returnActivityLogs(logData)
    AdminObj --> Admin: displayActivityLogs(logData)
else No Logs Found for User ' User exists, but has no log entries
    System --> AdminObj: error("No logs available")
    AdminObj --> Admin: showMessage("No activity logs found for this user") ' Use showMessage or similar for non-critical info
else User Not Found
    System --> AdminObj: error("User not found")
    AdminObj --> Admin: showError("Invalid user ID")
else System Error ' Optional: Catch other potential system failures
    System --> AdminObj: error("Failed to retrieve logs")
    AdminObj --> Admin: showError("An error occurred retrieving logs")
end

@enduml
```