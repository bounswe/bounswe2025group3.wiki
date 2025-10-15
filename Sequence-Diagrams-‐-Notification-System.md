
## Receive Notifications
### Diagram
![image](https://github.com/user-attachments/assets/3677bf40-2279-4a9f-bce7-4fe2ccb5e8b9)
### Code
```plantuml
@startuml
actor User
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj

User -> NotificationService: getNotifications(userID, type)
NotificationService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> NotificationService: userData(notification_enabled)
    alt Notifications Enabled
        NotificationService -> NotificationObj: fetchNotifications(userID, type)
        alt Notifications Found
            NotificationObj --> NotificationService: notificationList(message, type, eventID)
            NotificationService --> User: displayNotifications(notificationList)
            User -> NotificationService: markAsRead(notificationID)
            NotificationService -> NotificationObj: updateStatus(notificationID, is_read=true)
        else No Notifications
            NotificationObj --> NotificationService: emptyList
            NotificationService --> User: showMessage("No notifications available")
        end
    else Notifications Disabled
        NotificationService --> User: showMessage("Notifications are disabled")
    end
else Invalid User
    UserObj --> NotificationService: error("User not found")
    NotificationService --> User: showError("Please log in to view notifications")
end

@enduml
```

## Send Platform Notifications
### Diagram
![image](https://github.com/user-attachments/assets/c145047d-7446-46f4-acb9-b5ab11fb794e)

### Code
```plantuml
@startuml
actor Admin
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj

Admin -> NotificationService: sendPlatformNotification(adminID, message, userGroup, eventID)
NotificationService -> NotificationService: verifyAdmin(adminID)
alt Admin Authorized
    NotificationService -> UserObj: getUsersByGroup(userGroup)
    alt Valid User Group
        UserObj --> NotificationService: userList(notification_enabled)
        NotificationService -> NotificationObj: createNotification(message, userList, type="announcement", eventID)
        NotificationObj --> NotificationService: notificationCreated()
        NotificationService --> Admin: showConfirmation("Notifications sent to group")
    else No Users Found
        UserObj --> NotificationService: emptyList
        NotificationService --> Admin: showMessage("No users in specified group")
    end
else Unauthorized
    NotificationService --> Admin: showError("Admin access required")
end

@enduml
```

## Send Goal Reminders
### Diagram
![image](https://github.com/user-attachments/assets/3d541ccd-2367-46f1-b0fe-787018afa84b)
### Code
```plantuml
@startuml
actor System
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":Goal" as GoalObj
participant ":User" as UserObj

System -> NotificationService: checkPendingReminders()
NotificationService -> GoalObj: getPendingGoals()
alt Reminders Needed
    GoalObj --> NotificationService: goalList(goalID, userID, target)
    NotificationService -> UserObj: getUser(userID)
    alt Valid User
        UserObj --> NotificationService: userData(notification_enabled)
        alt Notifications Enabled
            NotificationService -> NotificationObj: createNotification(userID, message="Reminder: Goal " + target, type="goal_reminder")
            NotificationObj --> NotificationService: notificationCreated()
            NotificationService -> UserObj: deliverNotification(message)
            NotificationService -> GoalObj: updateReminderStatus(goalID)
            GoalObj --> NotificationService: statusUpdated()
        else Notifications Disabled
            NotificationService --> System: skipUser(userID)
        end
    else User Not Found
        UserObj --> NotificationService: error("User not found")
        NotificationService --> System: skipGoal(goalID)
    end
else No Reminders
    GoalObj --> NotificationService: emptyList
    NotificationService --> System: skipSendReminders()
end

@enduml
```

## Receive Event Notifications
### Diagram
![image](https://github.com/user-attachments/assets/da501e65-c0fa-4f5a-819a-ebbcd1cea8ad)
### Code
```plantuml
@startuml
actor User
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj
participant ":Event" as EventObj

User -> NotificationService: getNotifications(userID, type="event")
NotificationService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> NotificationService: userData(notification_enabled)
    alt Notifications Enabled
        NotificationService -> EventObj: getUserEvents(userID)
        alt Events Found
            EventObj --> NotificationService: eventList(eventID, title)
            NotificationService -> NotificationObj: fetchNotifications(userID, type="event")
            NotificationObj --> NotificationService: notificationList(message, eventID)
            NotificationService --> User: displayNotifications(notificationList)
            User -> NotificationService: markAsRead(notificationID)
            NotificationService -> NotificationObj: updateStatus(notificationID, is_read=true)
        else No Events
            EventObj --> NotificationService: emptyList
            NotificationService --> User: showMessage("No event notifications available")
        end
    else Notifications Disabled
        NotificationService --> User: showMessage("Notifications are disabled")
    end
else Invalid User
    UserObj --> NotificationService: error("User not found")
    NotificationService --> User: showError("Please log in to view notifications")
end

@enduml
```

## Send Event Announcements
### Diagram
![image](https://github.com/user-attachments/assets/0907183b-bd41-42b2-bb64-2de0099b3d2c)
### Code
```plantuml
@startuml
actor Admin
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj
participant ":Event" as EventObj

Admin -> NotificationService: sendEventAnnouncement(adminID, message, userGroup, eventID)
NotificationService -> NotificationService: verifyAdmin(adminID)
alt Admin Authorized
    NotificationService -> EventObj: getEvent(eventID)
    alt Valid Event
        EventObj --> NotificationService: eventData(title)
        NotificationService -> UserObj: getUsersByGroup(userGroup)
        alt Valid User Group
            UserObj --> NotificationService: userList(notification_enabled)
            NotificationService -> NotificationObj: createNotification(message, userList, type="event_announcement", eventID)
            NotificationObj --> NotificationService: notificationCreated()
            NotificationService --> Admin: showConfirmation("Event announcement sent")
        else No Users Found
            UserObj --> NotificationService: emptyList
            NotificationService --> Admin: showMessage("No users in specified group")
        end
    else Invalid Event
        EventObj --> NotificationService: error("Event not found")
        NotificationService --> Admin: showError("Invalid event ID")
    end
else Unauthorized
    NotificationService --> Admin: showError("Admin access required")
end

@enduml
```