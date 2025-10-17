## Sign Up Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/0fe68e2c-9256-43f8-b9de-21895795be28)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":AuthService" as AuthService
participant ":NotificationService" as NotificationService
participant ":User" as UserObj

User -> UserService: signUp(username, email, password)
UserService -> AuthService: validateCredentials(username, email, password)
alt Valid Credentials
    AuthService --> UserService: valid
    UserService -> UserObj: checkUserExists(email)
    alt User Does Not Exist
        UserObj --> UserService: notExists
        UserService -> UserObj: createUser(username, email, password)
        UserObj --> UserService: userCreated(userID)
        UserService -> NotificationService: sendWelcomeNotification(userID, email)
        NotificationService --> UserService: notificationSent()
        UserService --> User: showConfirmation("Account created successfully")
    else User Exists
        UserObj --> UserService: error("Email already in use")
        UserService --> User: showError("Email already in use")
    end
else Invalid Credentials
    AuthService --> UserService: error("Invalid credentials")
    UserService --> User: showError("Invalid username, email, or password")
end

@enduml
```

## Log In Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/b5cd4cbf-f184-4756-98b2-e46ff0bfefad)
### Code
```plantuml
@@startuml
actor User
participant ":UserService" as UserService
participant ":AuthService" as AuthService
participant ":User" as UserObj

User -> UserService: logIn(email, password)
UserService -> AuthService: authenticate(email, password)
alt Credentials Valid
    AuthService -> UserObj: verifyCredentials(email, password)
    alt User Found
        UserObj --> AuthService: userID
        AuthService --> UserService: success
        UserService --> User: showConfirmation("Login successful")
    else User Not Found
        UserObj --> AuthService: error("User not found")
        AuthService --> UserService: error
        UserService --> User: showError("Invalid email or password")
    end
else Invalid Credentials
    AuthService --> UserService: error("Invalid credentials")
    UserService --> User: showError("Invalid email or password")
end

@enduml
```

## Login via Google Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/258e218b-bfd0-4d8c-9308-1859da0b93d2)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":AuthService" as AuthService
participant ":User" as UserObj
participant ":GoogleAPI" as GoogleAPI

User -> UserService: logInViaGoogle(googleToken)
UserService -> AuthService: authenticateGoogle(googleToken)
alt Valid Token
    AuthService -> GoogleAPI: verifyToken(googleToken)
    alt Token Verified
        GoogleAPI --> AuthService: userEmail
        AuthService -> UserObj: checkUserExists(userEmail)
        alt User Exists
            UserObj --> AuthService: userID
            AuthService --> UserService: success
            UserService --> User: showConfirmation("Google login successful")
        else User Does Not Exist
            UserObj --> AuthService: notExists
            AuthService -> UserObj: createUser(userEmail, googleID)
            UserObj --> AuthService: userCreated(userID)
            AuthService --> UserService: success
            UserService --> User: showConfirmation("Google account linked successfully")
        end
    else Invalid Token
        GoogleAPI --> AuthService: error("Invalid token")
        AuthService --> UserService: error
        UserService --> User: showError("Invalid Google token")
    end
else Invalid Input
    AuthService --> UserService: error("Invalid input")
    UserService --> User: showError("Invalid Google token")
end

@enduml
```

## Reset Password Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/cbdc3c06-d647-4b8e-b515-1da9eea36ca2)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":AuthService" as AuthService
participant ":NotificationService" as NotificationService
participant ":User" as UserObj

User -> UserService: resetPassword(email)
UserService -> UserObj: checkUserExists(email)
alt User Exists
    UserObj --> UserService: userID
    UserService -> AuthService: generateResetToken(userID)
    AuthService --> UserService: resetToken
    UserService -> NotificationService: sendResetLink(email, resetToken)
    alt Email Sent
        NotificationService --> UserService: success
        UserService --> User: showConfirmation("Password reset link sent to your email")
    else Email Error
        NotificationService --> UserService: error("Email error")
        UserService --> User: showError("Failed to send reset link")
    end
else User Not Found
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Email not found")
end

@enduml
```

## View Profile Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/c0e27aa4-a1a4-4172-ae98-6c5fe88ee542)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj

User -> UserService: viewProfile(userID)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData(username, email, bio, location, eventIDs?)
    UserService --> User: displayProfile(userData)
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to view profile")
end

@enduml
```

## Edit Profile Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/fc3bd327-7ecd-4f0c-ab3d-cbcaa216a5b9)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj

User -> UserService: editProfile(userID, profileData)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    alt Valid Profile Data
        UserService -> UserObj: updateProfile(profileData, eventIDs?)
        UserObj --> UserService: profileUpdated()
        UserService --> User: showConfirmation("Profile updated successfully")
    else Invalid Profile Data
        UserService --> User: showError("Invalid profile data")
    end
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to edit profile")
end

@enduml
```

## Upload Profile Picture Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/33fd84b9-5fcb-4196-9390-427b7a3907ea)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj
participant ":Media" as MediaObj

User -> UserService: uploadProfilePicture(userID, image)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    alt Valid Image
        UserService -> MediaObj: storeProfilePicture(userID, image)
        MediaObj --> UserService: imageStored(imageURL)
        UserService -> UserObj: updateProfilePicture(imageURL)
        UserObj --> UserService: profileUpdated()
        UserService --> User: showConfirmation("Profile picture uploaded successfully")
    else Invalid Image
        UserService --> User: showError("Invalid image file")
    end
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to upload profile picture")
end

@enduml
```

