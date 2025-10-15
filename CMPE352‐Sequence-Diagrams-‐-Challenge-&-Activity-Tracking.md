## Join Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/48781ce3-5304-44bb-bff5-463db6dfcb98)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant ":Team" as TeamObj
participant "Database" as DB

title "Join Challenge"

User -> System: joinChallenge(challengeID, teamID?)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ChallengeObj: joinChallenge(challengeID)
    ChallengeObj -> DB: checkChallengeExists(challengeID)
    alt Challenge Exists
        DB --> ChallengeObj: challengeData(isTeamChallenge)
        alt Not Already Joined
            ChallengeObj -> DB: checkParticipant(userID, challengeID)
            DB --> ChallengeObj: notJoined
            alt Team Challenge
                ChallengeObj --> TeamObj: joinTeam(userID, teamID?)
                alt Existing Team
                    TeamObj -> DB: checkTeamExists(teamID)
                    DB --> TeamObj: teamExists
                    TeamObj -> DB: addTeamMember(userID, teamID)
                    DB --> TeamObj: success
                    TeamObj --> ChallengeObj: teamID
                else New Team
                    TeamObj -> DB: createTeam(userID)
                    DB --> TeamObj: teamID
                    TeamObj -> DB: addTeamMember(userID, teamID)
                    DB --> TeamObj: success
                    TeamObj --> ChallengeObj: teamID
                else Team Error
                    TeamObj --> ChallengeObj: error
                    ChallengeObj --> System: false
                    System --> User: displayMessage("Failed to join team")
                end alt
                ChallengeObj -> DB: addParticipant(challengeID, userID, teamID)
            else Individual Challenge
                ChallengeObj -> DB: addParticipant(challengeID, userID)
            end alt
            alt Participant Added
                DB --> ChallengeObj: success
                ChallengeObj --> System: true
                System --> User: displayMessage("Challenge joined successfully")
            else Database Error
                DB --> ChallengeObj: error
                ChallengeObj --> System: false
                System --> User: displayMessage("Failed to join challenge due to database error")
            end alt
        else Already Joined
            DB --> ChallengeObj: alreadyJoined
            ChallengeObj --> System: false
            System --> User: displayMessage("You are already in this challenge")
        end alt
    else Challenge Does Not Exist
        DB --> ChallengeObj: challengeNotFound
        ChallengeObj --> System: false
        System --> User: displayMessage("Invalid challenge ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to join a challenge")
end alt

@enduml
```

## Create Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/52482250-b5ac-461a-a540-91149748fa38)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant "Database" as DB

title "Create Challenge"

User -> System: createChallenge(parameters)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: creatorID
    System -> ChallengeObj: createChallenge(parameters)
    alt Valid Parameters
        ChallengeObj --> ChallengeObj: generateChallengeID()
        ChallengeObj -> DB: storeChallenge(challengeID, creatorID, parameters)
        alt Challenge Stored
            DB --> ChallengeObj: success
            ChallengeObj --> System: challengeID
            System --> User: displayMessage("Challenge created successfully")
        else Database Error
            DB --> ChallengeObj: error
            ChallengeObj --> System: 0
            System --> User: displayMessage("Failed to create challenge due to database error")
        end alt
    else Invalid Parameters
        ChallengeObj --> System: 0
        System --> User: displayMessage("Invalid challenge parameters")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to create a challenge")
end alt

@enduml
```

## Exit Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/3608d92f-a9d3-44a3-9b3a-f16833ecad9c)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant "Database" as DB

title "Exit Challenge"

