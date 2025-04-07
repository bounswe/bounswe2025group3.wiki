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
## Send Platform Notifications
### Diagram
![image](https://github.com/user-attachments/assets/2c6a3448-2f0d-4479-b545-283769d504cf)
### Code
```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant "System" as System
participant ":Notification" as NotificationObj
participant ":User" as UserObj

Admin -> AdminObj: sendPlatformNotifications()
AdminObj -> System: prepareNotification(message)
alt Valid Message
System -> NotificationObj: createNotification(message)
NotificationObj -> System: getAllUsers()
alt Success
System --> NotificationObj: returnUserList()
loop For each user
NotificationObj -> UserObj: receiveNotification(message)
alt Delivery Success
UserObj -> System: storeNotification()
System --> UserObj: notificationStored()
else Delivery Failure
UserObj --> NotificationObj: error("User unreachable")
end
end
NotificationObj --> AdminObj: notificationSent()
AdminObj --> Admin: showConfirmation("Notifications sent")
else User List Error
System --> NotificationObj: error("Failed to fetch users")
NotificationObj --> AdminObj: error("User list unavailable")
AdminObj --> Admin: showError("Failed to send notifications")
end
else Empty Message
System --> AdminObj: error("Message cannot be empty")
AdminObj --> Admin: showError("Invalid message")
end

@enduml
```
## Access Analytics Dashboard

### Diagram

![image](https://github.com/user-attachments/assets/a7298b86-0a0f-4671-bc79-61d88883bd4c)

### Code

```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant "System" as System

Admin -> AdminObj: accessAnalytics()
AdminObj -> System: requestAnalyticsData()
alt Success
System --> AdminObj: returnAnalyticsData()
AdminObj --> Admin: displayAnalyticsDashboard()
else Data Unavailable
System --> AdminObj: error("Analytics unavailable")
AdminObj --> Admin: showError("Failed to load analytics")
end

@enduml
```
## Modify Platform Settings
### Diagram
![image](https://github.com/user-attachments/assets/2ccdd2c5-2af6-4b72-a1f8-4144f7c5a032)
### Code
```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant "System" as System

Admin -> AdminObj: modifyPlatformSettings()
AdminObj -> System: requestCurrentSettings()
alt Success
System --> AdminObj: returnSettings()
Admin -> AdminObj: updateSettings(newSettings)
alt Valid Settings
AdminObj -> System: saveSettings(newSettings)
alt Success
System --> AdminObj: settingsUpdated()
AdminObj --> Admin: showConfirmation("Settings updated")
else Save Error
System --> AdminObj: error("Save failed")
AdminObj --> Admin: showError("Failed to update settings")
end
else Invalid Settings
AdminObj --> Admin: error("Invalid settings")
AdminObj --> Admin: showError("Settings not allowed")
end
else Fetch Error
System --> AdminObj: error("Settings unavailable")
AdminObj --> Admin: showError("Failed to load settings")
end

@enduml
```

## Moderator Communicating with Violating Users
### Diagram
![communicating_violation](https://github.com/user-attachments/assets/90031bf1-f3b0-4f00-b5b1-389c781d6ada)

### Code
```plantuml
@startuml
' Sequence Diagram for Communicate with Violating Users
actor Moderator
participant ":Moderator" as ModObj
participant "System" as System
participant ":User" as UserObj
participant ":Notification" as NotificationObj

Moderator -> ModObj: communicateWithViolatingUsers(userID, message)
ModObj -> System: getUser(userID)
alt User Exists
    System -> UserObj: retrieveUser(userID)
    UserObj --> System: userData
    System --> ModObj: returnUser(userData)
    ModObj -> NotificationObj: createCommunication(userID, moderatorID, message)
    NotificationObj -> System: storeMessage(communicationData)
    System --> NotificationObj: messageStored(true)
    NotificationObj -> UserObj: sendNotification(message)
    UserObj --> NotificationObj: notificationDelivered(true)
    NotificationObj --> ModObj: communicationSent(true)
    ModObj --> Moderator: showConfirmation("Message sent to user")
else User Not Found
    System --> ModObj: error("User not found")
    ModObj --> Moderator: showError("Invalid user ID")
end

alt User Responds
    UserObj -> NotificationObj: respondToModerator(response)
    NotificationObj -> System: storeResponse(responseData)
    System --> NotificationObj: responseStored(true)
    NotificationObj -> ModObj: deliverResponse(response)
    ModObj --> Moderator: displayUserResponse(response)
end

@enduml
```