## Add Bio/Description Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/cd88fafb-029b-4e0d-91a7-81f800babb2b)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj

User -> UserService: addBio(userID, bioText)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    alt Valid Bio
        UserService -> UserObj: updateBio(bioText)
        UserObj --> UserService: bioUpdated()
        UserService --> User: showConfirmation("Bio updated successfully")
    else Invalid Bio
        UserService --> User: showError("Invalid bio text")
    end
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to add bio")
end

@enduml
```

## Set User Location Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/4f6ef9b1-f13e-430c-a3eb-cd93e44d73b2)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj

User -> UserService: setLocation(userID, location)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    alt Valid Location
        UserService -> UserObj: updateLocation(location)
        UserObj --> UserService: locationUpdated()
        UserService --> User: showConfirmation("Location updated successfully")
    else Invalid Location
        UserService --> User: showError("Invalid location")
    end
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to set location")
end

@enduml
```

## Enable/Disable Notifications Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/0745046e-1e6d-44ba-9db2-f3674d82e346)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":NotificationService" as NotificationService
participant ":User" as UserObj

User -> UserService: manageNotifications(userID, enabled)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    UserService -> NotificationService: updateNotificationSettings(userID, enabled)
    NotificationService --> UserService: settingsUpdated()
    UserService --> User: showConfirmation("Notification settings updated successfully")
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to manage notifications")
end

@enduml
```

## Delete/Deactivate Account Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/a1eeb9ee-650e-4ace-bb60-1469fdc7bc38)
### Code
```plantuml
@startuml
actor User
participant ":UserService" as UserService
participant ":User" as UserObj

User -> UserService: deleteAccount(userID)
UserService -> UserObj: getUser(userID)
alt User Authenticated
    UserObj --> UserService: userData
    UserService -> UserObj: deactivateAccount()
    UserObj --> UserService: accountDeactivated()
    UserService --> User: showConfirmation("Account deleted successfully")
else User Not Authenticated
    UserObj --> UserService: error("User not found")
    UserService --> User: showError("Please log in to delete account")
end

@enduml
```

## Admin Managing User Accounts Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/55464a83-2fd5-4702-b937-ac6120e8e7fb)
### Code
```plantuml
@startuml
actor Admin
participant ":UserService" as UserService
participant ":Admin" as AdminObj
participant ":User" as UserObj

Admin -> UserService: manageUserAccount(adminID, userID, action, profileData?)
UserService -> AdminObj: verifyAdmin(adminID)
alt Admin Authorized
    AdminObj --> UserService: adminData
    UserService -> UserObj: getUser(userID)
    alt User Exists
        UserObj --> UserService: userData
        alt Action = Edit
            UserService -> UserObj: updateProfile(profileData)
            UserObj --> UserService: profileUpdated()
            UserService --> Admin: showConfirmation("User profile updated successfully")
        else Action = Delete
            UserService -> UserObj: deactivateAccount()
            UserObj --> UserService: accountDeactivated()
            UserService --> Admin: showConfirmation("User account deleted successfully")
        else Action = Create
            UserService -> UserObj: createUser(username, email, password)
            UserObj --> UserService: userCreated(userID)
            UserService --> Admin: showConfirmation("User account created successfully")
        else Invalid Action
            UserService --> Admin: showError("Invalid action")
        end
    else User Not Found
        UserObj --> UserService: error("User not found")
        UserService --> Admin: showError("Invalid user ID")
    end
else Unauthorized
    AdminObj --> UserService: error("Admin not authorized")
    UserService --> Admin: showError("Admin access required")
end

@enduml
```

## Moderator Reviewing Reports Sequence Diagram
### Diagram
![image](https://github.com/user-attachments/assets/1a20c67b-2a09-4b64-95a3-2ed665053541)
### Code
```plantuml
@startuml
actor Moderator
participant ":ModeratorService" as ModeratorService
participant ":Moderator" as ModeratorObj
participant ":Report" as ReportObj

Moderator -> ModeratorService: reviewReport(moderatorID, reportID, action)
ModeratorService -> ModeratorObj: verifyModerator(moderatorID)
alt Moderator Authorized
    ModeratorObj --> ModeratorService: moderatorData
    ModeratorService -> ReportObj: getReport(reportID)
    alt Report Exists
        ReportObj --> ModeratorService: reportData
        alt Action = Approve
            ModeratorService -> ReportObj: updateReportStatus(reportID, "approved")
            ReportObj --> ModeratorService: statusUpdated()
            ModeratorService --> Moderator: showConfirmation("Report approved successfully")
        else Action = Reject
            ModeratorService -> ReportObj: updateReportStatus(reportID, "rejected")
            ReportObj --> ModeratorService: statusUpdated()
            ModeratorService --> Moderator: showConfirmation("Report rejected successfully")
        else Invalid Action
            ModeratorService --> Moderator: showError("Invalid action")
        end
    else Report Not Found
        ReportObj --> ModeratorService: error("Report not found")
        ModeratorService --> Moderator: showError("Invalid report ID")
    end
else Unauthorized
    ModeratorObj --> ModeratorService: error("Moderator not authorized")
    ModeratorService --> Moderator: showError("Moderator access required")
end

@enduml
```