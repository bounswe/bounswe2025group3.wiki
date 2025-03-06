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

### 1.1 User & Account Requirements

#### 1.1.1 User Requirements

1.1.1.1 There shall be 3 user roles in the platform:
  * Admin: Application owner<br>
  * User: Regular user who interacts with the platform<br>
  * Moderator: Reviews flagged content when inappropriate actions are reported

1.1.1.2 Users shall be able to create an account.<br>
1.1.1.3 Users shall be able to sign up and log in (with username and/or email, password).<br>
1.1.1.4 Users shall be able to display their profiles.<br>
1.1.1.5 Users shall be able to enable or disable notifications.<br>
1.1.1.6 Users shall log in using a username (which must be unique). Other users shall be able to see their username.<br>
1.1.1.7 Users shall be able to set their own passwords with no strict complexity rules.<br>
1.1.1.8 Users shall have a profile picture.<br>
1.1.1.9 Users shall be able to log in via email.<br>
1.1.1.10 Users should be able to log in via Google (optional).<br>
1.1.1.11 Users shall be able to reset their password ("Forgot Password" feature).

#### 1.1.2 Account Management Requirements

1.1.2.1 Account shall be able to keep user name.<br>
1.1.2.2 Account shall be able to keep e-mail address for login and notifications.<br>
1.1.2.3 Account shall store a password.<br>
1.1.2.4 Account shall be able to store the user's location.<br>
1.1.2.5 Account shall allow users to upload a profile picture.<br>
1.1.2.6 Account should have name and surname fields.<br>
1.1.2.7 Account should allow users to add a bio/short description.<br>
1.1.2.8 Account shall provide an option to delete/inactive/active the account.

### 1.2 Waste Tracking Requirements

#### 1.2.1 Waste Logging Requirements

1.2.1.1 Users shall be able to manually enter waste details.<br>
1.2.1.2 Waste details shall include "date of disposal" and users shall be able to enter date of disposal.<br>
1.2.1.3 Waste details shall include "waste category/type (plastic, food, electronic, etc.)" and users shall be able to choose waste category.<br>
1.2.1.4 Waste details shall include "quantity (weight, volume, or item count)" and users shall be able to choose quantity (scoring system and metrics will be determined according to waste category and quantity details combinedly. we should determine the score of every category&quantity.).<br>
1.2.1.5 Waste details should include "location (optional)" and users should be able to enter location.<br>
1.2.1.6 Users should be able to upload a photo of their waste for confirmation and controlling purposes.

#### 1.2.2 Waste Tracking System Requirements

1.2.2.1 The system shall categorize waste into the waste categories.<br>
1.2.2.2 The system shall include waste categories like recyclable waste (plastic (bottles etc.), paper (newspapers, books etc.), glass (bottles, jars etc.), metal (cans, aluminum foil) etc.), organic waste (food scraps (fruits, vegetables, leftovers etc. ), yard waste compostable materials (leaves, grass etc.)), hazardous waste (electronics (old phones, old computers etc.), batteries (batteries, chargers etc.), medical waste (expired medicine, syringes etc.), chemicals (paint, cleaning supplies etc.)), non-recyclable waste (mixed waste, non-recyclable plastics).<br>
1.2.2.3 The system should allow users to request custom waste categories based on their needs and admin should categorize this waste and admin should determine scoring and metrics of this waste.<br>
1.2.2.4 The system shall keep track of waste logs and update the user goals accordingly.

#### 1.2.3 Waste Reduction Suggestion Requirements

1.2.3.1 The system should provide suggested actions to help users reduce their waste based on logged waste data.<br>
1.2.3.2 The system should link waste reduction suggestions to relevant community challenges, eco-friendly product recommendations as alternatives.

### 1.3 Goal Setting and Achieving Waste Reduction Requirements

#### 1.3.1 Goal Setting Requirements

1.3.1.1 Users shall be able to set personal waste reduction goals based on waste type (reduce plastic, food waste, electronic waste, etc.), time frame (daily, weekly, monthly, yearly etc.), reduction target (measured in weight, volume, item count, percentage etc.).<br>
1.3.1.2 The system shall offer predefined goal templates for quick selection or users should have predefined goal templates, such as: "reduce plastic waste by 20% this month", "avoid food waste for 7 days", "recycle at least 5 kg of paper this month".<br>
1.3.1.3 Users should be able to create custom goals instead of using predefined templates.<br>
1.3.1.4 Users shall be able to update or adjust their goals after setting them.

#### 1.3.2 Achieving Waste Reduction Requirements

1.3.2.1 Users shall be able to track progress toward their set goals or the system shall automatically track progress toward set goals based on logged waste data.<br>
1.3.2.2 Users should be able to compare their current progress with past performance or the system should allow users to compare progress with previous periods.

### 1.4 Tips and Recommendations Requirements

#### 1.4.1 Tips Requirements

