##  User Tracks Sustainability Activity and Earns Points
### Diagram:
<img width="760" alt="Ekran Resmi 2025-04-06 12 06 13" src="https://github.com/user-attachments/assets/a431f572-7789-40fc-a4a0-b06873a71adc" />


Code:
title User Tracks Sustainable Activity and Earns Points

:User->:System: trackActivity(type, duration, score)
alt ACTIVITY VALID
    :System->:System: saveActivityData(type, duration, score)
    :System--> :User: updateTotalScore(score)
    :System--> :User: showConfirmation("Activity logged, points added")
else INVALID ACTIVITY
    :System--> :User: showError("Invalid activity data")
else DATABASE ERROR
    :System--> :User: showError("Failed to log activity")
end


<img width="830" alt="Ekran Resmi 2025-04-06 12 08 16" src="https://github.com/user-attachments/assets/eff720fa-dddd-4471-8c57-967a47b386b8" />
<img width="816" alt="Ekran Resmi 2025-04-06 12 09 42" src="https://github.com/user-attachments/assets/81798b65-7e2d-4a01-a191-3a27b33f4547" />
<img width="717" alt="Ekran Resmi 2025-04-06 12 10 27" src="https://github.com/user-attachments/assets/484fbca2-967a-4de0-be0d-c2cb00e5505d" />
<img width="667" alt="Ekran Resmi 2025-04-06 12 12 06" src="https://github.com/user-attachments/assets/0e16e7d4-972b-4a7e-9491-b4aee3631d34" />
