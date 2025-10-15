## Set Waste Reduction Goal Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/ff2dacba-f418-47c4-b300-5cc9f12f61f5)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant "Database" as DB

title "Set Waste Reduction Goal"

User -> System: setGoal(categoryID, target, timeframe)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: setGoal(categoryID, target, timeframe)
    GoalObj -> DB: checkCategoryExists(categoryID)
    alt Category Exists
        DB --> GoalObj: categoryExists
        alt Valid Input
            GoalObj --> GoalObj: generateGoalID()
            GoalObj -> DB: storeGoal(goalID, userID, categoryID, target, timeframe, type="custom")
            alt Goal Stored
                DB --> GoalObj: success
                GoalObj --> System: goalID
                System --> User: displayMessage("Goal set successfully")
            else Database Error
                DB --> GoalObj: error
                GoalObj --> System: 0
                System --> User: displayMessage("Failed to set goal due to database error")
            end alt
        else Invalid Input
            GoalObj --> System: 0
            System --> User: displayMessage("Invalid category, target, or timeframe")
        end alt
    else Invalid Category
        DB --> GoalObj: categoryNotFound
        GoalObj --> System: 0
        System --> User: displayMessage("Invalid category ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to set a goal")
end alt

@enduml
```

## Select Predefined Goal Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/48a7c5b8-cfdc-40f0-ad70-29df06abc7a9)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant "Database" as DB

title "Select Predefined Goal"

User -> System: selectPredefinedGoal(predefinedGoalID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: selectPredefinedGoal(predefinedGoalID)
    GoalObj -> DB: checkPredefinedGoalExists(predefinedGoalID)
    alt Predefined Goal Exists
        DB --> GoalObj: goalData(categoryID, target, timeframe)
        GoalObj --> GoalObj: generateGoalID()
        GoalObj -> DB: storeGoal(goalID, userID, categoryID, target, timeframe, type="predefined")
        alt Goal Stored
            DB --> GoalObj: success
            GoalObj --> System: goalID
            System --> User: displayMessage("Predefined goal selected successfully")
        else Database Error
            DB --> GoalObj: error
            GoalObj --> System: 0
            System --> User: displayMessage("Failed to select goal due to database error")
        end alt
    else Invalid Predefined Goal
        DB --> GoalObj: goalNotFound
        GoalObj --> System: 0
        System --> User: displayMessage("Invalid predefined goal ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to select a goal")
end alt

@enduml
```

## Create Custom Goal Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/ff166c64-b189-4bbe-9eda-c82f55bdf002)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant "Database" as DB

title "Create Custom Goal"

User -> System: createCustomGoal(parameters)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: createCustomGoal(parameters)
    alt Valid Parameters
        GoalObj -> DB: checkCategoryExists(parameters.categoryID)
        alt Category Exists
            DB --> GoalObj: categoryExists
            GoalObj --> GoalObj: generateGoalID()
            GoalObj -> DB: storeGoal(goalID, userID, parameters, type="custom")
            alt Goal Stored
                DB --> GoalObj: success
                GoalObj --> System: goalID
                System --> User: displayMessage("Custom goal created successfully")
            else Database Error
                DB --> GoalObj: error
                GoalObj --> System: 0
                System --> User: displayMessage("Failed to create goal due to database error")
            end alt
        else Invalid Category
            DB --> GoalObj: categoryNotFound
            GoalObj --> System: 0
            System --> User: displayMessage("Invalid category ID")
        end alt
    else Invalid Parameters
        GoalObj --> System: 0
        System --> User: displayMessage("Invalid goal parameters")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to create a custom goal")
end alt

@enduml
```

## Edit Goal Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/889a6d0b-46b8-467b-9df9-56d6871b8bc2)

### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant "Database" as DB

title "Edit Goal"

User -> System: editGoal(goalID, parameters)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: editGoal(goalID, parameters)
    GoalObj -> DB: checkGoalExists(goalID, userID)
    alt Goal Exists
        DB --> GoalObj: goalExists
        alt Valid Parameters
            GoalObj -> DB: checkCategoryExists(parameters.categoryID)
            alt Category Exists
                DB --> GoalObj: categoryExists
                GoalObj -> DB: updateGoal(goalID, parameters)
                alt Goal Updated
                    DB --> GoalObj: success
                    GoalObj --> System: true
                    System --> User: displayMessage("Goal updated successfully")
                else Database Error
                    DB --> GoalObj: error
                    GoalObj --> System: false
                    System --> User: displayMessage("Failed to update goal due to database error")
                end alt
            else Invalid Category
                DB --> GoalObj: categoryNotFound
                GoalObj --> System: false
                System --> User: displayMessage("Invalid category ID")
            end alt
        else Invalid Parameters
            GoalObj --> System: false
            System --> User: displayMessage("Invalid goal parameters")
        end alt
    else Invalid Goal
        DB --> GoalObj: goalNotFound
        GoalObj --> System: false
        System --> User: displayMessage("Invalid goal ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to edit a goal")
end alt

@enduml
```

