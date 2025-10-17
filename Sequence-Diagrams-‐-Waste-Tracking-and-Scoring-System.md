## Log Waste Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/79b4d210-b893-40cd-b3a8-f252ca89b274)

### Code
```plantuml
@startuml
actor User
participant ":WasteService" as WasteService
participant ":AchievementService" as AchievementService
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant ":WasteCategory" as CategoryObj

User -> WasteService: logWaste(userID, categoryID, quantity, unit, date, location?, eventID?)
WasteService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> WasteService: userData
    WasteService -> CategoryObj: getCategory(categoryID)
    alt Category Exists
        CategoryObj --> WasteService: categoryData(scorePerUnit, unit)
        alt Valid Input
            WasteService -> WasteLogObj: createWasteLog(userID, categoryID, quantity, unit, date, location?, eventID?)
            WasteLogObj --> WasteService: logCreated(logID)
            WasteService -> AchievementService: calculateScore(categoryID, quantity)
            AchievementService --> WasteService: score
            AchievementService -> UserObj: updateScore(userID, score)
            UserObj --> AchievementService: scoreUpdated()
            WasteService --> User: showConfirmation("Waste logged successfully, Score: " + score)
        else Invalid Input
            WasteService --> User: showError("Invalid quantity or unit")
        end
    else Category Not Found
        CategoryObj --> WasteService: error("Category not found")
        WasteService --> User: showError("Invalid category ID")
    end
else User Not Authenticated
    UserObj --> WasteService: error("User not found")
    WasteService --> User: showError("Please log in to log waste")
end

@enduml
```

## View Waste Logs Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/d7e810af-27be-4d78-9ffe-54c685f9a0fb)
### Code
```plantuml
@startuml
actor User
participant ":WasteService" as WasteService
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj

User -> WasteService: viewWasteLogs(userID, filters, eventID?)
WasteService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> WasteService: userData
    WasteService -> WasteLogObj: getWasteLogs(userID, filters, eventID?)
    alt Logs Found
        WasteLogObj --> WasteService: logList(categoryID, quantity, date, eventID?)
        WasteService --> User: displayWasteLogs(logList)
    else No Logs Found
        WasteLogObj --> WasteService: emptyList
        WasteService --> User: showMessage("No waste logs found")
    end
else User Not Authenticated
    UserObj --> WasteService: error("User not found")
    WasteService --> User: showError("Please log in to view waste logs")
end

@enduml
```

## Request Custom Waste Category Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/011f5d45-1c64-4e75-91cb-69c678f9e75c)
### Code
```plantuml
@startuml
actor User
participant ":WasteService" as WasteService
participant ":User" as UserObj
participant ":WasteCategory" as CategoryObj

User -> WasteService: requestCustomCategory(userID, name, unit)
WasteService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> WasteService: userData
    alt Valid Input
        WasteService -> CategoryObj: createCustomCategory(name, unit, isCustom=true, isApproved=false)
        CategoryObj --> WasteService: categoryCreated(categoryID)
        WasteService --> User: showConfirmation("Custom category requested successfully")
    else Invalid Input
        WasteService --> User: showError("Invalid category name or unit")
    end
else User Not Authenticated
    UserObj --> WasteService: error("User not found")
    WasteService --> User: showError("Please log in to request a custom category")
end

@enduml
```

## Approve Custom Waste Category Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/a26e3697-1515-46ba-b88f-ce167f524fee)
### Code
```plantuml
@startuml
actor Admin
participant ":WasteService" as WasteService
participant ":Admin" as AdminObj
participant ":WasteCategory" as CategoryObj

Admin -> WasteService: approveCustomCategory(adminID, categoryID, scorePerUnit)
WasteService -> AdminObj: verifyAdmin(adminID)
alt Admin Authorized
    AdminObj --> WasteService: adminData
    WasteService -> CategoryObj: getCategory(categoryID)
    alt Category Exists
        CategoryObj --> WasteService: categoryData(isCustom=true, isApproved=false)
        WasteService -> CategoryObj: updateCategory(categoryID, isApproved=true, scorePerUnit)
        CategoryObj --> WasteService: categoryUpdated()
        WasteService --> Admin: showConfirmation("Custom category approved successfully")
    else Category Not Found
        CategoryObj --> WasteService: error("Category not found")
        WasteService --> Admin: showError("Invalid category ID")
    end
else Unauthorized
    AdminObj --> WasteService: error("Admin not authorized")
    WasteService --> Admin: showError("Admin access required")
end

@enduml
```

## Upload Waste Photo (Optional) Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/7bd76085-30ff-4890-8934-fc7232f703c7)
### Code
```plantuml
@startuml
actor User
participant ":WasteService" as WasteService
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant ":Media" as MediaObj

User -> WasteService: uploadWastePhoto(userID, logID, image)
WasteService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> WasteService: userData
    WasteService -> WasteLogObj: getWasteLog(logID, userID)
    alt Log Exists
        WasteLogObj --> WasteService: logData
        alt Valid Image
            WasteService -> MediaObj: storePhoto(logID, image)
            MediaObj --> WasteService: photoStored(photoURL)
            WasteService --> User: showConfirmation("Photo uploaded successfully")
        else Invalid Image
            WasteService --> User: showError("Invalid image file")
        end
    else Log Not Found
        WasteLogObj --> WasteService: error("Log not found")
        WasteService --> User: showError("Invalid log ID")
    end
else User Not Authenticated
    UserObj --> WasteService: error("User not found")
    WasteService --> User: showError("Please log in to upload a photo")
end

@enduml
```

## View Waste Reduction Suggestions Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/f3593aaf-fcf3-47e3-8a05-7b9e4bde36c2)
### Code
```plantuml
@startuml
actor User
participant ":RecommendationService" as RecService
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj

User -> RecService: getWasteReductionSuggestions(userID, categoryID, eventID?)
RecService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> RecService: userData
    RecService -> WasteLogObj: getSuggestions(categoryID, eventID?)
    alt Suggestions Found
        WasteLogObj --> RecService: suggestionList
        RecService --> User: displaySuggestions(suggestionList)
    else No Suggestions
        WasteLogObj --> RecService: emptyList
        RecService --> User: showMessage("No suggestions available")
    end
else User Not Authenticated
    UserObj --> RecService: error("User not found")
    RecService --> User: showError("Please log in to view suggestions")
end

@enduml
```

## View Scoring System Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/32a199d2-f04f-4e77-a383-e17c55b46e7b)
### Code
```plantuml
@startuml
actor User
participant ":WasteService" as WasteService
participant ":User" as UserObj
participant ":WasteCategory" as CategoryObj

User -> WasteService: viewScoringSystem(userID)
WasteService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> WasteService: userData
    WasteService -> CategoryObj: getScoringRules()
    alt Rules Found
        CategoryObj --> WasteService: ruleList(categoryID, scorePerUnit)
        WasteService --> User: displayScoringRules(ruleList)
    else No Rules Found
        CategoryObj --> WasteService: emptyList
        WasteService --> User: showMessage("No scoring rules available")
    end
else User Not Authenticated
    UserObj --> WasteService: error("User not found")
    WasteService --> User: showError("Please log in to view scoring system")
end

@enduml
```