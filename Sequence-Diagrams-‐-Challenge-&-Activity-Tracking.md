## Join Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/dc92e483-04b4-407e-a3b1-94c012ee341f)
### Code
```plantuml
@startuml
actor User
participant ":ChallengeService" as ChallengeService
participant ":TeamService" as TeamService
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj
participant ":Team" as TeamObj

User -> ChallengeService: joinChallenge(userID, challengeID, teamID?, eventID?)
ChallengeService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ChallengeService: userData
    ChallengeService -> ChallengeObj: getChallenge(challengeID)
    alt Challenge Exists
        ChallengeObj --> ChallengeService: challengeData(isTeamChallenge, eventID)
        alt Not Already Joined
            ChallengeService -> ChallengeObj: checkParticipant(userID, challengeID)
            ChallengeObj --> ChallengeService: notJoined
            alt Team Challenge
                ChallengeService -> TeamService: joinTeam(userID, teamID?, challengeID)
                alt Existing Team
                    TeamService -> TeamObj: getTeam(teamID)
                    TeamObj --> TeamService: teamData
                    TeamService -> TeamObj: addTeamMember(userID, teamID)
                    TeamObj --> TeamService: memberAdded()
                else New Team
                    TeamService -> TeamObj: createTeam(userID, challengeID)
                    TeamObj --> TeamService: teamCreated(teamID)
                end
                TeamService --> ChallengeService: teamID
                ChallengeService -> ChallengeObj: addParticipant(userID, challengeID, teamID)
            else Individual Challenge
                ChallengeService -> ChallengeObj: addParticipant(userID, challengeID)
            end
            ChallengeObj --> ChallengeService: participantAdded()
            ChallengeService --> User: showConfirmation("Challenge joined successfully")
        else Already Joined
            ChallengeObj --> ChallengeService: error("Already joined")
            ChallengeService --> User: showError("You are already in this challenge")
        end
    else Challenge Not Found
        ChallengeObj --> ChallengeService: error("Challenge not found")
        ChallengeService --> User: showError("Invalid challenge ID")
    end
else User Not Authenticated
    UserObj --> ChallengeService: error("User not found")
    ChallengeService --> User: showError("Please log in to join a challenge")
end

@enduml
```

## Create Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/faf8313d-7966-4434-8b75-4414d5767b02)
### Code
```plantuml
@startuml
actor User
participant ":ChallengeService" as ChallengeService
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj

User -> ChallengeService: createChallenge(userID, name, description, startDate, endDate, eventID?)
ChallengeService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ChallengeService: userData
    alt Valid Parameters
        ChallengeService -> ChallengeObj: createChallenge(name, description, startDate, endDate, userID, eventID?)
        ChallengeObj --> ChallengeService: challengeCreated(challengeID)
        ChallengeService --> User: showConfirmation("Challenge created successfully")
    else Invalid Parameters
        ChallengeService --> User: showError("Invalid challenge parameters")
    end
else User Not Authenticated
    UserObj --> ChallengeService: error("User not found")
    ChallengeService --> User: showError("Please log in to create a challenge")
end

@enduml
```

## Exit Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/5c9dc1f1-d59a-4ae9-83df-d1f6fee0b5f5)
### Code
```plantuml
@startuml
actor User
participant ":ChallengeService" as ChallengeService
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj

User -> ChallengeService: exitChallenge(userID, challengeID)
ChallengeService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ChallengeService: userData
    ChallengeService -> ChallengeObj: getChallenge(challengeID)
    alt Challenge Exists
        ChallengeObj --> ChallengeService: challengeData
        ChallengeService -> ChallengeObj: checkParticipant(userID, challengeID)
        alt User Is Participant
            ChallengeObj --> ChallengeService: isParticipant
            ChallengeService -> ChallengeObj: removeParticipant(userID, challengeID)
            ChallengeObj --> ChallengeService: participantRemoved()
            ChallengeService --> User: showConfirmation("Challenge exited successfully")
        else Not A Participant
            ChallengeObj --> ChallengeService: error("Not a participant")
            ChallengeService --> User: showError("You are not in this challenge")
        end
    else Challenge Not Found
        ChallengeObj --> ChallengeService: error("Challenge not found")
        ChallengeService --> User: showError("Invalid challenge ID")
    end
else User Not Authenticated
    UserObj --> ChallengeService: error("User not found")
    ChallengeService --> User: showError("Please log in to exit a challenge")
end

@enduml
```

