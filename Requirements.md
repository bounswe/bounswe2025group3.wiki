# Project Requirements

## Glossary

**User**: A person who uses the Zero Waste Challenge application.  
**Registered User**: A user who has created an account on the application.  
**Waste Tracking**: The process of logging and monitoring waste produced by users.  
**Challenge**: A time-limited competition focused on waste reduction goals.  
**Leaderboard**: A ranking system displaying users based on their waste reduction achievements.  
**Sustainable Action**: Any action that contributes to waste reduction or environmental conservation.  
**Waste Category**: Classification of waste items (plastic, glass, organic, etc.).  
**Goal**: A target set by users to reduce waste in a specific category within a timeframe.  
**Eco-friendly Product**: Products that are designed to have minimal negative impact on the environment.  
**Badge**: Digital awards given to users for achieving sustainability milestones.  

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Account Management Requirements

1.1.1.1 Users shall be able to sign up and log in (with email, password, username).  
1.1.1.2 Users shall be able to display their profiles.  
1.1.1.3 Users shall be able to enable or disable notifications.  

#### 1.1.2 Waste Tracking Requirements

1.1.2.1 Users shall be able to manually enter waste details.  
1.1.2.2 Waste details shall include "date of disposal" and users shall be able to enter date of disposal.  
1.1.2.3 Waste details shall include "waste category/type (plastic, food, electronic, etc.)" and users shall be able to choose waste category.  
1.1.2.4 Waste details shall include "quantity (weight, volume, or item count)" and users shall be able to choose quantity.  
1.1.2.5 Waste details should include "location (optional)" and users should be able to enter location.  
1.1.2.6 Users should be able to upload a photo of their waste for confirmation and controlling purposes.  

#### 1.1.3 Goal Setting Requirements

1.1.3.1 Users shall be able to set personal waste reduction goals based on waste type (reduce plastic, food waste, electronic waste, etc.), time frame (daily, weekly, monthly, yearly etc.), reduction target (measured in weight, volume, item count, percentage etc.).  
1.1.3.2 The system shall offer predefined goal templates for quick selection or users should have predefined goal templates, such as: "reduce plastic waste by 20% this month", "avoid food waste for 7 days", "recycle at least 5 kg of paper this month".  
1.1.3.3 Users should be able to create custom goals instead of using predefined templates.  
1.1.3.4 Users shall be able to track progress toward their set goals or the system shall automatically track progress toward set goals based on logged waste data.  
1.1.3.5 Users shall be able to update or adjust their goals after setting them.  
1.1.3.6 Users should be able to compare their current progress with past performance or the system should allow users to compare progress with previous periods.  

#### 1.1.4 Tips and Recommendations Requirements

1.1.4.1 The system should allow users to access a database of eco-friendly tips ("Use reusable shopping bags instead of plastic bags" etc.).  
1.1.4.2 The system shall categorize tips by sustainability topic, such as: waste reduction ("Try composting your food waste" etc.), energy saving ("Unplug devices when not in use" etc.), water conservation ("Fix leaks to save water" etc.).  
1.1.4.3 The system shall allow users to search for specific tips using keywords.  
1.1.4.4 The system should allow users to save or favorite tips for later use.  
1.1.4.5 The system should allow users to submit their own sustainability tips for others to see.  
1.1.4.6 The system should display trending or most-liked tips to encourage engagement.  
1.1.4.7 The system should personalize tip recommendations based on user waste tracking data (if a user logs a lot of plastic waste, they get tips on plastic reduction etc.).  
1.1.4.8 The system shall provide recommendations for eco-friendly alternatives to common waste-generating products, such as: cloth bags instead of plastic bags etc.  
1.1.4.9 The system shall allow users to share tips and eco-friendly product recommendations with friends or in community challenges.  
1.1.4.10 The system should reward users for contributing valuable tips (leaderboard points etc.).  

#### 1.1.5 Challenge Requirements

1.1.5.1 Users shall be able to join sustainability challenges.  
1.1.5.2 Users should be able to create their own custom challenges, including: challenge name ("Plastic-Free Week Challenge" etc.), challenge description (rules, duration, objectives etc.), challenge goal ("Reduce food waste by 50% in 1 month" etc.), entry requirements (individual, team-based, open to all etc.).  
1.1.5.3 The system should provide predefined challenges.  
1.1.5.4 Users shall be able to track their progress toward challenge goals.  
1.1.5.5 Users shall be able to exit a challenge before it ends.  
1.1.5.6 Users shall form or join teams (e.g., "Istanbul University") to participate in group challenges.  
1.1.5.7 The system should allow organizations, schools, or businesses to create and manage group challenges.  
1.1.5.8 The system should encourage friendly competition by allowing users to challenge friends.  

#### 1.1.6 Activity Tracking Requirements

1.1.6.1 Users shall be able to track sustainable activities like walking or biking.  
1.1.6.2 The system can get data directly from APIs like Apple Health or Google Fit.  

### 1.2 System Requirements

#### 1.2.1 Authentication Requirements

1.2.1.1 System shall be able to authenticate login trials according to the credentials.  

#### 1.2.2 Waste Tracking System Requirements

