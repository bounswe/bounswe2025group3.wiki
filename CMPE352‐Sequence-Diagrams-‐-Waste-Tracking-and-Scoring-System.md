## Log Waste Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/1974c78f-76cd-4079-8261-f18328f19d4f)

### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant ":WasteCategory" as CategoryObj
participant "Database" as DB

title "Log Waste"

User -> System: logWaste(categoryID, quantity, unit, date, location?)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> WasteLogObj: logWaste(categoryID, quantity, unit)
    WasteLogObj -> DB: checkCategoryExists(categoryID)
    alt Category Exists
        DB --> WasteLogObj: categoryData(scorePerUnit, unit)
        alt Valid Input
            WasteLogObj -> CategoryObj: calculateScore(categoryID, quantity)
            CategoryObj --> WasteLogObj: score
            alt Bonus Applicable
                CategoryObj --> WasteLogObj: bonusScore (e.g., quantity > 10kg)
            else No Bonus
                CategoryObj --> WasteLogObj: noBonus
            end alt
            WasteLogObj --> WasteLogObj: generateLogID()
            WasteLogObj -> DB: storeWasteLog(logID, userID, categoryID, date, quantity, unit, location, score)
            alt Log Stored
                DB --> WasteLogObj: success
                WasteLogObj -> DB: updateUserScore(userID, score)
                DB --> WasteLogObj: success
                WasteLogObj --> System: logID
                System --> User: displayMessage("Waste logged successfully, Score: " + score)
            else Database Error
                DB --> WasteLogObj: error
                WasteLogObj --> System: 0
                System --> User: displayMessage("Failed to log waste due to database error")
            end alt
        else Invalid Input
            WasteLogObj --> System: 0
            System --> User: displayMessage("Invalid quantity or unit")
        end alt
    else Invalid Category
        DB --> WasteLogObj: categoryNotFound
        WasteLogObj --> System: 0
        System --> User: displayMessage("Invalid category ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to log waste")
end alt

@enduml
```

## View Waste Logs Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/86ca03c0-dd36-456d-8835-e7eba895108b)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant "Database" as DB

title "View Waste Logs"

User -> System: viewWasteLogs(filters)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> WasteLogObj: viewWasteLogs(userID, filters)
    WasteLogObj -> DB: fetchWasteLogs(userID, filters)
    alt Logs Found
        DB --> WasteLogObj: List<WasteLog>
        WasteLogObj --> System: List<WasteLog>
        System --> User: displayMessage("Waste logs displayed", List<WasteLog>)
    else No Logs Found
        DB --> WasteLogObj: emptyList
        WasteLogObj --> System: emptyList
        System --> User: displayMessage("No waste logs found")
    else Database Error
        DB --> WasteLogObj: error
        WasteLogObj --> System: null
        System --> User: displayMessage("Failed to fetch waste logs due to database error")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to view waste logs")
end alt

@enduml
```

## Request Custom Waste Category Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/d2fc5cb8-b289-4c7e-bb73-5fa7f9c77083)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteCategory" as CategoryObj
participant "Database" as DB

title "Request Custom Waste Category"

User -> System: requestCustomCategory(name, unit)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> CategoryObj: requestCustomCategory(name, unit)
    alt Valid Input
        CategoryObj --> CategoryObj: generateCategoryID()
        CategoryObj -> DB: storeCustomCategory(categoryID, name, unit, isCustom=true, isApproved=false)
        alt Category Stored
            DB --> CategoryObj: success
            CategoryObj --> System: categoryID
            System --> User: displayMessage("Custom category requested successfully")
        else Database Error
            DB --> CategoryObj: error
            CategoryObj --> System: 0
            System --> User: displayMessage("Failed to request category due to database error")
        end alt
    else Invalid Input
        CategoryObj --> System: 0
        System --> User: displayMessage("Invalid category name or unit")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to request a custom category")
end alt

@enduml
```

## Approve Custom Waste Category Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/d96a47b2-581a-4dbf-9e1c-ce4aee2e0858)
### Code
```plantuml
@startuml
actor Admin
participant ":System" as System
participant ":Admin" as AdminObj
participant ":WasteCategory" as CategoryObj
participant "Database" as DB

title "Approve Custom Waste Category"

