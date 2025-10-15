## Use Case Diagram

### Diagram
![Use Case Diagram](https://github.com/user-attachments/assets/e45bfa00-2390-4b96-b7f2-6cc9322f5e74)

### Code
```plantuml
@startuml
left to right direction

' Define the actors
actor User
actor Admin
actor Moderator

' Group use cases by functional area using packages
package "User & Account Management" {
  usecase "Sign Up" as SignUp
  usecase "Log In" as Login
  usecase "Login via Google/GitHub" as ThirdPartyLogin
  usecase "Reset Password" as ResetPassword
  usecase "View Profile" as ViewProfile
  usecase "Edit Profile" as EditProfile
  usecase "Upload Profile Picture" as UploadProfilePic
  usecase "Add Bio/Description" as AddBio
  usecase "Set User Location" as SetLocation
  usecase "Enable/Disable Notifications" as ManageNotifications
  usecase "Delete/Deactivate Account" as DeleteAccount
}

package "Admin Management" {
  usecase "Manage User Accounts" as ManageAccounts
  usecase "Review User Activity" as ReviewActivity
  usecase "Send Platform Notifications" as SendPlatformNotifications
  usecase "Access Analytics Dashboard" as AccessAnalytics
  usecase "Modify Platform Settings" as ModifySettings
  usecase "Approve Custom Waste Category" as ApproveCustomCategory
  usecase "Manage Group Challenges" as ManageGroupChallenges
  usecase "Award Challenge Points" as AwardChallengePoints
}

package "Moderator Functions" {
  usecase "Review Flagged Content" as ReviewFlagged
  usecase "Warn/Suspend Users" as WarnUsers
  usecase "Escalate Issues to Admin" as EscalateIssues
  usecase "Moderate Event Interactions" as ModerateEventInteractions
}

package "Waste Tracking & Scoring" {
  usecase "Log Waste" as LogWaste
  usecase "View Waste Logs" as ViewWasteLogs
  usecase "Request Custom Waste Category" as RequestCustomCategory
  usecase "Upload Waste Photo" as UploadWastePhoto
  ' optional
  usecase "View Waste Reduction Suggestions" as ViewSuggestions
  usecase "View Scoring System" as ViewScoring
}

package "Goal Management" {
  usecase "Set Waste Reduction Goal" as SetGoal
  usecase "Select Predefined Goal" as SelectGoal
  usecase "Create Custom Goal" as CreateCustomGoal
  usecase "Edit Goal" as EditGoal
  usecase "Track Goal Progress" as TrackGoalProgress
}

package "Tips & Recommendations" {
  usecase "View Tips" as ViewTips
  usecase "Search Tips" as SearchTips
  usecase "Save Tips" as SaveTips
  usecase "Submit Tips" as SubmitTips
  usecase "View Trending Tips" as ViewTrendingTips
  usecase "View Eco-Friendly Products" as ViewEcoProducts
  ' optional
  usecase "Reward Tip Contribution" as RewardTipContribution
}

package "Challenge & Activity Tracking" {
  usecase "Join Challenge" as JoinChallenge
  usecase "Create Challenge" as CreateChallenge
  usecase "Track Challenge Progress" as TrackChallengeProgress
  usecase "Complete Challenge" as CompleteChallenge
  usecase "Exit Challenge" as ExitChallenge
  ' optional
  usecase "Form/Join Team" as JoinTeam
  ' optional
  usecase "Track Sustainable Activity" as TrackActivity
}

package "Events Management" {
  usecase "Create Event" as CreateEvent
  usecase "Manage Event Types" as ManageEventTypes
  usecase "View Events" as ViewEvents
  usecase "Filter Events" as FilterEvents
  usecase "Interact with Event" as InteractEvent
  usecase "Receive Event Notifications" as ReceiveEventNotifications
  usecase "Send Event Announcements" as SendEventAnnouncements
  usecase "Earn Event Points" as EarnEventPoints
}

package "Achievements & Rewards" {
  usecase "View Leaderboard" as ViewLeaderboard
  usecase "Filter Leaderboard" as FilterLeaderboard
  usecase "View Progress Reports" as ViewProgressReports
  usecase "View Data Visualizations" as ViewDataViz
  usecase "View Community Statistics" as ViewCommunityStats
  usecase "Earn Achievements" as EarnAchievements
  usecase "View Rewards" as ViewRewards
  usecase "View Badges Collection" as ViewBadges
  usecase "View Virtual Eco-World" as ViewEcoWorld
  usecase "View Documentation" as ViewDocumentation
}

package "Notification System" {
  usecase "Receive Notifications" as ReceiveNotifications
  usecase "Send Notifications" as SendNotifications
  usecase "Send Goal Reminders" as SendGoalReminders
  usecase "Send Achievement Alerts" as SendAchievementAlerts
}

' Connect actors to use cases
User --> SignUp
User --> Login
User --> ThirdPartyLogin
User --> ResetPassword
User --> ViewProfile
User --> EditProfile
User --> ManageNotifications
User --> DeleteAccount
User --> LogWaste
User --> ViewWasteLogs
User --> RequestCustomCategory
User --> ViewScoring
User --> SetGoal
User --> CreateCustomGoal
User --> EditGoal
User --> TrackGoalProgress
User --> ViewTips
User --> SubmitTips
User --> ViewTrendingTips
User --> ViewEcoProducts
User --> JoinChallenge
User --> CreateChallenge
User --> TrackChallengeProgress
User --> CompleteChallenge
User --> ExitChallenge
User --> JoinTeam
User --> ViewEvents
User --> FilterEvents
User --> InteractEvent
User --> ReceiveEventNotifications
User --> EarnEventPoints
User --> ViewLeaderboard
User --> ViewProgressReports
User --> ViewDataViz
User --> ViewCommunityStats
User --> EarnAchievements
User --> ViewRewards
User --> ViewBadges
User --> ViewEcoWorld
User --> ViewDocumentation
User --> ReceiveNotifications

Admin --> ManageAccounts
Admin --> ReviewActivity
Admin --> ApproveCustomCategory
Admin --> ManageGroupChallenges
Admin --> AwardChallengePoints
Admin --> SendPlatformNotifications
Admin --> AccessAnalytics
Admin --> ModifySettings
Admin --> RewardTipContribution
Admin --> CreateEvent
Admin --> ManageEventTypes
Admin --> SendEventAnnouncements

Moderator --> ReviewActivity
Moderator --> ReviewFlagged
Moderator --> WarnUsers
Moderator --> EscalateIssues
Moderator --> ModerateEventInteractions
Moderator --> CreateEvent

' Key relationships
' User & Account Management
ThirdPartyLogin ..> Login : "extends"
UploadProfilePic ..> EditProfile : "extends"
AddBio ..> EditProfile : "extends"
SetLocation ..> EditProfile : "extends"

' Waste Tracking & Scoring
UploadWastePhoto ..> LogWaste : "extends"
ViewWasteLogs ..> LogWaste : "includes"
ViewSuggestions ..> LogWaste : "includes"
RequestCustomCategory ..> ApproveCustomCategory : "extends"

' Goal Management
SetGoal ..> SelectGoal : "includes"
CreateCustomGoal ..> SetGoal : "extends"
LogWaste ..> TrackGoalProgress : "includes"

' Tips & Recommendations
ViewTips ..> SearchTips : "includes"
ViewTips ..> SaveTips : "includes"
ViewTips ..> ViewTrendingTips : "includes"

' Challenge & Activity Tracking
JoinTeam ..> CreateChallenge : "extends"
JoinTeam ..> JoinChallenge : "extends"
TrackChallengeProgress ..> TrackActivity : "extends"
CompleteChallenge ..> TrackChallengeProgress : "includes"
CompleteChallenge ..> EarnAchievements : "includes"

' Events Management
CreateEvent ..> ManageEventTypes : "includes"
ViewEvents ..> FilterEvents : "includes"
InteractEvent ..> Login : "includes" ' Requires login for interaction
InteractEvent ..> ReceiveEventNotifications : "extends"
InteractEvent ..> EarnEventPoints : "includes"
ModerateEventInteractions ..> InteractEvent : "extends"
SendEventAnnouncements ..> SendNotifications : "includes"

' Achievements & Rewards
ViewLeaderboard ..> FilterLeaderboard : "includes"
ViewProgressReports ..> TrackGoalProgress : "extends"
ViewProgressReports ..> ViewDataViz : "includes"
ViewProgressReports ..> ViewCommunityStats : "includes"
EarnAchievements ..> TrackChallengeProgress : "extends"
EarnAchievements ..> LogWaste : "extends"
EarnAchievements ..> EarnEventPoints : "extends"
EarnAchievements ..> ViewBadges : "includes"
ViewRewards ..> EarnAchievements : "extends"
ViewEcoWorld ..> EarnAchievements : "extends"
AwardChallengePoints ..> CompleteChallenge : "includes"
ViewDocumentation ..> ViewScoring : "extends"

' Notification System
SendNotifications ..> SendGoalReminders : "includes"
SendNotifications ..> SendAchievementAlerts : "includes"
SendNotifications ..> SendEventAnnouncements : "includes"
SendGoalReminders ..> TrackGoalProgress : "extends"
SendAchievementAlerts ..> EarnAchievements : "extends"
ManageNotifications ..> ReceiveNotifications : "includes"

@enduml
```
