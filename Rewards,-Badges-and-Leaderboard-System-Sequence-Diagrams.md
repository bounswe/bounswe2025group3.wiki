##  User Tracks Sustainability Activity and Earns Points
### Diagram:
<img width="735" height="473" alt="ZLAzRiCW4Duj-HrEJ8xgl827AbNJ8LE7ADslS4rf2LXmkChR5npimKcaCC3fzFqTkarWz1nFfgvGilDm2EJhgazDBNMFba5qBvBreFcy9pzeIG8mmAAtf6IP4PUBzy-VkgghNCBwUKdjW3tAtwdRn0JRRLlWSqyjgEYHjREhkbhmibHHx-18dEj2Jc0q31zej2eJGJe53UjR8J9" src="https://github.com/user-attachments/assets/490754ef-8d53-4b1c-b895-ee634fbed3ae" />

### Code:
```plantuml
@startuml
actor User
participant ":ActivityService" as ActivityService
participant ":User" as UserObj

User -> ActivityService: trackActivity(userID, type, duration)
ActivityService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> ActivityService: userData
    ActivityService -> ActivityService: calculateScore(type, duration)
    ActivityService -> UserObj: updateScore(score)
    UserObj --> ActivityService: scoreUpdated()
    ActivityService --> User: showConfirmation("Activity logged, " + score + " points added")
else Invalid User or Activity
    ActivityService --> User: showError("Invalid user or activity data")
end

@enduml

```
## User Earns Achievement Badges
### Diagram:
<img width="1227" height="664" alt="ZLHDRy8m3BrNwd-mUYeQ-mCzJB2n0uTjI6oxczP0jZP5YG7nx-U4KW8KM2z9tEVt_9oFWMKqlAxAECASQmDVbamShIIeShL2pP1amtofQ4CLQPwIsQYS4a0Bb-7pn6Si5XIcX84RAkVq7xEVJkeZPmV2EV40D_7_uyXDuV6fe_GCyYNblnDJBmnPcwu5EHxrGRgYDeftdxiLzK5" src="https://github.com/user-attachments/assets/08613da0-a650-4c99-948a-b969a61b06bc" />

### Code:

```plantuml

@startuml
actor User
participant ":AchievementService" as AchievementService
participant ":BadgeService" as BadgeService
participant ":Achievement" as AchievementObj
participant ":Badge" as BadgeObj
participant ":User" as UserObj

User -> AchievementService: checkProgress(userID, activityType, eventPoints)
AchievementService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> AchievementService: userData
    AchievementService -> AchievementService: checkAchievementCriteria(activityType, eventPoints)
    alt Criteria Met
        AchievementService -> AchievementObj: createAchievement(userID, name, tier)
        AchievementObj --> AchievementService: achievementCreated()
        AchievementService -> BadgeService: checkEligibility(userID)
        BadgeService -> BadgeObj: awardBadge(userID, badgeName)
        BadgeObj --> BadgeService: badgeAwarded()
        BadgeService --> AchievementService: badgeStatus
        AchievementService --> User: showConfirmation("Achievement " + name + " and badge earned")
    else Criteria Not Met
        AchievementService --> User: showMessage("Criteria not met for achievement")
    end
else Invalid User
    AchievementService --> User: showError("Invalid user ID")
end

@enduml
```
## User Unlocks Virtual Reward
### Diagram:
<img width="943" height="606" alt="VLDBRi8m4Dr7oXr6MGKLBf15XLfOiA2LIg5hDnx0nR5JUmBYzlKdL2Hfaut7u_Und-Ev9MQegMIQi9AqWQr5aoQrQufIr4mHPCLEE0YJRtXXXc_Gd4M96J0BdSuewmx--ldLXthJWF15M4yJNyBiiUjHG7d4yXHxDcySPhMO0cbYSbDgWvCqwH2yGYjQm079rotDGPaas34fU7j" src="https://github.com/user-attachments/assets/b7a5e231-614b-45b1-99e5-c474184e4fe7" />

### Code:

```plantuml
@startuml
actor User
participant ":VirtualRewardService" as RewardService
participant ":VirtualReward" as RewardObj
participant ":User" as UserObj

User -> RewardService: checkRewards(userID, totalScore)
RewardService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> RewardService: userData(totalScore)
    RewardService -> RewardService: determineRewardTier(totalScore)
    alt Score Meets Tier
        RewardService -> RewardObj: awardReward(userID, rewardType, itemType, quantity)
        RewardObj --> RewardService: rewardCreated()
        RewardService -> UserObj: updateEcoWorldData(itemType)
        UserObj --> RewardService: ecoWorldUpdated()
        RewardService --> User: showConfirmation("Reward unlocked: " + itemType)
    else Score Below Tier
        RewardService --> User: showMessage("Not enough points for reward")
    end
else Invalid User
    RewardService --> User: showError("Invalid user ID")
end

@enduml
```

