
## Receive Notifications
### Diagram
![receive_notifications](https://github.com/user-attachments/assets/66964a39-a7a4-4148-b649-a6ce4562bccb)
### Code
```plantuml
@startuml
actor User
participant ":User" as UserObj
participant "System" as System
participant ":Notification" as NotificationObj

title "Receive Notifications"

User -> UserObj: openApp() or viewNotifications()
UserObj -> NotificationObj: requestNotifications(userID)
NotificationObj -> System: fetchNotificationsFromDB(userID)

alt Notifications Found
  System --> NotificationObj: returnNotifications(notificationsList)
  NotificationObj -> UserObj: presentNotifications(notificationsList)
  UserObj -> User: showNotifications()
else No Notifications
  System --> NotificationObj: emptyList
  NotificationObj -> UserObj: noNotifications()
  UserObj -> User: showNoNotificationsMessage()
end

@enduml
```

## Send Notifications
### Diagram
![send_notifications](https://github.com/user-attachments/assets/3c4891a9-c01a-40c2-87ff-3266eb5650e5)
### Code
```plantuml
@startuml
actor Admin
participant ":Admin" as AdminObj
participant "System" as System
participant ":Notification" as NotificationObj
participant ":User" as UserObj

title "Send Notifications"

Admin -> AdminObj: sendNotifications()
AdminObj -> System: prepareNotificationList()

alt Valid Notifications
  System -> NotificationObj: createNotifications(messageList)
  NotificationObj -> System: getAllUsers()
  alt Success
    System --> NotificationObj: returnUserList()
    loop for each user
      NotificationObj -> UserObj: deliverNotification(message)
      alt Delivery Success
        UserObj -> System: storeNotificationStatus("delivered")
        System --> UserObj: statusStored()
      else Delivery Failure
        UserObj --> NotificationObj: error("User unreachable")
      end
    end
    NotificationObj --> AdminObj: allNotificationsSent()
    AdminObj --> Admin: showConfirmation("Notifications sent")
  else UserListError
    System --> NotificationObj: error("Failed to fetch users")
    NotificationObj --> AdminObj: error("User list unavailable")
    AdminObj --> Admin: showError("Failed to send notifications")
  end
else Invalid Notifications
  System --> AdminObj: error("No valid notifications")
  AdminObj --> Admin: showError("Invalid or empty notification list")
end

@enduml
```

## Send Goal Reminders
### Diagram
![send_goal_reminders](https://github.com/user-attachments/assets/22563e47-19c6-4adc-b942-66ce322b52be)
### Code
```plantuml
@startuml
participant "System" as System
participant ":Notification" as NotificationObj
participant ":User" as UserObj

title "Send Goal Reminders"

System -> System: checkPendingReminders()
alt Reminders Needed
    System -> NotificationObj: createGoalReminders(reminderList)
    NotificationObj -> System: getUsersForReminders()
    alt Success
        System --> NotificationObj: returnUserList(usersNeedingReminders)
        loop For each user
            NotificationObj -> UserObj: deliverGoalReminder(reminder)
            alt Delivery Success
                UserObj -> System: logReminderReceived(userID)
                System --> UserObj: reminderStatusLogged()
            else Delivery Failure
                UserObj --> NotificationObj: error("User unreachable")
            end
        end
        NotificationObj --> System: remindersSent()
        System -> System: updateReminderStatus()
    else User List Error
        System --> NotificationObj: error("Failed to fetch user list")
        NotificationObj --> System: error("User list unavailable")
    end
else No Reminders
    System -> System: skipSendGoalReminders()
end

@enduml
```

## Send Achievement Alerts
### Diagram
![send_achievement_alerts](https://github.com/user-attachments/assets/c193ca98-5a51-481d-992a-d0352e5beb0f)
### Code
```plantuml
@startuml
participant "System" as System
participant ":Notification" as NotificationObj
participant ":User" as UserObj

title "Send Achievement Alerts"

System -> System: detectNewAchievements()
alt NewAchievementsFound
  System -> NotificationObj: createAchievementAlerts(achievementList)
  NotificationObj -> System: getUsersWithAchievements(achievementList)
  alt Success
    System --> NotificationObj: returnUserList(usersToNotify)
    loop For each user
      NotificationObj -> UserObj: deliverAchievementAlert(achievementInfo)
      alt Delivery Success
        UserObj -> System: logAlertReceived(userID, achievementID)
        System --> UserObj: alertStatusLogged()
      else Delivery Failure
        UserObj --> NotificationObj: error("User unreachable")
      end
    end
    NotificationObj --> System: alertsSent()
    System -> System: updateAchievementStatus()
  else FetchError
    System --> NotificationObj: error("User data unavailable")
    NotificationObj --> System: error("Could not retrieve user info")
  end
else NoNewAchievements
  System -> System: skipSendAchievementAlerts()
end

@enduml
```