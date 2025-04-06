# Diagram
![pcaa](https://github.com/user-attachments/assets/64b6d825-92e1-46fa-8694-bc9c6ddf136f)

# Code

<pre>'''@startuml
' User management
class User {
  -userID: int
  -username: String
  -email: String
  -password: String
  -bio: String
  -profilePicture: String
  -location: String
  -notificationEnabled: boolean
  -totalScore: int
  +signUp(username: String, email: String, password: String): boolean
  +logIn(email: String, password: String): boolean
  +logInViaGoogle(googleToken: String): boolean
  +resetPassword(email: String): boolean
  +viewProfile(): UserProfile
  +editProfile(profileData: ProfileData): boolean
  +uploadProfilePicture(image: File): String
  +addBio(bioText: String): boolean
  +setLocation(location: String): boolean
  +manageNotifications(enabled: boolean): boolean
  +deleteAccount(): boolean
  +authenticateLogin(credentials: Credentials): boolean
}

class Admin extends User {
  -adminID: int
  +manageAccounts(userID: int, action: String): boolean
  +reviewUserActivity(userID: int): ActivityReport
  +sendPlatformNotifications(message: String, userGroup: UserGroup): boolean
  +accessAnalytics(): AnalyticsData
  +modifyPlatformSettings(settings: PlatformSettings): boolean
  +approveCustomCategory(categoryID: int): boolean
  +manageGroupChallenges(challengeID: int, action: String): boolean
  +awardChallengePoints(userID: int, points: int): boolean
  +rewardTipContribution(tipID: int, rewardType: String): boolean
}

class Moderator extends User {
  -moderatorID: int
  +reviewFlaggedContent(contentID: int): ModeratorDecision
  +warnUsers(userID: int, reason: String): boolean
  +suspendUsers(userID: int, duration: int, reason: String): boolean
  +escalateIssues(issueID: int, notes: String): boolean
  +communicateWithViolatingUsers(userID: int, message: String): boolean
}

' Waste tracking
class WasteLog {
  -logID: int
  -userID: int
  -categoryID: int
  -date: Date
  -quantity: float
  -unit: String
  -location: String
  -photo: String
  -score: int
  +logWaste(categoryID: int, quantity: float, unit: String): int
  +uploadWastePhoto(image: File): String  
  +viewWasteLogs(userID: int, filters: LogFilters): List<WasteLog>
  +viewWasteReductionSuggestions(categoryID: int): List<Tip>
}

class WasteCategory {
  -categoryID: int
  -name: String
  -subcategory: String
  -scorePerUnit: int
  -unit: String
  -isCustom: boolean
  -isApproved: boolean
  +requestCustomCategory(name: String, unit: String): int
  +approveCustomCategory(categoryID: int): boolean
}

' Goal management
class Goal {
  -goalID: int
  -userID: int
  -categoryID: int
  -type: String
  -timeframe: String
  -target: float
  -progress: float
  -isComplete: boolean
  +setGoal(categoryID: int, target: float, timeframe: String): int
  +selectPredefinedGoal(predefinedGoalID: int): int
  +createCustomGoal(parameters: GoalParameters): int
  +editGoal(goalID: int, parameters: GoalParameters): boolean
  +trackProgress(goalID: int): GoalProgress
  +compareProgress(goalID: int, timespan: String): ProgressComparison
}

' Tips & Recommendations
class Tip {
  -tipID: int
  -content: String
  -category: String
  -contributorID: int
  -likes: int
  +viewTips(categoryID: int): List<Tip>
  +searchTips(query: String): List<Tip>
  +saveTips(tipID: int): boolean
  +submitTips(content: String, category: String): int
  +shareTips(tipID: int, platform: String): boolean
}

class EcoProduct {
  -productID: int
  -name: String
  -description: String
  -categoryID: int
  +viewEcoFriendlyProducts(categoryID: int): List<EcoProduct>
}

' Challenge & Activity
class Challenge {
  -challengeID: int
  -creatorID: int
  -name: String
  -description: String
  -goal: String
  -startDate: Date
  -endDate: Date
  -maxPoints: int
  -isTeamChallenge: boolean
  +joinChallenge(challengeID: int): boolean
  +createChallenge(parameters: ChallengeParameters): int
  +trackChallengeProgress(challengeID: int): ChallengeProgress
  +exitChallenge(challengeID: int): boolean
}

class Team {
  -teamID: int
  -name: String
  -creatorID: int
  -score: int
  +formTeam(name: String): int
  +joinTeam(teamID: int): boolean
  +exitTeam(teamID: int): boolean
  +viewTeamProgress(teamID: int): TeamProgress
}

class SustainableActivity {
  -activityID: int
  -userID: int
  -type: String
  -duration: int
  -date: Date
  -score: int
  +trackActivity(type: String, duration: int): int
  +connectHealthAPI(apiToken: String): boolean
}

' Achievements & Rewards
class Badge {
  -badgeID: int
  -name: String
  -description: String
  -image: String
  -requirement: String
  +viewBadges(userID: int): List<Badge>
}

class VirtualReward {
  -rewardID: int
  -userID: int
  -type: String
  -itemType: String
  -quantity: int
  +viewEcoWorld(userID: int): EcoWorldData
}

class Achievement {
  -achievementID: int
  -userID: int
  -name: String
  -description: String
  -tierName: String
  -dateEarned: Date
  +earnAchievement(userID: int, achievementType: String): boolean
  +viewRewards(achievementID: int): List<Reward>
}

' Leaderboard
class Leaderboard {
  -leaderboardID: int
  -type: String
  -timeframe: String
  +viewLeaderboard(type: String, timeframe: String): List<LeaderboardEntry>
  +filterLeaderboard(filters: LeaderboardFilters): List<LeaderboardEntry>
}

class LeaderboardEntry {
  -entryID: int
  -leaderboardID: int
  -userID: int
  -rank: int
  -score: int
  +viewProgressReports(userID: int): ProgressReport
  +viewDataVisualizations(userID: int, type: String): Visualization
}

' Notification
class Notification {
  -notificationID: int
  -userID: int
  -message: String
  -type: String
  -date: Date
  -isRead: boolean
  +receiveNotifications(userID: int): List<Notification>
  +sendNotifications(userID: int, message: String, type: String): boolean
  +sendGoalReminders(goalID: int): boolean
  +sendAchievementAlerts(achievementID: int): boolean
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
@enduml'''</pre>

