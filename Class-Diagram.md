# Diagram
![class](https://github.com/user-attachments/assets/81787f76-da1a-4e0e-8067-8223fc30df06)


# Code

```plantuml
@startuml
' --- User Management Classes ---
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
  +awardChallengePoints(challengeID: int, userID: int, points: int): boolean ' Added challengeID for context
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

' --- Waste Tracking Classes ---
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
  +logWaste(userID: int, categoryID: int, quantity: float, unit: String, date: Date, location: String, photo: String): int ' Added userID, more params likely needed
  +uploadWastePhoto(logID: int, image: File): String
  +viewWasteLogs(userID: int, filters: LogFilters): List<WasteLog>
  +viewWasteReductionSuggestions(userID: int): List<Tip> ' Based on user's logs
}

class WasteCategory {
  -categoryID: int
  -name: String
  -subcategory: String
  -scorePerUnit: int
  -unit: String
  -isCustom: boolean
  -isApproved: boolean
  +requestCustomCategory(userID: int, name: String, unit: String, description: String): int ' User makes request
  ' approveCustomCategory is handled by Admin class
}

' --- Goal Management Classes ---
class Goal {
  -goalID: int
  -userID: int
  -categoryID: int
  -type: String ' e.g., 'reduce', 'avoid'
  -timeframe: String ' e.g., 'weekly', 'monthly'
  -target: float ' e.g., quantity, percentage
  -progress: float
  -startDate: Date
  -endDate: Date
  -isComplete: boolean
  +setGoal(userID: int, categoryID: int, type: String, target: float, timeframe: String): int
  +selectPredefinedGoal(userID: int, predefinedGoalID: int): int
  +createCustomGoal(userID: int, parameters: GoalParameters): int
  +editGoal(goalID: int, parameters: GoalParameters): boolean
  +trackProgress(goalID: int): GoalProgress ' Could be internal or triggered
  +compareProgress(goalID: int, timespan: String): ProgressComparison
}

' --- Tips & Recommendations Classes ---
class Tip {
  -tipID: int
  -content: String
  -category: String
  -contributorID: int
  -likes: int
  -status: String ' e.g., 'pending', 'approved'
  +viewTips(categoryFilter: String): List<Tip> ' View approved tips
  +searchTips(query: String): List<Tip>
  +saveTipForUser(userID: int, tipID: int): boolean ' User saves/favorites
  +submitTip(userID: int, content: String, category: String): int ' User submits
  +shareTip(tipID: int, platform: String): boolean
  +likeTip(userID: int, tipID: int): boolean
}

class EcoProduct {
  -productID: int
  -name: String
  -description: String
  -categoryID: int ' Related Waste Category it helps reduce
  +viewEcoFriendlyProducts(categoryID: int): List<EcoProduct>
}

' --- Challenge & Activity Classes ---
class Challenge {
  -challengeID: int
  -creatorID: int
  -name: String
  -description: String
  -goalDescription: String ' Textual goal
  -targetWasteCategoryID: int ' Optional specific category targeted
  -targetAmount: float ' Optional target
  -startDate: Date
  -endDate: Date
  -maxPoints: int
  -isTeamChallenge: boolean
  -status: String ' e.g., 'active', 'completed', 'upcoming'
  +createChallenge(creatorID: int, parameters: ChallengeParameters): int
  +joinChallenge(userID: int): boolean  ' << UPDATED parameter >>
  +trackChallengeProgress(userID: int): ChallengeProgress ' Progress for a specific user in this challenge
  +exitChallenge(userID: int): boolean    ' << UPDATED based on logic >>
  +viewChallengeDetails(): ChallengeDetails
  +listParticipants(): List<User>
}

class Team {
  -teamID: int
  -name: String
  -creatorID: int
  -score: int
  +formTeam(creatorID: int, name: String): int
  +joinTeam(userID: int): boolean      ' << UPDATED parameter >>
  +exitTeam(userID: int): boolean      ' << UPDATED parameter >>
  +viewTeamProgress(teamID: int): TeamProgress ' Progress for the whole team
  +listMembers(): List<User>
}

class SustainableActivity {
  -activityID: int
  -userID: int
  -type: String ' e.g., 'walking', 'biking', 'using_reusable_bottle'
  -duration: int ' Optional, depends on type
  -quantity: float ' Optional, depends on type
  -date: Date
  -score: int ' Points awarded for this activity
  +trackActivity(userID: int, type: String, details: ActivityDetails): int
  +connectHealthAPI(userID: int, apiType: String, apiToken: String): boolean
}

' --- Achievements & Rewards Classes ---
class Badge {
  -badgeID: int
  -name: String
  -description: String
  -image: String
  -requirementDescription: String ' Textual requirement
  +viewBadges(userID: int): List<Badge> ' View badges earned by user
  +getBadgeDetails(badgeID: int): Badge
}

class VirtualReward {
  -rewardID: int
  -userID: int
  -type: String ' e.g., 'tree', 'fish', 'eco_point'
  -itemType: String ' Specific item if applicable
  -quantity: int
  -dateEarned: Date
  +viewEcoWorld(userID: int): EcoWorldData ' Aggregated view of virtual rewards
  +grantReward(userID: int, type: String, quantity: int): boolean
}

class Achievement {
  -achievementID: int ' Could represent earning a specific badge or reaching a score tier
  -userID: int
  -type: String ' e.g., 'badge_earned', 'score_tier_reached'
  -relatedID: int ' e.g., badgeID or tier level
  -name: String ' e.g., "Plastic Buster Badge", "Eco Advocate Tier"
  -description: String
  -dateEarned: Date
  +earnAchievement(userID: int, type: String, relatedID: int): boolean
  +viewUserAchievements(userID: int): List<Achievement>
}

' --- Leaderboard Classes ---
class Leaderboard {
  -leaderboardID: int
  -type: String ' e.g., 'global_score', 'plastic_reduction', 'team_challenge_X'
  -timeframe: String ' e.g., 'weekly', 'monthly', 'all_time', 'challenge_duration'
  +viewLeaderboard(type: String, timeframe: String, filters: LeaderboardFilters): List<LeaderboardEntry>
  ' Filtering logic might be complex, handled here or in service layer
}

class LeaderboardEntry {
  -entryID: int
  -leaderboardID: int
  -userID: int ' Or teamID if team leaderboard
  -rank: int
  -score: int
  ' No methods needed, data container
}

' --- Notification Class ---
class Notification {
  -notificationID: int
  -userID: int
  -message: String
  -type: String ' e.g., 'achievement', 'reminder', 'system', 'moderator'
  -relatedID: int ' e.g., goalID, achievementID, challengeID
  -dateSent: Date
  -isRead: boolean
  +sendNotification(userID: int, message: String, type: String, relatedID: int): boolean ' Static or service method
  +getUserNotifications(userID: int, onlyUnread: boolean): List<Notification>
  +markAsRead(notificationID: int): boolean
}

' --- Relationships ---
User "1" -- "*" WasteLog : logs
User "1" -- "*" Goal : sets
User "1" -- "*" Tip : submits / saves
User "1" -- "*" Challenge : participates in
User "1" -- "*" Achievement : earns
User "1" -- "*" Notification : receives
User "1" -- "*" SustainableActivity : tracks
User "1" -- "*" VirtualReward : owns
User "1" -- "*" Badge : collects (indirectly via Achievement)
User "1" -- "*" Team : joins / creates

Admin "1" -- "*" WasteCategory : approves custom
Admin "1" -- "*" Challenge : manages group challenges
Admin "1" -- "*" Tip : rewards contributions

Moderator "1" -- "*" Tip : reviews submitted (if needed)
Moderator "1" -- "*" User : warns/suspends

Team "1" -- "*" User : has members
Team "1" -- "*" Challenge : participates in (if team challenge)

WasteLog "*" -- "1" WasteCategory : categorized as
Goal "*" -- "1" WasteCategory : targets (optional)

Achievement "*" -- "1" Badge : grants (if badge achievement)
Achievement "*" -- "*" VirtualReward : grants (if reward achievement)

EcoProduct "*" -- "1" WasteCategory : relates to

LeaderboardEntry "*" -- "1" Leaderboard : belongs to
LeaderboardEntry "1" -- "1" User : ranks (for user leaderboards)
LeaderboardEntry "1" -- "1" Team : ranks (for team leaderboards)

Challenge "*" -- "*" User : participants (many-to-many through a join table/class likely)
Challenge "*" -- "*" Team : participants (many-to-many if team challenge)

Notification "*" -- "1" User : intended for

@enduml
```

## Revision History

- **07.04.2025** – [@barathanaslan] updated diagram and code based on recent feedback. Issue: [#57](https://github.com/bounswe/bounswe2025group3/issues/57)