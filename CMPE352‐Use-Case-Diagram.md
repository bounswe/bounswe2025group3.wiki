## Use Case Diagram

### Diagram
![ZLXBRnit4BuBq7yO-E381oSeSYboAE8wjfl62GJBhi_KBYKHMIstIwuSeSX_x_3zjDgBlPpvXXpE3EUXZqAIKKxxRZxhw4Q2v32oxKv2oqRQICRx-Mm-UmEVw8Rr5EIE0caa7yLyfl_3aw2Z-xvgzwntYw-yfIF1BxF1tSYd0IP1eI622bWVOJFr-WJI0HafGIRhjp2GvZlPKZp](https://github.com/user-attachments/assets/65534ddf-023c-41b3-bd09-1b335eed7844)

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
  usecase "Login via 3rd Party (Google/GitHub)" as ThirdPartyLogin
  usecase "Reset Password" as ResetPassword
  usecase "View Profile" as ViewProfile
  usecase "Edit Profile" as EditProfile
  usecase "Upload Profile Picture" as UploadProfilePic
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
  usecase "Manage Event Types" as ManageEventTypes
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
  usecase "View Recommendations" as ViewRecommendations
}

package "Challenge & Activity Tracking" {
  usecase "Join Challenge" as JoinChallenge
  usecase "Create Challenge" as CreateChallenge
  usecase "Track Challenge Progress" as TrackChallengeProgress
  usecase "Complete Challenge" as CompleteChallenge
  usecase "Exit Challenge" as ExitChallenge
}

' NEW PACKAGE: Events Management (Critical for Milestone 3)
package "Events Management" {
  usecase "Create Event" as CreateEvent
  usecase "View Events" as ViewEvents
  usecase "Filter Events" as FilterEvents
  usecase "Interact with Event (Participate/Like)" as InteractEvent
  usecase "View Event Details" as ViewEventDetails
}

package "Achievements & Rewards" {
  usecase "View Leaderboard" as ViewLeaderboard
  usecase "Filter Leaderboard (Time-based)" as FilterLeaderboard 
  usecase "View Personal Stats (Split Charts)" as ViewPersonalStats 
  usecase "View Badges Gallery" as ViewBadgesGallery
  usecase "View Eco-Forest" as ViewEcoForest
}

package "Notification System" {
  usecase "Receive Notifications (Real-time)" as ReceiveNotifications
  usecase "Send Notifications" as SendNotifications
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
User --> SetGoal
User --> CreateCustomGoal
User --> EditGoal
User --> TrackGoalProgress
User --> ViewTips
User --> SubmitTips
User --> ViewRecommendations
User --> JoinChallenge
User --> CreateChallenge
User --> TrackChallengeProgress
User --> CompleteChallenge
User --> ExitChallenge
User --> ViewLeaderboard
User --> ViewPersonalStats
User --> ViewBadgesGallery
User --> ViewEcoForest
User --> ReceiveNotifications
User --> ViewEvents
User --> FilterEvents
User --> InteractEvent
User --> ViewEventDetails
User --> ViewCategoryInfo

Admin --> ManageAccounts
Admin --> ReviewActivity
Admin --> ApproveCustomCategory
Admin --> ManageGroupChallenges
Admin --> AwardChallengePoints
Admin --> SendPlatformNotifications
Admin --> AccessAnalytics
Admin --> ModifySettings
Admin --> CreateEvent
Admin --> ManageEventTypes

Moderator --> ReviewActivity
Moderator --> ReviewFlagged
Moderator --> WarnUsers
Moderator --> EscalateIssues
Moderator --> ModerateEventInteractions
Moderator --> CreateEvent

' Key relationships
ThirdPartyLogin ..> Login : "extends"
UploadProfilePic ..> EditProfile : "extends"
ToggleAnonymous ..> EditProfile : "extends" ' NEW
SetLocation ..> EditProfile : "extends"

UploadWastePhoto ..> LogWaste : "extends"
ViewWasteLogs ..> LogWaste : "includes"
ViewSuggestions ..> LogWaste : "extends"
RequestCustomCategory ..> ApproveCustomCategory : "extends"

SetGoal ..> SelectGoal : "includes"
CreateCustomGoal ..> SetGoal : "extends"
LogWaste ..> TrackGoalProgress : "includes"

ViewTips ..> SearchTips : "includes"
ViewTips ..> SaveTips : "includes"

CompleteChallenge ..> TrackChallengeProgress : "includes"

' Event Relationships (NEW)
CreateEvent ..> ManageEventTypes : "includes"
ViewEvents ..> FilterEvents : "includes"
InteractEvent ..> ViewEvents : "extends"
InteractEvent ..> ReceiveNotifications : "extends"

' Achievements Relationships
ViewLeaderboard ..> FilterLeaderboard : "includes"
ViewPersonalStats ..> LogWaste : "includes"
ViewBadgesGallery ..> LogWaste : "extends"
InteractEvent ..> ViewBadgesGallery : "extends" ' Earning badge via event

SendNotifications ..> ReceiveNotifications : "includes"
ManageNotifications ..> ReceiveNotifications : "includes"

@enduml
```