## Track Challenge Progress Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/c03c4375-fd1e-44b1-8764-ff7d8cbb2c57)
### Code
```plantuml
@startuml
actor User
participant ":ChallengeService" as ChallengeService
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj

User -> ChallengeService: trackProgress(userID, challengeID)
ChallengeService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ChallengeService: userData
    ChallengeService -> ChallengeObj: getChallenge(challengeID)
    alt Challenge Exists
        ChallengeObj --> ChallengeService: challengeData(eventID?)
        ChallengeService -> ChallengeObj: getProgress(userID, challengeID)
        alt Progress Found
            ChallengeObj --> ChallengeService: progressData
            ChallengeService --> User: displayProgress(progressData)
        else No Progress
            ChallengeObj --> ChallengeService: emptyProgress
            ChallengeService --> User: showMessage("No progress available")
        end
    else Challenge Not Found
        ChallengeObj --> ChallengeService: error("Challenge not found")
        ChallengeService --> User: showError("Invalid challenge ID")
    end
else User Not Authenticated
    UserObj --> ChallengeService: error("User not found")
    ChallengeService --> User: showError("Please log in to track progress")
end

@enduml
```

## Complete Challenge Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/59fc3aca-eb35-456a-8dd3-b88c9619ec67)
### Code
```plantuml
@startuml
actor User
participant ":ChallengeService" as ChallengeService
participant ":AchievementService" as AchievementService
participant ":User" as UserObj
participant ":Challenge" as ChallengeObj

User -> ChallengeService: completeChallenge(userID, challengeID)
ChallengeService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ChallengeService: userData
    ChallengeService -> ChallengeObj: getChallenge(challengeID)
    alt Challenge Exists
        ChallengeObj --> ChallengeService: challengeData
        ChallengeService -> ChallengeObj: checkProgress(userID, challengeID)
        alt Challenge Completed
            ChallengeObj --> ChallengeService: progressData(completed=true)
            ChallengeService -> ChallengeObj: markComplete(userID, challengeID)
            ChallengeObj --> ChallengeService: status(Completed)
            ChallengeService -> AchievementService: earn(userID, points, challengeID)
            AchievementService -> UserObj: updateScore(points)
            UserObj --> AchievementService: newTotalScore
            AchievementService --> ChallengeService: achievementData
            ChallengeService --> User: showConfirmation("Challenge completed! Points awarded")
        else Not Completed
            ChallengeObj --> ChallengeService: progressData(completed=false)
            ChallengeService --> User: showMessage("Challenge not yet completed")
        end
    else Challenge Not Found
        ChallengeObj --> ChallengeService: null
        ChallengeService --> User: showError("Invalid challenge ID")
    end
else User Not Authenticated
    UserObj --> ChallengeService: null
    ChallengeService --> User: showError("Please log in to complete a challenge")
end
@enduml
```

## Form/Join Team Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/fe83f89f-caed-4046-8053-d6723861eb2b)
### Code
```plantuml
@startuml
actor User
participant ":TeamService" as TeamService
participant ":User" as UserObj
participant ":Team" as TeamObj
participant ":Challenge" as ChallengeObj

User -> TeamService: joinTeam(userID, challengeID, teamID?, teamName?)
TeamService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> TeamService: userData
    TeamService -> ChallengeObj: getChallenge(challengeID)
    alt Team Challenge
        ChallengeObj --> TeamService: challengeData(isTeamChallenge=true)
        alt Join Existing Team
            TeamService -> TeamObj: getTeam(teamID)
            alt Team Exists
                TeamObj --> TeamService: teamData
                TeamService -> TeamObj: addTeamMember(userID, teamID)
                TeamObj --> TeamService: memberAdded()
                TeamService --> User: showConfirmation("Team joined successfully")
            else Team Not Found
                TeamObj --> TeamService: error("Team not found")
                TeamService --> User: showError("Invalid team ID")
            end
        else Form New Team
            TeamService -> TeamObj: createTeam(userID, teamName, challengeID)
            TeamObj --> TeamService: teamCreated(teamID)
            TeamService --> User: showConfirmation("Team created and joined successfully")
        end
    else Not Team Challenge
        ChallengeObj --> TeamService: challengeData(isTeamChallenge=false)
        TeamService --> User: showError("This is not a team challenge")
    end
else User Not Authenticated
    UserObj --> TeamService: error("User not found")
    TeamService --> User: showError("Please log in to join a team")
end

@enduml
```