1.4.1.1 The system should allow users to access a database of eco-friendly tips ("Use reusable shopping bags instead of plastic bags" etc.).<br>
1.4.1.2 The system shall categorize tips by sustainability topic, such as: waste reduction ("Try composting your food waste" etc.), energy saving ("Unplug devices when not in use" etc.), water conservation ("Fix leaks to save water" etc.).<br>
1.4.1.3 The system shall allow users to search for specific tips using keywords.<br>
1.4.1.4 The system should allow users to save or favorite tips for later use.<br>
1.4.1.5 The system should allow users to submit their own sustainability tips for others to see.<br>
1.4.1.6 The system should display trending or most-liked tips to encourage engagement.<br>
1.4.1.7 The system shall allow users to share tips with friends or in community challenges.<br>
1.4.1.8 The system should reward users for contributing valuable tips (leaderboard points etc.).

#### 1.4.2 Recommendations Requirements

1.4.2.1 The system should personalize tip recommendations based on user waste tracking data (if a user logs a lot of plastic waste, they get tips on plastic reduction etc.).<br>
1.4.2.2 The system shall provide recommendations for eco-friendly alternatives to common waste-generating products, such as: cloth bags instead of plastic bags etc.<br>
1.4.2.3 The system shall allow users to share eco-friendly product recommendations with friends or in community challenges.

### 1.5 Challenge and Activity Tracking Requirements

#### 1.5.1 Challenge Requirements

1.5.1.1 Users shall be able to join sustainability challenges.<br>
1.5.1.2 Users should be able to create their own custom challenges, including: challenge name ("Plastic-Free Week Challenge" etc.), challenge description (rules, duration, objectives etc.), challenge goal ("Reduce food waste by 50% in 1 month" etc.), entry requirements (individual, team-based, open to all etc.).<br>
1.5.1.3 The system should provide predefined challenges.<br>
1.5.1.4 Users shall be able to track their progress toward challenge goals.<br>
1.5.1.5 Users shall be able to exit a challenge before it ends.<br>
1.5.1.6 Users shall form or join teams (e.g., "Istanbul University") to participate in group challenges.<br>
1.5.1.7 The system should allow organizations, schools, or businesses to create and manage group challenges.<br>
1.5.1.8 The system should encourage friendly competition by allowing users to challenge friends.

#### 1.5.2 Activity Tracking Requirements

1.5.2.1 Users shall be able to track sustainable activities like walking or biking.<br>
1.5.2.2 The system can get data directly from APIs like Apple Health or Google Fit.

### 1.6 Leaderboard, Data Visualization, Achievements and Rewards Requirements

#### 1.6.1 Leaderboard Requirements

1.6.1.1 The system shall provide a leaderboard to display rankings based on challenge performance.<br>
1.6.1.2 The system shall support different leaderboard views: (individual rankings, team rankings etc.).<br>
1.6.1.3 The system should allow users to filter the leaderboard by timeframe (daily, weekly, monthly).<br>
1.6.1.4 Team progress shall be displayed on a public leaderboard with filters for institution type, or region.<br>
1.6.1.5 The scoring system shall incentivize not just the quantity, but regularity of users' waste reduction activities (Bonus 20% points for consistent participation suggested).

#### 1.6.2 Data Visualization Requirements

1.6.2.1 The system shall provide visual progress indicators, such as: progress bars, weekly/monthly charts, percentage of goal completion.<br>
1.6.2.2 The system shall develop weekly reports that demonstrate changes of actions like increasing or decreasing in recession.

#### 1.6.3 Achievements and Rewards Requirements

1.6.3.1 The system shall provide badges or achievements for completing sustainability challenges.<br>
1.6.3.2 The system shall allow users to earn points for sustainable actions.<br>
1.6.3.3 The platform shall offer rewards.

### 1.7 System Requirements

#### 1.7.1 Authentication Requirements

1.7.1.1 System shall be able to authenticate login trials according to the credentials.

#### 1.7.2 Notification Requirements

1.7.2.1 The system should send reminders to users when they are falling behind their goals.<br>
1.7.2.2 The system should send motivational messages when users achieve milestones ("Great job! You've reduced 5 kg of waste!" etc.).  

## 2. Non-Functional Requirements

### 2.1 Performance & Scalability Requirements

#### 2.1.1 Performance Requirements

2.1.1.1 The system shall support at least 10,000 concurrent users without performance degradation.<br>
2.1.1.2 The response time shall not exceed 2 seconds for 95% of user requests.<br>
2.1.1.3 The platform shall process waste logging data within 1 second after submission.<br>
2.1.1.4 The leaderboard updates shall not exceed a delay of 5 seconds after a user logs waste.

#### 2.1.2 Scalability Requirements

2.1.2.1 The system should be able to scale horizontally to support future growth in users and data.<br>

### 2.2 Security & Compliance Requirements

#### 2.2.1 Security Requirements

