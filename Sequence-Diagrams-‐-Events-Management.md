## Create Event
### Diagram
![image](https://github.com/user-attachments/assets/6a4bb5f0-e119-4138-832c-6f66bd65f600)
### Code
```plantuml
@startuml
actor "Admin/Moderator" as Creator
participant ":EventService" as EventService
participant ":EventType" as EventTypeObj
participant ":Event" as EventObj

Creator -> EventService: createEvent(title, eventTypeID, startDate, endDate, location, photo, description)
alt Valid Input
    EventService -> EventTypeObj: getEventType(eventTypeID)
    EventTypeObj --> EventService: eventTypeData
    EventService -> EventObj: createEvent(title, eventType, startDate, endDate, location, photo, description, status=Active)
    EventObj --> EventService: eventCreated(eventID)
    EventService --> Creator: showConfirmation("Event " + title + " created")
else Invalid Input
    EventService --> Creator: showError("Invalid event details")
end

@enduml
```
## Manage Event Types
### Diagram
![image](https://github.com/user-attachments/assets/c2ae042c-2343-4a0d-9e2d-b8a193910204)
### Code
```plantuml
@startuml
actor Admin
participant ":EventService" as EventService
participant ":EventType" as EventTypeObj

Admin -> EventService: manageEventType(eventTypeID, action, name, description)
alt Action = Create
    EventService -> EventTypeObj: createEventType(name, description)
    alt Valid Data
        EventTypeObj --> EventService: eventTypeCreated()
        EventService --> Admin: showConfirmation("Event type " + name + " created")
    else Invalid Data
        EventTypeObj --> EventService: error("Invalid data")
        EventService --> Admin: showError("Invalid event type details")
    end
else Action = Update
    EventService -> EventTypeObj: getEventType(eventTypeID)
    alt Event Type Exists
        EventTypeObj --> EventService: eventTypeData
        EventService -> EventTypeObj: updateEventType(eventTypeID, name, description)
        EventTypeObj --> EventService: eventTypeUpdated()
        EventService --> Admin: showConfirmation("Event type updated")
    else Event Type Not Found
        EventTypeObj --> EventService: error("Event type not found")
        EventService --> Admin: showError("Invalid event type ID")
    end
end

@enduml
```
## View Events
### Diagram
![image](https://github.com/user-attachments/assets/ee1ae570-cdcf-4782-8ba5-b204bc2c9106)
### Code

```plantuml
@startuml
actor User
participant ":EventService" as EventService
participant ":Event" as EventObj

User -> EventService: getEvents(status)
alt Status = Active
    EventService -> EventObj: fetchActiveEvents()
    EventObj --> EventService: eventList(title, type, date, location, photo, description)
    EventService --> User: displayEvents(eventList)
else Status = Past
    EventService -> EventObj: getPastEvents()
    EventObj --> EventService: pastEventList
    EventService --> User: displayEvents(pastEventList)
else Invalid Status
    EventService --> User: showError("Invalid status")
end

@enduml
```
## Filter Events
### Diagram
![image](https://github.com/user-attachments/assets/46409faf-0631-479a-b903-059f64e71b36)

### Code
```plantuml
@startuml
actor User
participant ":EventService" as EventService
participant ":Event" as EventObj

User -> EventService: filterEvents(eventType, location, dateRange)
EventService -> EventObj: fetchFilteredEvents(eventType, location, dateRange)
alt Events Found
    EventObj --> EventService: filteredEventList(title, type, date, location, photo, description)
    EventService --> User: displayEvents(filteredEventList)
else No Events Found
    EventObj --> EventService: error("No events match filters")
    EventService --> User: showError("No events found")
end

@enduml
```

## Interact Event
### Diagram

![image](https://github.com/user-attachments/assets/3d4e7cc9-a05e-49db-a334-09bf67408285)

### Code

```plantuml
@startuml
actor User
participant ":AuthenticationService" as AuthService
participant ":EventInteractionService" as InteractionService
participant ":EventInteraction" as InteractionObj

User -> InteractionService: interactEvent(eventID, action, value)
InteractionService -> AuthService: validateUser()
alt User Logged In
    AuthService --> InteractionService: userData(userID)
    alt Action = Mark Attendance
        InteractionService -> InteractionObj: markAttendance(eventID, userID, value=Attending/Not Attending)
        InteractionObj --> InteractionService: attendanceUpdated()
        InteractionService --> User: showConfirmation("Attendance updated")
    else Action = Add Emoji
        InteractionService -> InteractionObj: addEmojiReaction(eventID, userID, value=emoji)
        InteractionObj --> InteractionService: reactionUpdated()
        InteractionService --> User: showConfirmation("Reaction added")
    else Invalid Action
        InteractionService --> User: showError("Invalid action")
    end
else Not Logged In
    AuthService --> InteractionService: error("User not authenticated")
    InteractionService --> User: redirectToLogin()
end

@enduml
```
## Receive Event Notifications

### Diagram
![image](https://github.com/user-attachments/assets/358c493d-2a29-49ee-bd1d-69acdbb11793)

### Code
```plantuml
@startuml
participant System
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj

System -> NotificationService: sendEventReminder(eventID)
NotificationService -> UserObj: getAttendingUsers(eventID)
alt Users Found
    UserObj --> NotificationService: userList
    NotificationService -> NotificationObj: createNotification(userList, message="Event reminder", eventID)
    NotificationObj --> NotificationService: notificationCreated()
    NotificationService --> UserObj: deliverNotification(userID, message)
    UserObj --> NotificationService: notificationDelivered()
else No Users or Invalid Event
    UserObj --> NotificationService: error("No attendees or invalid event")
end

@enduml
```

## Send Event Announcements
### Diagram
![image](https://github.com/user-attachments/assets/f156393c-7dbf-4049-9cd2-465dbeac29cb)

### Code
```plantuml
@startuml
actor Admin
participant ":NotificationService" as NotificationService
participant ":Notification" as NotificationObj
participant ":User" as UserObj

Admin -> NotificationService: sendEventAnnouncement(eventID, message, userGroup)
alt Valid Input
    NotificationService -> UserObj: getUsersByGroup(userGroup)
    UserObj --> NotificationService: userList
    NotificationService -> NotificationObj: createNotification(message, userList, eventID)
    NotificationObj --> NotificationService: notificationCreated()
    NotificationService --> Admin: showConfirmation("Announcement sent")
else Invalid Input
    NotificationService --> Admin: showError("Invalid event ID or message")
end

@enduml
```

## Moderate Event Interactions
### Diagram
![Image](https://github.com/user-attachments/assets/b1239620-b851-4501-bac0-17153386e0b8)

**Code:** 

```plantuml
@startuml
actor Moderator
participant ":ModeratorService" as ModeratorService
participant ":EventInteractionService" as InteractionService
participant ":EventInteraction" as InteractionObj

Moderator -> ModeratorService: moderateEventInteraction(interactionID, action=approve/reject)
ModeratorService -> InteractionService: getInteraction(interactionID)
alt Valid Interaction
    InteractionService -> InteractionObj: getInteractionData()
    InteractionObj --> InteractionService: interactionData(userID, attendance_status, emoji_reaction)
    InteractionService -> InteractionObj: moderateInteraction(action)
    InteractionObj --> InteractionService: interactionUpdated()
    InteractionService --> Moderator: showConfirmation("Interaction " + action)
else Invalid Interaction
    InteractionService --> Moderator: showError("Invalid interaction ID")
end

@enduml
```