## User Views Leaderboard
### Diagram:
<img width="878" height="473" alt="ZL9BQiCm4DqBT8V1AnUI2tXHqf8k2ccxA3t0s9gu2l87QPBYsrSICL7Z3_L2jX_l9ursZj7okJ5IOCMTXIz7LehUWxhIFROCMN4WL6JB3gtw97lH5MM03gRmYl2bPJj4MVpwA4_tv6TKDQN-AI255A4QR1zdSWkeYHCuFtlgwtu3FFJaLztGqM933r9CnKkMHssOREewTKF3i4T" src="https://github.com/user-attachments/assets/715f486f-e204-4531-9b35-616571ca8b19" />

### Code:
```plantuml
@startuml
actor User
participant ":LeaderboardService" as LeaderboardService
participant ":LeaderboardEntry" as EntryObj
participant ":BadgeService" as BadgeService

User -> LeaderboardService: getLeaderboard(userID, type, timeframe)
LeaderboardService -> LeaderboardService: filterLeaderboard(type, timeframe)
alt Data Available
    LeaderboardService -> EntryObj: getEntries(type, timeframe)
    EntryObj --> LeaderboardService: leaderboardData
    LeaderboardService -> BadgeService: getBadges(userID)
    BadgeService --> LeaderboardService: badgeData
    LeaderboardService --> User: displayLeaderboardData(leaderboardData, badgeData)
else No Data
    LeaderboardService --> User: showMessage("No leaderboard data available")
end

@enduml

```
## User Views Progress Reports
### Diagram:
<img width="1302" height="573" alt="VLFBQiD03BmR_0_2fnIS7yYX96qlFRIKXEQksC9PM7lDId58lxvQ9oNhH-hBmkneHfgLropevLJRDC52d8Tl9fychOAcC2qs0jbgIwtpiYFVcO8oG8O1CgPlYgEXZcfg1ZLJU5puWcL5SKaCZCbxetsZtT8PVJdiBKBI94t2IB1y7ZQzWeeQyYZqvLtbYVbwlJWf-_tjAKq6z50" src="https://github.com/user-attachments/assets/31a59efa-acc6-4492-b300-00bb50ea84db" />

### Code:
```plantuml
@startuml
actor User
participant ":ReportService" as ReportService
participant ":AchievementService" as AchievementService
participant ":BadgeService" as BadgeService
participant ":VirtualRewardService" as RewardService

User -> ReportService: generateProgressReport(userID)
ReportService -> AchievementService: getAchievements(userID)
AchievementService --> ReportService: achievementData
ReportService -> BadgeService: getBadges(userID)
BadgeService --> ReportService: badgeData
ReportService -> RewardService: getRewards(userID)
RewardService --> ReportService: rewardData
ReportService -> ReportService: generateDataVisualization(userID, type)
ReportService -> ReportService: generateCommunityStats()
alt Data Available
    ReportService --> User: displayProgressReport(achievementData, badgeData, rewardData, visualizations, stats)
else No Data
    ReportService --> User: showMessage("No progress data available")
end

@enduml

```

## User Views Community Statistics
### Diagram:
<img width="531" height="356" alt="VP312i8m343lXVv3s6aU_84TPA9NFJZyWDZ5MUZMqMIJ_RtjOCA6s4DRahoNa985WmojqmgD-01tfg1L7uFMs1uxWQouKU-3L1H6QoW3P5X5jD8gOR0_h1C5DDHHGA6JRzkXip9LWiBvJgjLuG_oIM9UN-oCWeb29v3-S1pHEdous1pYsTYYBWrKG6svTpXjsdEwaoOQoJ71rS_" src="https://github.com/user-attachments/assets/349ff46b-70fa-434c-ae09-e59954d54ab6" />

### Code:
```plantuml
@startuml
actor User
participant ":ReportService" as ReportService

User -> ReportService: generateCommunityStats()
ReportService -> ReportService: fetchCommunityData()
alt Data Available
    ReportService --> User: displayCommunityStats(statsData)
else No Data
    ReportService --> User: showMessage("No community stats available")
end

@enduml

```

## User Views Virtual Eco-World
### Diagram:
<img width="505" height="414" alt="TP6nZi8m38RtI7a7grCPU84EYA4CdP3kT32Rn41GhgcS0EBjYQ48MY1BhEZxVZl9F2RaTFptMg59WU4l4clLvKDdN8TjWg9QkOoW_w4pilqbFZb31M24mSdOagGR9SLoSz1AAobXEXkA5UmeBKnO1_QsneJbCMDDFT5gm8dOPzqKgPye-WGhzCxsLu2yUXgcxot5arvtyAtFYDv" src="https://github.com/user-attachments/assets/179715e2-a088-4468-8dc5-e58770556fb6" />

### Code:
```plantuml
@startuml
actor User
participant ":VirtualRewardService" as RewardService
participant ":User" as UserObj

User -> RewardService: getEcoWorldData(userID)
RewardService -> UserObj: getUser(userID)
alt Valid User
    UserObj --> RewardService: userData
    RewardService -> RewardService: fetchEcoWorldData(userID)
    RewardService --> User: displayEcoWorld(ecoWorldData)
else Invalid User
    RewardService --> User: showError("Invalid user ID")
end

@enduml

```