## Track Goal Progress Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/db3ca318-e89e-4cde-be03-083138a7b617)

### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant ":WasteLog" as WasteLogObj
participant "Database" as DB
participant ":Notification" as NotificationObj

title "Track Goal Progress"

User -> System: trackProgress(goalID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: trackProgress(goalID)
    GoalObj -> DB: checkGoalExists(goalID, userID)
    alt Goal Exists
        DB --> GoalObj: goalData(categoryID, target, timeframe)
        GoalObj -> WasteLogObj: fetchWasteLogs(userID, categoryID, timeframe)
        alt Logs Found
            WasteLogObj -> DB: fetchWasteLogs(userID, categoryID, timeframe)
            DB --> WasteLogObj: List<WasteLog>
            WasteLogObj --> GoalObj: totalReduced
            GoalObj --> GoalObj: calculateProgress(totalReduced, target)
            GoalObj -> DB: updateProgress(goalID, progress, isComplete)
            alt Progress Updated
                DB --> GoalObj: success
                alt Goal Lagging
                    GoalObj -> NotificationObj: sendGoalReminders(goalID)
                    NotificationObj --> GoalObj: success
                end alt
                GoalObj --> System: GoalProgress
                System --> User: displayMessage("Goal progress displayed", GoalProgress)
            else Database Error
                DB --> GoalObj: error
                GoalObj --> System: null
                System --> User: displayMessage("Failed to track progress due to database error")
            end alt
        else No Logs Found
            WasteLogObj --> GoalObj: emptyList
            GoalObj --> System: GoalProgress(progress=0)
            System --> User: displayMessage("No waste logs found for this goal")
        end alt
    else Invalid Goal
        DB --> GoalObj: goalNotFound
        GoalObj --> System: null
        System --> User: displayMessage("Invalid goal ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to track goal progress")
end alt

@enduml
```

## Compare Progress Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/dbb4115e-55b5-4109-a9f0-d2692e49fc6c)

### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Goal" as GoalObj
participant "Database" as DB

title "Compare Progress"

User -> System: compareProgress(goalID, timespan)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> GoalObj: compareProgress(goalID, timespan)
    GoalObj -> DB: checkGoalExists(goalID, userID)
    alt Goal Exists
        DB --> GoalObj: goalData(categoryID, timeframe)
        GoalObj -> DB: fetchHistoricalProgress(userID, categoryID, timespan)
        alt Historical Data Found
            DB --> GoalObj: List<ProgressData>
            GoalObj --> GoalObj: generateComparison(currentProgress, historicalData)
            GoalObj --> System: ProgressComparison
            System --> User: displayMessage("Progress comparison displayed", ProgressComparison)
        else No Historical Data
            DB --> GoalObj: emptyList
            GoalObj --> System: ProgressComparison(currentOnly)
            System --> User: displayMessage("No historical data available for comparison")
        else Database Error
            DB --> GoalObj: error
            GoalObj --> System: null
            System --> User: displayMessage("Failed to compare progress due to database error")
        end alt
    else Invalid Goal
        DB --> GoalObj: goalNotFound
        GoalObj --> System: null
        System --> User: displayMessage("Invalid goal ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to compare progress")
end alt

@enduml
```

## Collaborative Goal Rewards Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/69ee30d4-3547-4bed-bf0b-58e69837a328)

### Code
```plantuml
@startuml
actor System
participant ":System" as SystemObj
participant ":Goal" as GoalObj
participant ":Team" as TeamObj
participant "Database" as DB

title "Collaborative Goal Rewards"

System -> SystemObj: checkTeamGoals()
SystemObj -> DB: fetchTeamGoals()
alt Team Goals Found
    DB --> SystemObj: List<TeamGoal>
    loop for each teamGoal
        SystemObj -> GoalObj: trackProgress(teamGoal.goalID)
        GoalObj -> DB: fetchTeamProgress(teamGoal.teamID, teamGoal.goalID)
        alt Progress Complete
            DB --> GoalObj: progress=100%
            GoalObj --> TeamObj: awardTeamReward(teamID, goalID)
            TeamObj -> DB: storeReward(teamID, rewardID)
            alt Reward Stored
                DB --> TeamObj: success
                TeamObj --> GoalObj: true
                GoalObj --> SystemObj: true
            else Database Error
                DB --> TeamObj: error
                TeamObj --> GoalObj: false
                GoalObj --> SystemObj: false
            end alt
        else Progress Incomplete
            DB --> GoalObj: progress
            GoalObj --> SystemObj: false
        end alt
    end
else No Team Goals
    DB --> SystemObj: emptyList
    SystemObj -> SystemObj: skipRewardCheck()
end alt

@enduml
```