User -> System: exitChallenge(challengeID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ChallengeObj: exitChallenge(challengeID)
    ChallengeObj -> DB: checkChallengeExists(challengeID)
    alt Challenge Exists
        DB --> ChallengeObj: challengeExists
        ChallengeObj -> DB: checkParticipant(userID, challengeID)
        alt User Is Participant
            DB --> ChallengeObj: isParticipant
            ChallengeObj -> DB: removeParticipant(userID, challengeID)
            alt Participant Removed
                DB --> ChallengeObj: success
                ChallengeObj --> System: true
                System --> User: displayMessage("Challenge exited successfully")
            else Database Error
                DB --> ChallengeObj: error
                ChallengeObj --> System: false
                System --> User: displayMessage("Failed to exit challenge due to database error")
            end alt
        else Not A Participant
            DB --> ChallengeObj: notParticipant
            ChallengeObj --> System: false
            System --> User: displayMessage("You are not in this challenge")
        end alt
    else Challenge Does Not Exist
        DB --> ChallengeObj: challengeNotFound
        ChallengeObj --> System: false
        System --> User: displayMessage("Invalid challenge ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to exit a challenge")
end alt

@enduml
```

## Track Challenge Progress Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/92e82e24-260d-47a5-87f8-8432e7790417)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant "Database" as DB

title "Track Challenge Progress"

User -> System: trackChallengeProgress(challengeID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ChallengeObj: trackChallengeProgress(challengeID)
    ChallengeObj -> DB: checkChallengeExists(challengeID)
    alt Challenge Exists
        DB --> ChallengeObj: challengeExists
        ChallengeObj -> DB: checkParticipant(userID, challengeID)
        alt User Is Participant
            DB --> ChallengeObj: isParticipant
            ChallengeObj -> DB: fetchProgress(userID, challengeID)
            alt Progress Found
                DB --> ChallengeObj: ChallengeProgress
                ChallengeObj --> System: ChallengeProgress
                System --> User: displayMessage("Challenge progress displayed", ChallengeProgress)
            else No Progress
                DB --> ChallengeObj: emptyProgress
                ChallengeObj --> System: emptyProgress
                System --> User: displayMessage("No progress available for this challenge")
            else Database Error
                DB --> ChallengeObj: error
                ChallengeObj --> System: null
                System --> User: displayMessage("Failed to fetch progress due to database error")
            end alt
        else Not A Participant
            DB --> ChallengeObj: notParticipant
            ChallengeObj --> System: null
            System --> User: displayMessage("You are not in this challenge")
        end alt
    else Challenge Does Not Exist
        DB --> ChallengeObj: challengeNotFound
        ChallengeObj --> System: null
        System --> User: displayMessage("Invalid challenge ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to track challenge progress")
end alt

@enduml
```

## Complete Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/0d8a3165-f799-43a9-abfb-3894e10b0a5e)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant "Database" as DB

title "Complete Challenge"

User -> System: completeChallenge(challengeID)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ChallengeObj: trackChallengeProgress(challengeID)
    ChallengeObj -> DB: checkChallengeExists(challengeID)
    alt Challenge Exists
        DB --> ChallengeObj: challengeExists
        ChallengeObj -> DB: checkParticipant(userID, challengeID)
        alt User Is Participant
            DB --> ChallengeObj: isParticipant
            ChallengeObj -> DB: fetchProgress(userID, challengeID)
            alt Challenge Completed
                DB --> ChallengeObj: ChallengeProgress(completed=true)
                ChallengeObj -> DB: markChallengeComplete(userID, challengeID)
                DB --> ChallengeObj: success
                ChallengeObj -> DB: storeAchievement(userID, challengeID)
                alt Achievement Stored
                    DB --> ChallengeObj: achievementID
                    ChallengeObj --> System: true
                    System --> User: displayMessage("Challenge completed! Achievement earned")
                else Database Error
                    DB --> ChallengeObj: error
                    ChallengeObj --> System: false
                    System --> User: displayMessage("Failed to store achievement due to database error")
                end alt
            else Challenge Not Completed
                DB --> ChallengeObj: ChallengeProgress(completed=false)
                ChallengeObj --> System: false
                System --> User: displayMessage("Challenge not yet completed")
            else Database Error
                DB --> ChallengeObj: error
                ChallengeObj --> System: false
                System --> User: displayMessage("Failed to check progress due to database error")
            end alt
        else Not A Participant
            DB --> ChallengeObj: notParticipant
            ChallengeObj --> System: false
            System --> User: displayMessage("You are not in this challenge")
        end alt
    else Challenge Does Not Exist
        DB --> ChallengeObj: challengeNotFound
        ChallengeObj --> System: false
        System --> User: displayMessage("Invalid challenge ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to complete a challenge")
end alt

@enduml
```

## Form/Join Team Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/802f874f-091f-4da4-932d-6999868c4d9c)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":Team" as TeamObj
participant "Database" as DB

title "Form/Join Team"

User -> System: joinTeam(challengeID, teamID?, teamName?)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> TeamObj: joinTeam(userID, challengeID, teamID?, teamName?)
    TeamObj -> DB: checkChallengeExists(challengeID)
    alt Team Challenge
        DB --> TeamObj: isTeamChallenge=true
        alt Join Existing Team
            TeamObj -> DB: checkTeamExists(teamID)
            alt Team Exists
                DB --> TeamObj: teamExists
                TeamObj -> DB: checkTeamMember(userID, teamID)
                alt Not Already Member
                    DB --> TeamObj: notMember
                    TeamObj -> DB: addTeamMember(userID, teamID)
                    alt Member Added
                        DB --> TeamObj: success
                        TeamObj --> System: true
                        System --> User: displayMessage("Team joined successfully")
                    else Database Error
                        DB --> TeamObj: error
                        TeamObj --> System: false
                        System --> User: displayMessage("Failed to join team due to database error")
                    end alt
                else Already Member
                    DB --> TeamObj: isMember
                    TeamObj --> System: false
                    System --> User: displayMessage("You are already in this team")
                end alt
            else Invalid Team
                DB --> TeamObj: teamNotFound
                TeamObj --> System: false
                System --> User: displayMessage("Invalid team ID")
            end alt
        else Form New Team
            TeamObj --> TeamObj: generateTeamID()
            TeamObj -> DB: createTeam(teamID, teamName, userID)
            alt Team Created
                DB --> TeamObj: success
                TeamObj -> DB: addTeamMember(userID, teamID)
                DB --> TeamObj: success
                TeamObj --> System: true
                System --> User: displayMessage("Team created and joined successfully")
            else Database Error
                DB --> TeamObj: error
                TeamObj --> System: false
                System --> User: displayMessage("Failed to create team due to database error")
            end alt
        end alt
    else Not Team Challenge
        DB --> TeamObj: isTeamChallenge=false
        TeamObj --> System: false
        System --> User: displayMessage("This is not a team challenge")
    else Challenge Does Not Exist
        DB --> TeamObj: challengeNotFound
        TeamObj --> System: false
        System --> User: displayMessage("Invalid challenge ID")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to join a team")
end alt

@enduml
```

## Track Sustainable Activity Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/cad986bf-e323-4a22-bdee-0e76c6869223)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":SustainableActivity" as ActivityObj
participant "Database" as DB

title "Track Sustainable Activity"

User -> System: trackActivity(type, duration)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ActivityObj: trackActivity(type, duration)
    alt Valid Input
        ActivityObj --> ActivityObj: generateActivityID()
        ActivityObj -> DB: storeActivity(activityID, userID, type, duration)
        alt Activity Stored
            DB --> ActivityObj: success
            ActivityObj --> System: activityID
            System --> User: displayMessage("Activity tracked successfully")
        else Database Error
            DB --> ActivityObj: error
            ActivityObj --> System: 0
            System --> User: displayMessage("Failed to track activity due to database error")
        end alt
    else Invalid Input
        ActivityObj --> System: 0
        System --> User: displayMessage("Invalid activity type or duration")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to track an activity")
end alt

@enduml
```

## Connect with Health APIs Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/26098ab1-e167-4200-8692-ffe807949a09)
### Code
```plantuml
@startuml
actor User
participant ":System" as System
participant ":User" as UserObj
participant ":SustainableActivity" as ActivityObj
participant "HealthAPI" as API
participant "Database" as DB

title "Connect with Health APIs"

User -> System: connectHealthAPI(apiToken)
System -> UserObj: getUserID()
alt User Authenticated
    UserObj --> System: userID
    System -> ActivityObj: connectHealthAPI(apiToken)
    alt Valid Token
        ActivityObj -> API: authenticate(apiToken)
        alt Authentication Success
            API --> ActivityObj: success
            ActivityObj -> DB: storeAPICredentials(userID, apiToken)
            alt Credentials Stored
                DB --> ActivityObj: success
                ActivityObj --> System: true
                System --> User: displayMessage("Health API connected successfully")
            else Database Error
                DB --> ActivityObj: error
                ActivityObj --> System: false
                System --> User: displayMessage("Failed to store API credentials due to database error")
            end alt
        else Authentication Failure
            API --> ActivityObj: error
            ActivityObj --> System: false
            System --> User: displayMessage("Invalid API token")
        end alt
    else Invalid Token
        ActivityObj --> System: false
        System --> User: displayMessage("Invalid API token")
    end alt
else User Not Authenticated
    UserObj --> System: error
    System --> User: displayMessage("Please log in to connect with health API")
end alt

@enduml
```

## Manage Group Challenges Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/423161db-64bd-4b92-be5a-a3ea3cca1004)
### Code
```plantuml
@startuml
actor Admin
participant ":System" as System
participant ":Admin" as AdminObj
participant ":Challenge" as ChallengeObj
participant "Database" as DB

title "Manage Group Challenges"

Admin -> System: manageGroupChallenges(challengeID, action)
System -> AdminObj: verifyAdmin()
alt Admin Authorized
    AdminObj --> System: adminID
    System -> ChallengeObj: manageGroupChallenges(challengeID, action)
    ChallengeObj -> DB: checkChallengeExists(challengeID)
    alt Challenge Exists
        DB --> ChallengeObj: challengeExists
        alt Valid Action
            ChallengeObj -> DB: updateChallenge(challengeID, action)
            alt Action Successful
                DB --> ChallengeObj: success
                ChallengeObj --> System: true
                System --> Admin: displayMessage("Challenge managed successfully")
            else Database Error
                DB --> ChallengeObj: error
                ChallengeObj --> System: false
                System --> Admin: displayMessage("Failed to manage challenge due to database error")
            end alt
        else Invalid Action
            ChallengeObj --> System: false
            System --> Admin: displayMessage("Invalid action")
        end alt
    else Challenge Does Not Exist
        DB --> ChallengeObj: challengeNotFound
        ChallengeObj --> System: false
        System --> Admin: displayMessage("Invalid challenge ID")
    end alt
else Admin Not Authorized
    AdminObj --> System: error
    System --> Admin: displayMessage("Unauthorized: Admin access required")
end alt

@enduml
```

## Award Challenge Points Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/45ba4e9b-babd-413e-a235-3731274dc6ee)
### Code
```plantuml
@startuml
actor Admin
participant ":System" as System
participant ":Admin" as AdminObj
participant ":User" as UserObj
participant "Database" as DB

title "Award Challenge Points"

Admin -> System: awardChallengePoints(userID, points)
System -> AdminObj: verifyAdmin()
alt Admin Authorized
    AdminObj --> System: adminID
    System -> AdminObj: awardChallengePoints(userID, points)
    AdminObj -> UserObj: updatePoints(userID, points)
    UserObj -> DB: checkUserExists(userID)
    alt User Exists
        DB --> UserObj: userExists
        UserObj -> DB: storePoints(userID, points)
        alt Points Stored
            DB --> UserObj: success
            UserObj --> AdminObj: true
            AdminObj --> System: true
            System --> Admin: displayMessage("Points awarded successfully")
        else Database Error
            DB --> UserObj: error
            UserObj --> AdminObj: false
            AdminObj --> System: false
            System --> Admin: displayMessage("Failed to award points due to database error")
        end alt
    else User Does Not Exist
        DB --> UserObj: userNotFound
        UserObj --> AdminObj: false
        AdminObj --> System: false
        System --> Admin: displayMessage("Invalid user ID")
    end alt
else Admin Not Authorized
    AdminObj --> System: error
    System --> Admin: displayMessage("Unauthorized: Admin access required")
end alt

@enduml
```