1.2.2.1 The system shall categorize waste into the waste categories.  
1.2.2.2 System shall include waste categories like recyclable waste (plastic (bottles etc.), paper (newspapers, books etc.), glass (bottles, jars etc.), metal (cans, aluminum foil) etc.), organic waste (food scraps (fruits, vegetables, leftovers etc.), yard waste compostable materials (leaves, grass etc.)), hazardous waste (electronics (old phones, old computers etc.), batteries (batteries, chargers etc.), medical waste (expired medicine, syringes etc.), chemicals (paint, cleaning supplies etc.)), non-recyclable waste (mixed waste, non-recyclable plastics).  
1.2.2.3 The system should allow users to request custom waste categories based on their needs and admin should categorize this waste and admin should determine scoring and metrics of this waste.  
1.2.2.4 The system shall keep track of waste logs and update the user goals accordingly.  
1.2.2.5 The system should provide suggested actions to help users reduce their waste based on logged waste data.  
1.2.2.6 The system should link waste reduction suggestions to relevant community challenges, eco-friendly product recommendations as alternatives.  

#### 1.2.3 Notification Requirements

1.2.3.1 The system should send reminders to users when they are falling behind their goals.  
1.2.3.2 The system should send motivational messages when users achieve milestones ("Great job! You've reduced 5 kg of waste!" etc.).  

#### 1.2.4 Leaderboard Requirements

1.2.4.1 The system shall provide a leaderboard to display rankings based on challenge performance.  
1.2.4.2 The system shall support different leaderboard views: (individual rankings, team rankings etc.).  
1.2.4.3 The system should allow users to filter the leaderboard by timeframe (daily, weekly, monthly).  
1.2.4.4 Team progress shall be displayed on a public leaderboard with filters for institution type, or region.  
1.2.4.5 The scoring system shall incentivize not just the quantity, but regularity of users' waste reduction activities. (Bonus 20% points for consistent participation suggested)  

#### 1.2.5 Achievements and Rewards Requirements

1.2.5.1 The system shall provide badges or achievements for completing sustainability challenges.  
1.2.5.2 The system shall allow users to earn points for sustainable actions.  

#### 1.2.6 Data Visualization Requirements

1.2.6.1 The system shall provide visual progress indicators, such as: progress bars, weekly/monthly charts, percentage of goal completion.  
1.2.6.2 The system shall develop weekly reports that demonstrate changes of actions like increasing or decreasing in recession.  

## 2. Elicitation Questions

The following questions need further clarification:

1. What waste categories should be supported for tracking?
2. How should we remind or motivate users log their waste, and what methods should be available for logging (manual entry, barcode scan, etc.)?
3. How should leaderboards be like?
4. What should be in visual progress reports?
5. How can we ensure fairness in competitions (what if the data is not provable/hard to prove)?
   - Maybe we can use steps from health apps to monitor or logs from local donation centers (then what is the geographical scale of this?)
   - Maybe we can create physical pop-up competitions as well
6. What info should we get and protect from the user for waste tracking and competition results?
7. What are the most efficient ads for eco-friendly recommendations?
8. Which metric(s) resonate most with users? Should they toggle between options (CO2 vs. water)?
9. How much accuracy is enough?
10. How should the system balance weight between quantity and regularity? (e.g., 80% quantity, 20% regularity)
11. How to prevent users from logging trivial actions just to maintain streaks?
12. Who is responsible for opening such groups?
13. How will participation be permitted?
14. Are we responsible for checking accuracy and honesty?
15. Will there be a products tab? Are other users able to see another specific user's recommendations?
16. Are they going to be basic graphs and charts?
17. What will these leaderboards be based on?
18. Are those challenges in daily, weekly or monthly basis?
19. Is the ranking system based on an XP-like points or a real quantity?
20. What are the attributes of a regular user profile? Is real name and surname necessary? Will there be an option for profile photo?

## 3. Scenarios

### Scenario 1: Student Reducing Plastic Waste

**User**: Maya, a 22-year-old university student concerned about plastic pollution

**Want**: Maya wants to reduce her plastic waste consumption and track her progress over time.

**System Facilitation**:
1. Maya downloads the Zero Waste Challenge app and creates an account.
2. She sets a personal goal to "Reduce plastic waste by 30% in 3 months."
3. Each day, Maya logs her plastic waste (e.g., "2 plastic water bottles" on Monday, "1 plastic food container" on Wednesday).
4. The app shows Maya a weekly chart comparing her current plastic consumption with her baseline.
5. After seeing she still uses too many plastic bottles, Maya browses the tips section and finds recommendations for reusable water bottles.
6. The app notifies Maya of a campus-wide "Plastic-Free Week Challenge" starting next week.
7. Maya joins the challenge and sees her rank on the university leaderboard as she reduces her plastic use.
8. At the end of three months, Maya receives a "Plastic Reducer" badge for meeting her 30% reduction goal.

### Scenario 2: Family Competing in Community Challenge

**User**: The Rodriguez family (parents and two children) wanting to reduce household waste

**Want**: The family wants to participate in a neighborhood sustainability challenge and learn how to reduce their overall waste.

**System Facilitation**:
1. Mr. Rodriguez creates a family team account in the Zero Waste Challenge app.
2. They join the "Green Neighborhood Challenge" which runs for 6 weeks.
3. Each family member tracks their personal waste (e.g., Mrs. Rodriguez logs "food waste: 1.2 kg" on Thursday, their son logs "paper waste: 5 sheets" on Monday).
4. The app combines their efforts into a family score and shows their position on the neighborhood leaderboard.
5. The Rodriguez family receives a notification that they're falling behind in the "food waste" category.
6. They browse the app's tips section and find meal planning strategies to reduce food waste.
7. By implementing these tips, they reduce their food waste by 40% in the following week.
8. The app awards them "Most Improved Family" badge, moving them up in the challenge rankings.
9. After the challenge ends, the app shows them their total waste reduction (75 kg) and suggests new sustainable habits to maintain their progress.

