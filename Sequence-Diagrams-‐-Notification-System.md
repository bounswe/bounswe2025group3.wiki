
## Receive Notifications
### Diagram
![image](https://github.com/user-attachments/assets/45110978-d8e5-46e4-8241-edfe45a8877f)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Notification" as NotificationObj
participant "Database" as DB

title "Receive Notifications"

User -> System: viewNotifications()
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> UserObj: checkNotificationEnabled(userID)
    alt Notifications Enabled
        UserObj --> System: notificationEnabled=true
        System -> NotificationObj: receiveNotifications(userID)
        NotificationObj -> DB: fetchNotifications(userID)
        alt Notifications Found
            DB --> NotificationObj: List<Notification>
            NotificationObj --> System: List<Notification>
            System --> User: displayMessage("Notifications displayed", List<Notification>)
        else No Notifications
            DB --> NotificationObj: emptyList
            NotificationObj --> System: emptyList
            System --> User: displayMessage("No notifications available")
        else Database Error
            DB --> NotificationObj: error
            NotificationObj --> System: error
            System --> User: displayMessage("Failed to fetch notifications due to database error")
        end alt
    else Notifications Disabled
        UserObj --> System: notificationEnabled=false
        System --> User: displayMessage("Notifications are disabled")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to view notifications")
end alt

@enduml
```

## Send Notifications
### Diagram
![image](https://github.com/user-attachments/assets/ff8e518f-2986-4e7a-a2d2-79d6796ac899)
### Code
```plantuml
@startuml
actor Admin
participant ":System" as System
participant ":Admin" as AdminObj
participant ":Notification" as NotificationObj
participant ":User" as UserObj
participant "Database" as DB

title "Send Notifications"

Admin -> System: sendPlatformNotifications(message, userGroup)
System -> AdminObj: verifyAdmin()
alt Admin Authorized
    AdminObj --> System: adminID
    System -> AdminObj: sendPlatformNotifications(message, userGroup)
    AdminObj -> DB: fetchUsers(userGroup)
    alt Valid User List
        DB --> AdminObj: List<User>
        AdminObj -> NotificationObj: sendNotifications(message, userGroup)
        loop for each user
            NotificationObj -> UserObj: checkNotificationEnabled(userID)
            alt Notifications Enabled
                UserObj --> NotificationObj: notificationEnabled=true
                NotificationObj -> UserObj: deliverNotification(userID, message, type="announcement")
                alt Delivery Success
                    UserObj -> DB: storeNotification(userID, message, type, status="delivered")
                    DB --> UserObj: success
                else Delivery Failure
                    UserObj --> NotificationObj: error("User unreachable")
                    UserObj -> DB: storeNotification(userID, message, type, status="failed")
                    DB --> UserObj: success
                end alt
            else Notifications Disabled
                UserObj --> NotificationObj: notificationEnabled=false
            end alt
        end
        NotificationObj --> AdminObj: notificationsProcessed()
        AdminObj --> System: true
        System --> Admin: displayMessage("Notifications sent successfully")
    else No Users Found
        DB --> AdminObj: emptyList
        AdminObj --> System: false
        System --> Admin: displayMessage("No users found for the specified group")
    else Database Error
        DB --> AdminObj: error
        AdminObj --> System: false
        System --> Admin: displayMessage("Failed to fetch users due to database error")
    end alt
else Admin Not Authorized
    AdminObj --> System: error
    System --> Admin: displayMessage("Unauthorized: Admin access required")
end alt

@enduml
```

## Send Goal Reminders
### Diagram
![image](https://github.com/user-attachments/assets/1e4a9a47-d38c-4ebb-b50c-dec432f7c05c)
### Code
```plantuml
@startuml
actor System
participant ":System" as SystemObj
participant ":Notification" as NotificationObj
participant ":User" as UserObj
participant "Database" as DB

title "Send Goal Reminders"

System -> SystemObj: checkPendingReminders()
SystemObj -> DB: fetchPendingGoals()
alt Reminders Needed
    DB --> SystemObj: List<Goal>
    SystemObj -> NotificationObj: sendGoalReminders(goalID)
    NotificationObj -> DB: getUserForGoal(goalID)
    alt User Found
        DB --> NotificationObj: userID
        NotificationObj -> UserObj: checkNotificationEnabled(userID)
        alt Notifications Enabled
            UserObj --> NotificationObj: notificationEnabled=true
            NotificationObj -> UserObj: deliverGoalReminder(userID, goalID, message)
            alt Delivery Success
                UserObj -> DB: storeNotification(userID, message, type="goal_reminder", status="delivered")
                DB --> UserObj: success
                UserObj --> NotificationObj: true
                UserObj --> UserObj: displayMessage("Goal reminder received")
            else Delivery Failure
                UserObj --> NotificationObj: error("User unreachable")
                UserObj -> DB: storeNotification(userID, message, type="goal_reminder", status="failed")
                DB --> UserObj: success
                UserObj --> NotificationObj: false
            end alt
        else Notifications Disabled
            UserObj --> NotificationObj: notificationEnabled=false
            NotificationObj --> SystemObj: false
        end alt
        NotificationObj --> SystemObj: remindersProcessed()
        SystemObj -> DB: updateReminderStatus(goalID)
        DB --> SystemObj: success
    else User Not Found
        DB --> NotificationObj: error("No user for goal")
        NotificationObj --> SystemObj: false
    else Database Error
        DB --> NotificationObj: error
        NotificationObj --> SystemObj: false
    end alt
else No Reminders
    DB --> SystemObj: emptyList
    SystemObj -> SystemObj: skipSendGoalReminders()
end alt

@enduml
```

## Send Achievement Alerts
### Diagram
![image](https://github.com/user-attachments/assets/7dda7ceb-37e0-4b58-be0d-f2c34771c1b2)
### Code
```plantuml
@startuml
actor System
participant ":System" as SystemObj
participant ":Notification" as NotificationObj
participant ":User" as UserObj
participant "Database" as DB

title "Send Achievement Alerts"

System -> SystemObj: detectNewAchievements()
SystemObj -> DB: fetchNewAchievements()
alt New Achievements Found
    DB --> SystemObj: List<Achievement>
    SystemObj -> NotificationObj: sendAchievementAlerts(achievementID)
    NotificationObj -> DB: getUserForAchievement(achievementID)
    alt User Found
        DB --> NotificationObj: userID
        NotificationObj -> UserObj: checkNotificationEnabled(userID)
        alt Notifications Enabled
            UserObj --> NotificationObj: notificationEnabled=true
            NotificationObj -> UserObj: deliverAchievementAlert(userID, achievementID, message)
            alt Delivery Success
                UserObj -> DB: storeNotification(userID, message, type="achievement_alert", status="delivered")
                DB --> UserObj: success
                UserObj --> NotificationObj: true
                UserObj --> UserObj: displayMessage("Achievement alert received")
            else Delivery Failure
                UserObj --> NotificationObj: error("User unreachable")
                UserObj -> DB: storeNotification(userID, message, type="achievement_alert", status="failed")
                DB --> UserObj: success
                UserObj --> NotificationObj: false
            end alt
        else Notifications Disabled
            UserObj --> NotificationObj: notificationEnabled=false
            NotificationObj --> SystemObj: false
        end alt
        NotificationObj --> SystemObj: alertsProcessed()
        SystemObj -> DB: updateAchievementStatus(achievementID)
        DB --> SystemObj: success
    else User Not Found
        DB --> NotificationObj: error("No user for achievement")
        NotificationObj --> SystemObj: false
    else Database Error
        DB --> NotificationObj: error
        NotificationObj --> SystemObj: false
    end alt
else No New Achievements
    DB --> SystemObj: emptyList
    SystemObj -> SystemObj: skipSendAchievementAlerts()
end alt

@enduml
```