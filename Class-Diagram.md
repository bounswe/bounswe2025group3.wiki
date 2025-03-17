## Class Diagram

### Diagram
![Image](https://github.com/user-attachments/assets/638f2041-cf8e-4e6d-adda-43bfcfcbd633)

### Code
```plantuml
@startuml
' User management
class User {
  +userID: int
  +username: String
  +email: String
  +password: String
  +bio: String
  +profilePicture: String
  +location: String
  +notificationEnabled: boolean
  +totalScore: int
  +signUp()
  +logIn()
  +logInViaGoogle()
  +resetPassword()
  +viewProfile()
  +editProfile()
  +uploadProfilePicture()
  +addBio()
  +setLocation()
  +manageNotifications()
  +deleteAccount()
  +authenticateLogin()
}

class Admin {
  +adminID: int
  +userID: int
  +manageAccounts()
  +reviewUserActivity()
  +sendPlatformNotifications()
  +accessAnalytics()
  +modifyPlatformSettings()
  +approveCustomCategory()
  +manageGroupChallenges()
  +awardChallengePoints()
  +rewardTipContribution()
}

class Moderator {
  +moderatorID: int
  +userID: int
  +reviewFlaggedContent()
  +warnUsers()
  +suspendUsers()
  +escalateIssues()
  +communicateWithViolatingUsers()
}

' Waste tracking
class WasteLog {
  +logID: int
  +userID: int
  +categoryID: int
  +date: Date
  +quantity: float
  +unit: String
  +location: String
  +photo: String
  +score: int
  +logWaste()
  +uploadWastePhoto()
  +viewWasteLogs()
  +viewWasteReductionSuggestions()
}

class WasteCategory {
  +categoryID: int
  +name: String
  +subcategory: String
  +scorePerUnit: int
  +unit: String
  +isCustom: boolean
  +isApproved: boolean
  +requestCustomCategory()
  +approveCustomCategory()
}

' Goal management
class Goal {
  +goalID: int
  +userID: int
  +categoryID: int
  +type: String
  +timeframe: String
  +target: float
  +progress: float
  +isComplete: boolean
  +setGoal()
  +selectPredefinedGoal()
  +createCustomGoal()
  +editGoal()
  +trackProgress()
  +compareProgress()
}

' Tips & Recommendations
class Tip {
  +tipID: int
  +content: String
  +category: String
  +contributorID: int
  +likes: int
  +viewTips()
  +searchTips()
  +saveTips()
  +submitTips()
  +shareTips()
}

class EcoProduct {
  +productID: int
  +name: String
  +description: String
  +categoryID: int
  +viewEcoFriendlyProducts()
}

' Challenge & Activity
class Challenge {
  +challengeID: int
  +creatorID: int
  +name: String
  +description: String
  +goal: String
  +startDate: Date
  +endDate: Date
  +maxPoints: int
  +isTeamChallenge: boolean
  +joinChallenge()
  +createChallenge()
  +trackChallengeProgress()
  +exitChallenge()
}

class Team {
  +teamID: int
  +name: String
  +creatorID: int
  +score: int
  +formTeam()
  +joinTeam()
  +exitTeam()
  +viewTeamProgress()
}

class SustainableActivity {
  +activityID: int
  +userID: int
  +type: String
  +duration: int
  +date: Date
  +score: int
  +trackActivity()
  +connectHealthAPI()
}

' Achievements & Rewards
class Badge {
  +badgeID: int
  +name: String
  +description: String
  +image: String
  +requirement: String
  +viewBadges()
}

class VirtualReward {
  +rewardID: int
  +userID: int
  +type: String
  +itemType: String
  +quantity: int
  +viewEcoWorld()
}

class Achievement {
  +achievementID: int
  +userID: int
  +name: String
  +description: String
  +tierName: String
  +dateEarned: Date
  +earnAchievement()
  +viewRewards()
}

' Leaderboard
class Leaderboard {
  +leaderboardID: int
  +type: String
  +timeframe: String
  +viewLeaderboard()
  +filterLeaderboard()
}

class LeaderboardEntry {
  +entryID: int
  +leaderboardID: int
  +userID: int
  +rank: int
  +score: int
  +viewProgressReports()
  +viewDataVisualizations()
}

' Notification
class Notification {
  +notificationID: int
  +userID: int
  +message: String
  +type: String
  +date: Date
  +isRead: boolean
  +receiveNotifications()
  +sendNotifications()
  +sendGoalReminders()
  +sendAchievementAlerts()
}

' Relationships
User "1" -- "*" WasteLog : logs
User "1" -- "*" Goal : sets
User "1" -- "*" Tip : submits
User "1" -- "*" Challenge : participates in
User "1" -- "*" Achievement : earns
User "1" -- "*" Notification : receives
User "1" -- "*" SustainableActivity : tracks
User "1" -- "*" VirtualReward : owns
User "1" -- "*" Badge : collects
User "1" -- "*" Team : joins
User "1" -- "0..1" Admin : is
User "1" -- "0..1" Moderator : is

Admin "1" -- "*" WasteCategory : approves
Admin "1" -- "*" Challenge : manages

Team "*" -- "*" Challenge : participates in

WasteLog "*" -- "1" WasteCategory : categorized as
Goal "*" -- "1" WasteCategory : targets

Achievement "*" -- "1" Badge : unlocks
Achievement "*" -- "1" VirtualReward : grants

EcoProduct "*" -- "1" WasteCategory : relates to

LeaderboardEntry "*" -- "1" Leaderboard : belongs to
LeaderboardEntry "*" -- "1" User : ranks
@enduml
```