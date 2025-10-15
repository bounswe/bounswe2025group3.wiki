##  User Tracks Sustainability Activity and Earns Points
### Diagram:
<img width="760" alt="Ekran Resmi 2025-04-06 12 06 13" src="https://github.com/user-attachments/assets/a431f572-7789-40fc-a4a0-b06873a71adc" />


### Code:
```plantuml
title User Tracks Sustainable Activity and Earns Points

User->System: trackActivity(type, duration, score)
alt ACTIVITY VALID
    System->System: saveActivityData(type, duration, score)
    System--> User: updateTotalScore(score)
    System--> User: showConfirmation("Activity logged, points added")
else INVALID ACTIVITY
    System--> User: showError("Invalid activity data")
else DATABASE ERROR
    System--> User: showError("Failed to log activity")
end

```
## User Earns Achievement Badges
### Diagram:
<img width="830" alt="Ekran Resmi 2025-04-06 12 08 16" src="https://github.com/user-attachments/assets/eff720fa-dddd-4471-8c57-967a47b386b8" />


### Code:


```plantuml
title User Earns Achievement and Badge

User->System: trackActivity(type, duration, score)
alt ACHIEVEMENT CRITERIA MET
    System->System: checkAchievementCriteria(type, score)
    System->System: createAchievement(userID, name, description)
    System->System: createBadge(userID, badgeName, requirement)
    System--> User: notifyAchievementEarned("Plastic Buster earned")
else CRITERIA NOT MET
    System--> User: showMessage("Criteria not met for achievement")
else DATABASE ERROR
    System--> User: showError("Failed to award achievement")
end
```
## User Unlocks Virtual Reward
### Diagram:
<img width="816" alt="Ekran Resmi 2025-04-06 12 09 42" src="https://github.com/user-attachments/assets/81798b65-7e2d-4a01-a191-3a27b33f4547" />

### Code:

```plantuml
title User Unlocks Virtual Reward

User->System: checkRewards(totalScore)
alt SCORE MEETS TIER
    System->System: determineRewardTier(totalScore)
    System->System: createVirtualReward(userID, type, quantity)
    System--> User: updateEcoWorld("Tree added to your forest")
    System--> User: showConfirmation("Reward unlocked: Tree added")
else SCORE BELOW TIER
    System--> User: showMessage("Not enough points for reward")
else DATABASE ERROR
    System--> User: showError("Failed to unlock reward")
end
```

## User Views Leaderboard
### Diagram:
<img width="717" alt="Ekran Resmi 2025-04-06 12 10 27" src="https://github.com/user-attachments/assets/484fbca2-967a-4de0-be0d-c2cb00e5505d" />

### Code:
```plantuml
title User Views Leaderboard

User->System: viewLeaderboard(type, timeframe)
alt LEADERBOARD AVAILABLE
    System->System: filterLeaderboard(type, timeframe)
    System->System: retrieveUserBadges(userID)
    System--> User: displayLeaderboardData(data)
else NO DATA
    System--> User: showMessage("No leaderboard data available")
else DATABASE ERROR
    System--> User: showError("Failed to load leaderboard")
end

```
## User Views Progress Reports
### Diagram:
<img width="667" alt="Ekran Resmi 2025-04-06 12 12 06" src="https://github.com/user-attachments/assets/0e16e7d4-972b-4a7e-9491-b4aee3631d34" />

### Code:
```plantuml
title User Views Progress Reports

User->System: viewProgressReports()
alt DATA AVAILABLE
    System->System: retrieveAchievements(userID)
    System->System: retrieveBadges(userID)
    System->System: retrieveVirtualRewards(userID)
    :System--> :User: displayProgressReport(data)
else NO DATA
    System--> User: showMessage("No progress data available")
else DATABASE ERROR
    System--> User: showError("Failed to load progress report")
end

```