## Track Sustainable Activity Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/c4db5eea-7523-47fb-b412-11b455d98076)
### Code
```plantuml
@startuml
actor User
participant ":ActivityService" as ActivityService
participant ":User" as UserObj
participant ":SustainableActivity" as ActivityObj

User -> ActivityService: trackActivity(userID, type, duration, eventID?)
ActivityService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> ActivityService: userData
    alt Valid Input
        ActivityService -> ActivityObj: createActivity(userID, type, duration, eventID?)
        ActivityObj --> ActivityService: activityCreated(activityID)
        ActivityService --> User: showConfirmation("Activity tracked successfully")
    else Invalid Input
        ActivityService --> User: showError("Invalid activity type or duration")
    end
else User Not Authenticated
    UserObj --> ActivityService: error("User not found")
    ActivityService --> User: showError("Please log in to track an activity")
end

@enduml
```

## Manage Group Challenges Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/e5668a4c-a78c-49bd-849d-b2385568ff84)
### Code
```plantuml
@startuml
actor Admin
participant ":ChallengeService" as ChallengeService
participant ":Admin" as AdminObj
participant ":Challenge" as ChallengeObj

Admin -> ChallengeService: manageChallenge(adminID, challengeID, action, name?, startDate?, endDate?)
ChallengeService -> AdminObj: verifyAdmin(adminID)
alt Admin Authorized
    AdminObj --> ChallengeService: adminData
    ChallengeService -> ChallengeObj: getChallenge(challengeID)
    alt Challenge Exists
        ChallengeObj --> ChallengeService: challengeData
        alt Action = Create
            ChallengeService -> ChallengeObj: createChallenge(name, startDate, endDate)
            ChallengeObj --> ChallengeService: challengeCreated()
            ChallengeService --> Admin: showConfirmation("Challenge created")
        else Action = Update
            ChallengeService -> ChallengeObj: updateChallenge(challengeID, name, startDate, endDate)
            ChallengeObj --> ChallengeService: challengeUpdated()
            ChallengeService --> Admin: showConfirmation("Challenge updated")
        else Action = Delete
            ChallengeService -> ChallengeObj: deleteChallenge(challengeID)
            ChallengeObj --> ChallengeService: challengeDeleted()
            ChallengeService --> Admin: showConfirmation("Challenge deleted")
        else Invalid Action
            ChallengeService --> Admin: showError("Invalid action")
        end
    else Challenge Not Found
        ChallengeObj --> ChallengeService: error("Challenge not found")
        ChallengeService --> Admin: showError("Invalid challenge ID")
    end
else Unauthorized
    AdminObj --> ChallengeService: error("Admin not authorized")
    ChallengeService --> Admin: showError("Admin access required")
end

@enduml
```

## Award Challenge Points Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/5a63e6fd-00a1-4eb9-a157-2e71c0c1197c)
### Code
```plantuml
@startuml
actor Admin
participant ":AchievementService" as AchievementService
participant ":Admin" as AdminObj
participant ":User" as UserObj

Admin -> AchievementService: awardPoints(adminID, userID, points, challengeID)
AchievementService -> AdminObj: verifyAdmin(adminID)
alt Admin Authorized
    AdminObj --> AchievementService: adminData
    AchievementService -> UserObj: getUser(userID)
    alt User Exists
        UserObj --> AchievementService: userData
        AchievementService -> UserObj: updateScore(userID, points)
        UserObj --> AchievementService: scoreUpdated()
        AchievementService --> Admin: showConfirmation("Points awarded successfully")
    else User Not Found
        UserObj --> AchievementService: error("User not found")
        AchievementService --> Admin: showError("Invalid user ID")
    end
else Unauthorized
    AdminObj --> AchievementService: error("Admin not authorized")
    AchievementService --> Admin: showError("Admin access required")
end

@enduml
```