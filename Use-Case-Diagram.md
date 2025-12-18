## Use Case Diagram

### Diagram
![ZLbBRnmt3BuliFz1y25f3edHMz534SUlfdKAmu_aBC_8kq9cHziPZPrjqVzUYdfIqenzINRuaH95KYH5Vnmr7_IqwzQhJZngfXKRv6QhMIi7qMYf-lLglNhBpiIZx0NJMy5uezKmhbVuFxiVnU1_dxGxsVkFBweL0uTVTe7BGKrxDes2DNmK8tiuiCUfnnrun_WWE82otx0zRxx](https://github.com/user-attachments/assets/9709699e-062f-49a5-a044-526a8c00d5c6)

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
  u
![ZLbBRnmt3BuliFz1y25f3edHMz534SUlfdKAmu_aBC_8kq9cHziPZPrjqVzUYdfIqenzINRuaH95KYH5Vnmr7_IqwzQhJZngfXKRv6QhMIi7qMYf-lLglNhBpiIZx0NJMy5uezKmhbVuFxiVnU1_dxGxsVkFBweL0uTVTe7BGKrxDes2DNmK8tiuiCUfnnrun_WWE82otx0zRxx](https://github.com/user-attachments/assets/22289a24-f900-4b7a-acb4-9ee98061c37e)
secase "Login via Google/GitHub" as ThirdPartyLogin
  usecase "Reset Password" as ResetPassword
  usecase "View Profile" as ViewProfile
  usecase "Edit Profile" as EditProfile
  usecase "Upload Profile Picture" as UploadProfilePic
  usecase "Add Bio/Description" as AddBio
  usecase "Toggle Anonymous Mode" as ToggleAnonymous
  usecase "Set User Location" as SetLocation
  usecase "Enable/Disable Notifications" as ManageNotifications
  usecase "Delete/Deactivate Account" as DeleteAccount
  usecase "Change Language (i18n)" as ChangeLanguage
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
  usecase "View Waste Reduction Suggestions" as ViewSuggestions
  usecase "View Scoring System" as ViewScoring
  usecase "View Category Info" as ViewCategoryInfo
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
  usecase "Reward Tip Contribution" as RewardTipContribution
}

package "Challenge & Activity Tracking" {
  usecase "Join Challenge" as JoinChallenge
  usecase "Create Challenge" as CreateChallenge
  usecase "Track Challenge Progress" as TrackChallengeProgress
  usecase "Complete Challenge" as CompleteChallenge
  usecase "Exit Challenge" as ExitChallenge
  usecase "Form/Join Team" as JoinTeam
  usecase "Track Sustainable Activity" as TrackActivity
}

package "Events Management" {
  usecase "Create Event" as CreateEvent
  usecase "Manage Event Types" as ManageEventTypes
  usecase "View Events" as ViewEvents
  usecase "Filter Events" as FilterEvents
  usecase "View Event Details" as ViewEventDetails
  usecase "Interact with Event" as InteractEvent
  usecase "Receive Event Notifications" as ReceiveEventNotifications
  usecase "Send Event Announcements" as SendEventAnnouncements
  usecase "Earn Event Points" as EarnEventPoints
}

package "Achievements & Rewards" {
  usecase "View Leaderboard" as ViewLeaderboard
  usecase "Filter Leaderboard" as FilterLeaderboard
  usecase "View Progress Reports" as ViewProgressReports
  usecase "View Personal Stats (Split Charts)" as ViewDataViz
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
User --> ChangeLanguage
User --> LogWaste
User --> ViewWasteLogs
User --> RequestCustomCategory
User --> ViewScoring
User --> ViewCategoryInfo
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
User --> ViewEventDetails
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
ToggleAnonymous ..> EditProfile : "extends"

' Waste Tracking & Scoring
UploadWastePhoto ..> LogWaste : "extends"
ViewWasteLogs ..> LogWaste : "includes"
ViewSuggestions ..> LogWaste : "includes"
RequestCustomCategory ..> ApproveCustomCategory : "extends"
ViewCategoryInfo ..> LogWaste : "extends"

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
ViewEventDetails ..> ViewEvents : "extends"
InteractEvent ..> ViewEventDetails : "extends"
InteractEvent ..> Login : "includes"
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