Admin -> System: approveCustomCategory(categoryID, scorePerUnit)
System -> AdminObj: verifyAdmin()
alt Admin Authorized
    AdminObj --> System: adminID
    System -> CategoryObj: approveCustomCategory(categoryID)
    CategoryObj -> DB: checkCategoryExists(categoryID)
    alt Category Exists
        DB --> CategoryObj: categoryData(isCustom=true, isApproved=false)
        CategoryObj -> DB: updateCategory(categoryID, isApproved=true, scorePerUnit)
        alt Category Updated
            DB --> CategoryObj: success
            CategoryObj --> System: true
            System --> Admin: displayMessage("Custom category approved successfully")
        else Database Error
            DB --> CategoryObj: error
            CategoryObj --> System: false
            System --> Admin: displayMessage("Failed to approve category due to database error")
        end alt
    else Invalid Category
        DB --> CategoryObj: categoryNotFound
        CategoryObj --> System: false
        System --> Admin: displayMessage("Invalid category ID")
    end alt
else Admin Not Authorized
    AdminObj --> System: error
    System --> Admin: displayMessage("Unauthorized: Admin access required")
end alt

@enduml
```

## Upload Waste Photo Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/6977f0f8-068c-49c3-ac7b-9e2e4b1a27e0)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant "Database" as DB

title "Upload Waste Photo"

User -> System: uploadWastePhoto(logID, image)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> WasteLogObj: uploadWastePhoto(image)
    WasteLogObj -> DB: checkLogExists(logID, userID)
    alt Log Exists
        DB --> WasteLogObj: logExists
        alt Valid Image
            WasteLogObj -> DB: storePhoto(logID, image)
            alt Photo Stored
                DB --> WasteLogObj: photoURL
                WasteLogObj --> System: photoURL
                System --> User: displayMessage("Photo uploaded successfully")
            else Database Error
                DB --> WasteLogObj: error
                WasteLogObj --> System: null
                System --> User: displayMessage("Failed to upload photo due to database error")
            end alt
        else Invalid Image
            WasteLogObj --> System: null
            System --> User: displayMessage("Invalid image file")
        end alt
    else Invalid Log
        DB --> WasteLogObj: logNotFound
        WasteLogObj --> System: null
        System --> User: displayMessage("Invalid log ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to upload a photo")
end alt

@enduml
```

## View Waste Reduction Suggestions Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/59dccd58-93be-452f-bb7a-2c666ade5354)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteLog" as WasteLogObj
participant "Database" as DB

title "View Waste Reduction Suggestions"

User -> System: viewWasteReductionSuggestions(categoryID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> WasteLogObj: viewWasteReductionSuggestions(categoryID)
    WasteLogObj -> DB: checkCategoryExists(categoryID)
    alt Category Exists
        DB --> WasteLogObj: categoryExists
        WasteLogObj -> DB: fetchSuggestions(categoryID)
        alt Suggestions Found
            DB --> WasteLogObj: List<Suggestion>
            WasteLogObj --> System: List<Suggestion>
            System --> User: displayMessage("Waste reduction suggestions displayed", List<Suggestion>)
        else No Suggestions
            DB --> WasteLogObj: emptyList
            WasteLogObj --> System: emptyList
            System --> User: displayMessage("No suggestions available for this category")
        else Database Error
            DB --> WasteLogObj: error
            WasteLogObj --> System: null
            System --> User: displayMessage("Failed to fetch suggestions due to database error")
        end alt
    else Invalid Category
        DB --> WasteLogObj: categoryNotFound
        WasteLogObj --> System: null
        System --> User: displayMessage("Invalid category ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to view suggestions")
end alt

@enduml
```

## View Scoring System Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/b93d8c01-3aca-404a-8baa-a2ce4cc59910)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":WasteCategory" as CategoryObj
participant "Database" as DB

title "View Scoring System"

User -> System: viewScoringSystem()
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> CategoryObj: fetchScoringRules()
    CategoryObj -> DB: fetchCategoriesAndScores()
    alt Scoring Rules Found
        DB --> CategoryObj: List<CategoryScore>
        CategoryObj --> System: List<CategoryScore>
        System --> User: displayMessage("Scoring system displayed", List<CategoryScore>)
    else No Rules Found
        DB --> CategoryObj: emptyList
        CategoryObj --> System: emptyList
        System --> User: displayMessage("No scoring rules available")
    else Database Error
        DB --> CategoryObj: error
        CategoryObj --> System: null
        System --> User: displayMessage("Failed to fetch scoring rules due to database error")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to view scoring system")
end alt

@enduml
```