2.2.1.1 The platform shall use OAuth 2.0 or similar authentication protocols for secure login.<br>
2.2.1.2 User passwords shall be encrypted using industry-standard encryption methods (e.g., bcrypt, AES-256).<br>
2.2.1.3 Multi-Factor Authentication (MFA) should be supported for additional security.<br>
2.2.1.4 The system shall log all authentication attempts and access requests for security monitoring.<br>
2.2.1.5 The platform shall automatically log out users after 30 minutes of inactivity.

#### 2.2.2 Compliance Requirements

2.2.2.1 The platform shall comply with GDPR/KVKK regulations to ensure user data privacy.<br>
2.2.2.2 User data shall be anonymized before being used for analytics or research purposes.<br>
2.2.2.3 The platform shall allow users to request data deletion in compliance with GDPR/KVKK.

### 2.3 Availability & Reliability Requirements

#### 2.3.1 Availability Requirements

2.3.1.1 The system shall maintain at least 99.9% uptime per month.<br>
2.3.1.2 The system shall provide real-time status updates in case of downtime or maintenance.

#### 2.3.2 Reliability Requirements

2.3.2.1 In case of a system failure, the platform shall recover within 5 minutes using backup servers.<br>
2.3.2.2 Data backups shall be taken every 12 hours and stored in a secure, redundant location.

### 2.4 Support & Compatibility Requirements

#### 2.4.1 Platform Support Requirements

2.4.1.1 The platform shall be accessible via modern web browsers (Chrome, Firefox, Safari, Edge).<br>
2.4.1.2 The mobile application shall be available on Android (API level 23+) and iOS (iOS 12+).

#### 2.4.2 Compatibility Requirements

2.4.2.1 The system should have a responsive design, ensuring seamless experience across devices.<br>
2.4.2.2 The system shall support integration with third-party authentication services (e.g., Google, Apple login).

### 2.5 Usability & User Experience Requirements

#### 2.5.1 Usability Requirements

2.5.1.1 The system shall provide an intuitive UI, ensuring users can complete core actions within 3 clicks.<br>
2.5.1.2 The onboarding process shall not take longer than 2 minutes for a new user.

#### 2.5.2 Accessibility Requirements

2.5.2.1 The system shall support accessibility standards (WCAG 2.1) for inclusive design.<br>
2.5.2.2 Users shall receive visual feedback (e.g., animations, progress bars) for their actions.

## Elicitation Questions

The following questions need further clarification:

1. What user roles the platform will have (general users, admins, moderators etc.)? And what differences will be among them?
Admin,Users,Moderators(examines reported cancelled comments)

2. What are the attributes of a regular user profile? Is real name and surname necessary? Should user name be unique? Will there be an option for profile photo?
No need to have name,surname could be anonymous, usernames are unique,profile picture option
3. Should users be able to sign up with email, social media or with any other info?
     -email field required , forgot my password
4. Should there be minimum security requirements for password? what are they?
     -we could decide min characters,secure
5. Should account keep user location? will there be location-based challenges (neighborhood, city, school/university, workplace etc.)?
     -manual entry for location 
6. What waste categories should be supported for tracking?
  -plastic paper battery medicine waste, oil
7. How should we remind or motivate users log their waste, and what methods should be available for logging (manual entry, barcode scan, etc.)?
-manual entry of waste for most popular waste types, accumulating the badges and the good deed amount
8. How should leaderboards be like?
    -with periodic resets every type of waste has its own leaderboard for each city ,rewarded with badge
9. What should be in visual progress reports?
     -pie charts on types of wastes reduced monthly,bar charts on different months
10. How can we ensure fairness in competitions (what if the data is not provable/hard to prove)?
   * Maybe we can use steps from health apps to monitor or logs from local donation centers (then what is the geographical scale of this?)
   * Maybe we can create physical pop-up competitions as well
11. What info should we get and protect from the user for waste tracking and competition results?
11. What are the most efficient ads for eco-friendly recommendations?
13. Which metric(s) resonate most with users? Should they toggle between options (CO2 vs. water)?
14. How much accuracy is enough?
15. How should the system balance weight between quantity and regularity? (e.g., 80% quantity, 20% regularity)
16. How to prevent users from logging trivial actions just to maintain streaks?
17. Who is responsible for opening such groups?
18. How will participation be permitted?
19. Are we responsible for checking accuracy and honesty?
20. Will there be a products tab? Are other users able to see another specific user's recommendations?
21. Are they going to be basic graphs and charts?
22. What will these leaderboards be based on?
23. Are those challenges in daily, weekly or monthly basis?
-challenges created by users, creating a challenge :what type of waste,for how long,participants but challange points are fixed
24. Is the ranking system based on an XP-like points or a real quantity?
25. Should users be able to exchange points for real-world rewards? If so, what kind of rewards?
26. Will there be marketplace or system where users can "spend" points on tangible rewards?
- we donated this much accounting for your recycle
27. Scoring system and metrics will be determined according to waste category and quantity details combinedly. How we should determine the score of every category&quantity?
28. What are the non-functional requirements the customer wants?

## Scenarios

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
