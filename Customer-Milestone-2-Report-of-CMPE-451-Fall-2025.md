## 1. Summary of Customer Feedback and Reflections

We showcased our project's previous release in the Demo 1 and got our feedbacks both verbally and written. Here is the summary of the feedback:

* #### The lack of incentives to log waste
We introduced badges to reward log wasting. Now, users will be encouraged to attend sustainability actions, in order to gain different badges.

* #### Inability to display previous logs and current performance, beyond the leaderboard
We developed a personal stats page. On this new page, users are able to inspect their personal performances with respect to different time-frames and also different waste categories. 

* #### Inadequate interaction between the users in the community
In addition to implementing events feature we showcased in the demo 1, we added a notification system to our application. Users will get notifications once an event in their city is created. We think this will be a chance to gather people in real-life, increasing the interaction inside the community. Also an event has features such as like and participate. 

* #### Not enough emphasize on sustainable actions
We now have a symbolic feature, that raises a forest of trees, proportional to your eco points. We think it realizes the importance of sustainable actions.

* #### Mobile deployment is down
Our mobile team ensured that apk file is running correctly and also dockerized their work.

* #### Requirements not numbered
In the latest milestone report, we fixed this by mentioning each requirement with the associated number.

* #### Planning
We tried to use our project roadmap more regularly. 

* #### Demo showcase could be more cohesive
We tried to come up with more linked scenarios. For instance, once the event notification comes, the demo continues with mobile team showing the events feature.


## 2. List and status of all the project deliverables

Done → ✅

Almost Done → 🔶

In Progress → 🔄

Not Done → ❌

### Project Deliverables – Status Table

| Deliverable                                   | Status |
|-----------------------------------------------|--------|
| Weekly reports                                |    ✅  |
| Meeting notes                                 |   ✅    |
| Milestone review                              |   ✅     |
| Individual contributions                      |    ✅    |
| Pre-release of software                       |   ✅    |
| Customer feedback summary                     |     ✅   |
| Evaluation of deliverables                    |     ✅   |
| Evaluation of tools and processes             |     ✅   |
| Requirements addressed in this milestone      |   ✅     |
| Planning and team process                     |     ✅   |
| Utilized standards                            |    ✅    |
| UX design                                      |     ✅   |
| Testing                                       |   ✅     |


## 3. Evaluation of the status of deliverables and its impact on your project plan (reflection)

We made several revisions based on the feedback we received. Our meeting notes and weekly reports remain unchanged and continue to follow the same templates. However, we updated the milestone review by numbering the requirements to improve clarity. In addition, our pre-release now includes a dockerized mobile component, as suggested. We also expanded our milestone report by adding new sections such as UX and Testing.

We strengthened our testing framework within both the development and design phases to ensure the application's security and correctness. Furthermore, we documented all measures taken to support accessibility and inclusivity. Finally, we rebuilt our project plan from scratch, using GitHub’s roadmap feature so that every issue is clearly visible within the project diagram.


## 4. Evaluation of Tools and Processes

We have used GitHub as the main platform for both communication and version control of code base. Additionally, we created a WhatsApp group at the beginning of the semester, to keep in touch with each other more easily. At the implementation stage, we created seperate WhatsApp groups for web, mobile and backend teams. We set meetings on Google Meet. 

As tech stack on implementation, we chose Django, React, Figma and Render. Below you will find evaluations of those, as well. 

### GitHub
We had managed Git much more efficiently this semester. Everyone knew how to create issues and edit the related pages. Also, since there wasn't much implementation done we didn't use the branching and pipeline much but everyone is more used to using Git now than ever before.
### WhatsApp

* We used Whatsapp as the main source of communication even though everyone was active in the group we could always improve on responsiveness to texts.

### Google Meet

* This year since the meetings were during the lab sessions we didn't use Google Meet that much but we only used it for a Client Meeting.
* We could set more team meetings, especially in the implementation part.
* We could set private meetings, in order to speed up the process. For example, to solve a bug, someone from backend and someone from frontend should have met on Google Meet.


### Figma
* We arrange some UI design here for different pages and share the links of them to show our team.
* We set in Figma our color codes, our structure of pages and harmony of different pages.

### React
* We can fastly manipulate css and js files and saw the difference we made instantaneously.
* We clustered different groups, pages in pur folder so all the team and other teams like backend, can easily understand how our project works.
 
### Render
* We deployed our project on Render, which provides a free tier both for backend and frontend. 

### Django
* On the backend, we used Django due to its robustness, built-in admin tools, and strong community support. 
* It allowed us to structure our API endpoints cleanly and integrate with external services such as Supabase for media handling. Django’s ORM also simplified database operations. Overall, Django proved reliable, scalable, and suitable for our project’s requirements.

### Swagger
* We integrated Swagger into our Django backend to generate API documentation. This significantly improved communication between frontend and backend teams since all endpoints and data structures were clearly visible and testable through an interactive UI. 

### Supabase (for Image Storage and Rendering)
* Supabase was used to store and serve images efficiently. It provided an easy-to-use interface, secure bucket storage, and fast CDN delivery. * Compared to storing images directly on the backend, Supabase simplified file management and reduced load on our Django server. Overall, it improved performance and reliability for media-related features.

The requirements addressed in this milestone

Provide progress according to requirements: being either not started, in progress, or completed (completed means all of the following: the feature is implemented, tested, documented, and deployed).

## 5. Requirements Addressed in This Milestone

This milestone focused heavily on **Interactivity**, **Engagement**, and **Inclusivity**. Below is the detailed status of the requirements, covering features completed in Milestone 1, new features in Milestone 2, and those remaining for the final release. The table below details the status of requirements. We have added a **"Needs Refinement"** note for features that are technically implemented but require UI/UX changes based on the presentation feedback.

**Legend:**
* ✅ **Completed:** Implemented, tested, and deployed.
* ⚠️ **Completed (Needs Refinement):** Functional, but UI/UX needs update based on feedback.
* 🔄 **In Progress:** Started but not yet fully deployed or requires refinement.
* ❌ **Not Started:** Scheduled for the next milestone.

### 1. Personal Statistics & Data Visualization

* **1.6.2 Data Visualization Requirements**
    * ✅ **1.6.2.1 Impact View:** Implemented a "Personal Stats" page that aggregates user data. Personal Stats page is active.
    * ⚠️ **1.6.2.2 Progress Reports (Charts):**
        * **Bar Chart:** Displays "Weekly Activity Trend" showing points earned vs. items logged over time (Daily/Weekly/Monthly/Yearly filtering implemented).
        * **Pie Chart:** Displays "Impact Breakdown" showing the distribution of waste types (e.g., Plastic vs. Paper).

    * *Status:* Bar chart displays history, but combines Points/Items.
    * *Action Plan:* Split into "Points History" and "Items Logged History" charts. Differentiate colors for item types.
* **1.6.3 Achievements and Rewards Requirements**
    * ✅ **1.6.3.3 Eco-Forest:** Implemented a visual representation where users earn virtual trees based on their total score (1 Tree = 500 Points).
    * ⚠️ **1.6.3.7 Score-Based Rewards:** Implemented logic to calculate user "Tiers" (e.g., Eco Explorer, Planet Guardian) based on total points.
    * *Status:* Tiers exist in code, but the UI only shows the current badge name.
    * *Action Plan:* Add a "Level Progress Bar" (e.g., "265/500 Points to next level"). Add decimal/comma formatting for large numbers.
    * ⚠️ **1.6.3.9 Badge System:** Implemented the backend and frontend logic for badges such as "Green Starter" (First Log), "Plastic Buster" (10kg Plastic), and "Sustainability Streak".
    * *Status:* Badges are earned logic-wise.
    * *Action Plan:* Implement **Immediate Feedback** (Pop-up/Toast) when a badge is earned during logging.
### 2. Events Management System
* ✅ **1.8.1 Event Creation:**
    * Backend: Endpoints created for posting events with title, description, date, and location.
    * Frontend/Mobile: Forms implemented for users to create events.
    * Media: **Image Upload** feature integrated using Supabase for event photos.
* ✅ **1.8.2 Event Display:**
    * List view created to show upcoming and active events.
    * Details page implemented showing participants, location, and description.
* ✅ **1.8.3 Event Interaction:**
    * "Participate" button implemented to track attendees.
    * "Like" functionality added for community engagement.
* ⚠️ **1.8.4 Event Notification:**
    * Implemented a system where users receive notifications for new events created in their specific city.
    * *Status:* Notifications are received.
    * *Action Plan:* Make notifications richer (include Event Date/Location in the alert body).
### 3. Accessibility & Internationalization (W3C Standards)
* ✅ **2.5.4 Internationalization (i18n):**
    * Full support for **English (en)** and **Turkish (tr)** added to both Web and Mobile platforms.
    * All hardcoded strings extracted to JSON resource files.
* ✅ **2.5.3 Inclusive Design:**
    * **Color Modes:** Implemented a "High Contrast / Blue" theme alongside the standard "Green" theme to support users with color vision deficiencies.

### 4. Core Feature Enhancements (Mobile & Web)
* ✅ **1.2.1 Waste Logging (Photo Upload):** Users can now attach photos to their waste logs on the Mobile App, fulfilling the feedback to make logging a "memory-making" experience.
* 🔄 **1.2.2 Sub-Categorization:**
    * *Status:* Basic categories exist.
    * *Action Plan:* Expand categories (e.g., split "Batteries" into 9V, Phone, etc.) to show granular impact.


### 5. Previous Milestone (M1) Status Update
* ✅ **1.1 User & Account Management:** Registration, Login, Profile display, and Terms & Conditions consent are fully operational.
* ✅ **1.2 Waste Tracking:** Core logging and scoring logic established.
* ✅ **1.3 Goal Management:** Setting and tracking personal goals is functional.
* ✅ **1.6.1 Leaderboard:** Global leaderboard is active and deployed.
* ✅ **1.4 Tips and Recommendations:** Homepage blog/tips section is active.

### 6. Pending / In Progress Requirements (For Milestone 3)
* 🔄 **1.2.1.5 Location Tracking (Geolocation):** Currently, location is selected via dropdowns. Improvement is planned for the next phase to suggest nearby bins/events.
* 🔄 **1.5.1.6 Team Challenges:** Basic challenges exist, but improvement is planned in competition logic.
* 🔄 **2.5.5 Community Feedback/Reporting:** The "Blacklist" mechanism and full UI for users to report malicious content or suggest features is planned.
* ❌ **1.1.3 / 1.1.4 Advanced Admin & Moderator Tools:** While backend permissions exist, dedicated dashboards for advanced moderation (banning, detailed report review) are scheduled for the final release.


## 6. Planning and Team Process

### Summary of Project Progress (Milestone 1 to Milestone 2)
Milestone 2 saw significant advancements in both core feature implementation and technical stability. The Events & Community feature set is now functional, including a robust Functional Notification System utilizing Django Signals and frontend polling to deliver immediate, localized alerts to users whenever a new event is created in their city. Furthermore, we enabled image/photo uploads for all new events. In the User Stats domain, we successfully implemented core graphical statistics, including charts tracking the number of items logged and total points gained. This ties directly into our Gamification efforts, where we implemented the automatic "Green Starter" badge for the first waste log, alongside two additional badges.

### Planning and Team Process
The successful completion of Milestone 2 deliverables provides a solid foundation for the final phases. Our reflection indicates that while core logic is sound, the upcoming focus must shift to visual polish, data clarity, and mobile service integration to meet the final user experience goals. Our final project plan is structured around two remaining phases:
- Visualization, Mobile & Compliance: We will address feedback by splitting the user statistics graph into two distinct charts to clearly show item logging gains separate from point gains. The mobile application will gain active location tracking capabilities to present options relevant to the user's active region, such as nearby recycling bins and local events. We will introduce a new content element featuring 'Did You Know?' helpful and weird facts to enhance user education.
- Finalization & Documentation: We will implement the 'Progress Documentation' feature, exemplified by the "transformation of CMPE building" scenario, and finalize all existing documentation. We will proive a clean Docker deployment.

Go to project plan [here:](https://github.com/orgs/bounswe/projects/124)
<img width="924" height="467" alt="image" src="https://github.com/user-attachments/assets/085dbeb9-80d9-415e-940d-0bad79afe02b" />


## 7. Utilized Standards 

### 7.1. Completed Enhancements
The following features have been successfully implemented or verified.

#### **Web Content Accessibility Guidelines (WCAG) 2.1 AA**
- **Keyboard Navigation:** Verified full support for keyboard-only navigation.
- **Color Contrast:** Implemented a color-blind friendly theme to ensure sufficient contrast.
- **Theme Switching:** Added a user interface option to switch between standard and accessible themes.

#### **Internationalization (i18n) Standards**
- **Standard Tags:** Applied standard language tags (BCP 47) to the codebase.
- **Translation:** Implemented a Turkish-English translation option for all static text elements.

---

### 7.2. Pending Actions (To Be Done)
The following requirements are currently outstanding.

#### **Web Content Accessibility Guidelines (WCAG) 2.1 AA**
- [ ] **Text Alternatives:** Provide text alternatives (alt text, transcripts) for all non-text content.
- [ ] **Scalable Text:** Ensure text can be resized (zoom) without loss of content or function.
- [ ] **Consistent Navigation:** Review and ensure navigation patterns are predictable across the application.
- [ ] **Assistive Technologies:** Verify full compatibility with screen readers and other assistive tools.

#### **Activity Streams 2.0**
- [ ] **Standardized Format:** Refactor data to represent user activities in the Activity Streams 2.0 JSON-LD format.
- [ ] **Interoperability:** Enable data portability to allow import/export of activity data.
- [ ] **Social Engagement:** Implement features for activity feeds, sharing, and reactions.

#### **Internationalization (i18n) Standards**
- [ ] **RTL Support:** Add support for Right-to-Left scripts (e.g., Arabic, Hebrew).
- [ ] **Locale Formats:** Apply locale-appropriate formatting for dates, numbers, and currencies (dynamic based on selection).

---

### 7.3. Status Summary

| Standard | Status | Notes |
| :--- | :--- | :--- |
| **WCAG 2.1 AA** | 🟡 **Partial** | Contrast and Navigation done. Text scaling and Alt text pending. |
| **Activity Streams 2.0** | 🔴 **Pending** | Full implementation required. |
| **i18n Standards** | 🟡 **Partial** | Static text translation done. Dynamic formatting pending. |


## 8. UX Design

### 8.1 Use Case
Veli, 27 years old, living in Ankara, who does not know English and wants to keep track of his recycled items, while also being keen on attending sustainability events; comes to home after a busy work day.

* Veli opens the website and surfs through the home page. Switches language to TR.
* He reads facts about sustainability. He likes what he saw and decides to go on.
* He registers and logs in for the first time.
* He thinks the light mode is eye-straining after all the hours on PC. He switches to the dark mode.
* He navigates to see waste log part. He logs the batteries he logged this morning, and uploads the photo.
* After logging, he wonders how this affected his performance. He checks his performance graph on daily-basis and also sees his newly earned badges.
* He receives a notification saying that an event is created in Ankara. He navigates to events page. He is interested in this event but he also wants to remain anonymous. He hits the participation button.

### 8.2 Analysis

#### Accessibility
Large buttons, high-contrast color schemes, and simple layouts help users with low vision or color blindness record waste without confusion. In the use case above, Veli used dark-theme, although he is not color blind, due to eye fatigue. Additionally, people can navigate through the website only using keyboard, which can be helpful for people with limited motor abilities. 

#### Inclusivity
Like Veli, people without English proficiency can choose between languages. Icons and simple labels make the interface usable even for people with limited literacy. We thought being able to upload a photo is also a plus in this aspect. Also, we have a mobile app so that people without a personal computer can easily access to Greener. 

#### Ethical Considerations
While Veli registers, he accepts a consent form to make sure that he is aware of the data usage of ours. Moreover, this app is not age limited and also we want our community to be respectful. Therefore, we introduced a blacklist mechanism to avoid abusive content (in test stage). Veli will not see any annoying content in our website. The events uses anonymization and optional participation, avoiding competitive stress for users who prefer a more private experience, like Veli. 

## 9. Testing

#### Unit Tests
In order to ensure that our users do not experience any unintended behaviour, we had our own policy as the developers. Inspired by the test driven development policy, although not directly implemented, backend team ensured that each Django application had a tests folder, filled with **unit tests**. For each _active app_, one can see the test files under backend/apps/<app-name>/tests folder in our repo. Additionally, our frontend team created a tests folder under frontentd/src/. 

We actively checked the test coverage rate of our system. Currently, the coverage rate is %68. Out of 50+ tests, we have 2 failed tests, on which we are working to fix. 

An example test file is shown below: <br/>
<img width="915" height="759" alt="Screenshot 2025-11-28 at 11 12 50" src="https://github.com/user-attachments/assets/1a1f7086-2616-4b8b-8aa4-684d35b74576" />

While writing and running our unit tests, we focused on the features that tend to have logical bugs or that can be repeatedly used so that the functionality is threatened. An instance for that is the participation feature of events, displayed above. We thought that the user can repeatedly press the participate button in a short span of time and we needed to make sure it is still functional in this situations. Our backend and frontend tests ensured that participation count remains valid in this situations, while also the user experience is not affected negatively, due to the rapid requests. 

#### Integration Tests
Unit tests were not the only type of tests we used during the development. Utilizing Postman and its collection features, we make sure that specific workflows work as intended, forming our **integration tests**. Especially features that trigger different components of the system, such as notification upon an event creation in the same city, were tested in this way. The example workflow for this case:
* login&authorize -> create event 
* register -> login&authorize -> get notifications -> read notifications <br/>


Thus, we use integration tests to ensure that our components, including different API endpoints and database tables, work coherently. Since they may include many various Django applications, we thought that integration tests should be done without an automated code. We also decided on the workflows to be tried, so that we can re-run the tests and see the same results. 


#### E2E Tests
Although Postman allowed us to examine our service and database functionalities, the design and frontend should have been tested at work, as well. To do this, we make use of **E2E tests**, which cover all the features on the fly. We asked for help from our friends, to act as a test-user and try the website and mobile application. Other than that, we tried our own scenarios, to check they really work as planned. <br/>
In this test type, we focused on the overall functionality together. For example, we tried to log in, create a goal, waste a related goal, respectively. We aimed to test, whether the website is accurate, as always. However, the most important part of E2E test was to see if our system runs fast enough in action. If logging a new waste takes more than 3 seconds, it would be a failure, due to its affect on possible users. 


#### UI/UX Tests
Our frontend team also worked really hard to be certain on design aspect of the project. They made sure that the **user interface** is usable with ease and is bug-free. They made sure that pages are readable, colours and texts are visible. They specifically looked for cases, where the pages might be disrupted. For example they created many events and checked whether it is a problem for the user interface. They sent notifications to see if the user experience is affected by multiple notifications showing up in the right corner. 


In addition to coherent flow of the usage, we took measures to handle security. For instance, user/tests/test_models ensures that there can not be two users with same usernames existing at the same time. We also check for strong password, as well. 

Another factor we had our mind was to keep our community friendly and respectful to each other. For this purposes, we developed a blacklist mechanism (still on testing stage, not implemented for the whole application), where we validate the input from users according to the blacklist. 


# Individual Contributions
---
## Selman Akman

### Responsibilities
I was responsible for the **frontend implementation of the Personal Statistics module**, ensuring data visualization through charts and gamification elements like badges. My role also included enhancing the application's **internationalization (i18n)** infrastructure to support dynamic content translation. Additionally, I took charge of **frontend unit testing** to ensure component reliability and contributed significantly to **project documentation**, including the Milestone Report, Testing Strategy and MVP Implementation & Planning.

### Main contributions
* **Personal Stats Feature:** I designed and implemented the "Personal Stats" page, integrating `Recharts` to visualize user activity (daily, weekly trends, category breakdowns). I also implemented the frontend logic for the **Badge System** and the **Eco-Forest** visualization.
* **Internationalization (i18n) Enhancement:** I refactored the existing i18n implementation to support dynamic data translation (e.g., backend categories, chart labels) and added missing translations for the PersonalStats, WasteLog, Events, and Auth pages.
* **Unit Testing:** I wrote comprehensive unit tests for key frontend components (`Header`, `InfoBox`, `BlogPage`, `TermsPage`, `GithubCallback`, `Auth Pages` that are `ForgotPasswordPage` and `ResetPasswordPage`), significantly increasing our frontend test coverage.
* **Documentation & Planning:** I prepared the "Milestone 2 Demo Plan part of Milestone 2 Demo Preparation Report" defining user personas and scenarios. I also co-authored the "Testing Strategy part of MVP Implementation & Planning" report and the "Requirements Addressed in This Milestone part of Milestone 2 Report."

### Significant issues

#### Code-related
1.  **[#287 Adding Personal Stats to Frontend](https://github.com/bounswe/bounswe2025group3/issues/287):** Implemented the full Personal Stats dashboard, including API integration for fetching user scores, logs, and calculating badge eligibility on the client side.
2.  **[#297 Update Personal Stats dashboard and enhance i18n](https://github.com/bounswe/bounswe2025group3/issues/297):** Refactored the Stats page to support date filtering (Daily/Weekly) and improved the i18n system to handle dynamic backend data translation for waste categories.
3.  **[#295 Frontend-Web Unit Tests](https://github.com/bounswe/bounswe2025group3/issues/295):** Created test suites for `InfoBox`, `BlogPage`, `TermsPage`components.
4.  **[#298 Frontend-Web Unit Tests](https://github.com/bounswe/bounswe2025group3/issues/298):** Created test suites for `Header`, `ForgotPassword`, `ResetPassword`, and `GithubCallback` components, ensuring robust navigation and authentication flows.

#### Non-code-related
1.  **[#333 Milestone Report Preparation](https://github.com/bounswe/bounswe2025group3/issues/333):** Structured and drafted sections of the Customer Milestone 2 report, ensuring all deliverables and requirements were accurately documented.
2.  **[#251 Testing Strategy Report](https://github.com/bounswe/bounswe2025group3/issues/251):** Collaborated to define the testing strategy, analyzing current coverage and setting goals for unit and integration testing.
3.  **[Milestone 2 Demo Plan](https://github.com/bounswe/bounswe2025group3/wiki/Lab-7:-Milestone-2-Demo-Preparation):** Defined the "User Personas" (New User vs. Active User) and detailed the "Functional Walkthrough" scenarios for the demo presentation.

### Pull requests that you have created, merged, or reviewed
* **Created:**
    * [#293](https://github.com/bounswe/bounswe2025group3/pull/293) (Personal Stats & i18n): Implemented the stats page and language enhancements.
    * [#294](https://github.com/bounswe/bounswe2025group3/pull/294) (Frontend Unit Tests): Added tests for multiple components.
* **Reviewed:**
    * [#299](https://github.com/bounswe/bounswe2025group3/pull/299) (Login Checking): Reviewed authentication state logic.
* **Conflicts:** No major conflicts were encountered as I worked on distinct feature branches (`feature/personal-stats`, `frontend_unit_tests`) and synced regularly with the `dev` branch. But, In **PR #293**, a configuration conflict arose regarding the `apiUrl` definition. Due to a missing local `.env` file in my environment, a hardcoded fallback URL (`http://127.0.0.1:8000`) was introduced which conflicted with the project's standard configuration. This was identified during the review process, and the reviewer pushed a fix commit (`8569822`) to ensure the API URL was correctly resolved from environment variables before merging.

### Additional information
- I was active in all team and lab discussions about requirements, W3C standards (WCAG, i18n), demo planning, and feature details (like color modes etc.).
- I was active in the **W3C standards design decisions**, ensuring our graphs and color choices in the Personal Stats page were accessible (high contrast support). I also fixed some language translation issues.

---
## Barathan Aslan

### Responsibilities

I was mainly responsible for the development and enhancement of the mobile application. My work focused on implementing new features, setting up the Docker build pipeline for APK generation, writing unit tests for mobile components, and contributing to general documentation tasks on GitHub.

### Main contributions

I implemented the photo upload functionality for waste logging, enabling users to attach images when logging their waste items. This feature aimed to create a more interactive and personalized experience on the mobile app. I also created a Dockerfile for the mobile application that allows building the APK with the backend running locally, streamlining the development and testing workflow for the team. Additionally, I wrote comprehensive unit tests for various UI components of the mobile app to ensure code reliability and maintainability.

### Significant issues

#### Code Related

- [#284 Adding Dockerfile for Mobile Enabling APK Build](https://github.com/bounswe/bounswe2025group3/issues/284)
- [#324 Photo Upload for Waste Logging](https://github.com/bounswe/bounswe2025group3/issues/324)
- [#259 Unit Tests for UI Components](https://github.com/bounswe/bounswe2025group3/issues/259)

#### Non-code-related

- [#255 UI Components - Mobile, Unit Test Coverage Document Creation](https://github.com/bounswe/bounswe2025group3/issues/255)
- [#247 Lab 5 Lessons Learned Documentation](https://github.com/bounswe/bounswe2025group3/issues/247)
- [#282 Branch Cleaning and Repo Organization](https://github.com/bounswe/bounswe2025group3/issues/282)

### Pull requests that you have created, merged, or reviewed

- [#332](https://github.com/bounswe/bounswe2025group3/pull/332) reviewed & merged
- [#331](https://github.com/bounswe/bounswe2025group3/pull/331) created 
- [#330](https://github.com/bounswe/bounswe2025group3/pull/330) created
- [#327](https://github.com/bounswe/bounswe2025group3/pull/327) created
- [#288](https://github.com/bounswe/bounswe2025group3/pull/288) created

### Additional information

Beyond the tasks listed above, I coordinated closely with Ahmet throughout the implementation of the mobile app as part of the mobile team. I also participated in discussions with the backend and frontend teams to ensure compatibility and harmony across the project.

---
## Mehmet Emin Atak

### Responsibilities

I was mainly responsible for the development of backend side of the project, to ensure services work correctly and as needed. Also I have the responsibility for lab 6 documentation.

### Main contributions

My primary contributions were implementing Events and Personal Stats, including all the necessary serializers, models, views and urls, so that users are able to create/delete/like/participate events and see their personal stats based on timeframes/waste types. In addition to that, I wrote unit tests for events. Moreover, I prepared a blacklist mechanism, which validates the input for event description. I also worked with frontend team closely to integrate my endpoints into the frontend. I helped to populate synthetic data and also fix the errors in our deployment, such as the non-working notification system. I documented the lab 6, prepared the MVP plan and also wrote the 3 parts of milestone 2 review. 

### Significant issues

#### Code Related

- [#253 Backend for Events](https://github.com/bounswe/bounswe2025group3/issues/253)
- [#272 Backend for Personal Stats](https://github.com/bounswe/bounswe2025group3/issues/272)
- [#277 Unit Tests for Events](https://github.com/bounswe/bounswe2025group3/issues/277)

#### Non-code-related

- [#248 MVP Plan](https://github.com/bounswe/bounswe2025group3/issues/248)
- [#335 Milestone 2 Review Parts 1, 8 and 9](https://github.com/bounswe/bounswe2025group3/issues/335)
- [#267 Lab Meeting Notes](https://github.com/bounswe/bounswe2025group3/issues/267)

### Pull requests that you have created, merged, or reviewed

#### Created
- [#252 Events](https://github.com/bounswe/bounswe2025group3/pull/252)
- [#271 Personal Stats ](https://github.com/bounswe/bounswe2025group3/pull/271)
- [#278 Events Test](https://github.com/bounswe/bounswe2025group3/pull/278)
- [#276 Personal Stats - Category Filter](https://github.com/bounswe/bounswe2025group3/pull/276)
- [#286 Merging Backend & Frontend](https://github.com/bounswe/bounswe2025group3/pull/286)
- [#321 Blacklist](https://github.com/bounswe/bounswe2025group3/pull/286)

#### Reviewed/Merged
- [#296](https://github.com/bounswe/bounswe2025group3/pull/2[9](https://github.com/bounswe/bounswe2025group3/pull/286)6)
- [#325](https://github.com/bounswe/bounswe2025group3/pull/325)
- [#326](https://github.com/bounswe/bounswe2025group3/pull/326)

### Additional information

Blacklist PR is not merged, on purpose. We decided to make it available for all the fields in our project and will be showcasing it on action on Demo 3.

---


## Ömer Faruk Bayram

I have updated your individual contribution section to emphasize your **DevOps** responsibilities, explicitly including **Render** and **Supabase** management.

### Responsibilities

I was the primary owner of the **DevOps and Backend Infrastructure**, responsible for the entire deployment pipeline and external service management. This included configuring and maintaining **Render** for application hosting, integrating **Supabase** for media storage, standardizing **API documentation (Swagger)**, and contributing to the overall **backend testing strategy** and technical stability.

### Main Contributions

  * **DevOps & Deployment Management (Render):** I managed the deployment process for both the backend (Django) and frontend components, ensuring stable service and high availability using **Render**.
  * **Media Storage Integration (Supabase):** I set up and configured **Supabase** as the external storage solution for all media. I implemented the necessary backend logic for **Event Image Uploads**, successfully offloading file serving from the main Django server to improve performance and reliability.
  * **API Documentation (Swagger):** I integrated **Swagger** into our Django backend to generate interactive and accessible **API documentation**. This was a crucial standardization effort that significantly improved communication and integration efficiency between the backend, frontend, and mobile teams.
  * **Backend Unit Tests:** I contributed to the unit test suite by implementing tests for the **image upload process** and ensuring the overall stability of the backend services, contributing to our overall test coverage.

### Significant Issues

#### Code-related

1.  **[\#280 Integrate Supabase for Event Image Storage](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/issues/280):** Configured Django settings and models to use Supabase for secure and efficient media handling for event photos.
2.  **[\#268 Integrate Swagger for API Documentation](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/issues/268):** Set up the **Swagger UI** and documentation generation for all active API endpoints.
3.  **[\#315 Implement Backend Tests for Media Service](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/issues/315):** Wrote unit tests specifically covering the interaction between the Django backend and the external Supabase media storage.

#### Non-code-related

1.  **[\#253 Integration Test Plan](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/issues/253):** Defined workflows for **integration tests** involving media and API interactions, leveraging Postman collections to ensure data consistency across services.
2.  **[\#271 Team Process Review: Improving Backend/Frontend Communication](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/issues/271):** Led discussions on how to use the new Swagger documentation to minimize integration misunderstandings and speed up feature deployment.

### Pull requests that you have created, merged, or reviewed

  * **Created:**
      * [\#329](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/pull/329) (Supabase Integration): Implemented media storage for events.
      * [\#326](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/pull/326) (Swagger Documentation Setup): Added interactive API documentation.
  * **Reviewed:**
      * [\#328](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/pull/328) (Event Interaction Logic): Reviewed the core logic for event features to ensure compatibility with media upload endpoints.
      * [\#325](https://www.google.com/search?q=https://github.com/bounswe/bounswe2025group3/pull/325) (User Stats API): Ensured API response structure was consistent for the frontend team's visualization needs.
  * **Conflicts:** Addressed minor conflicts arising from simultaneous work on the `urls.py` and settings files during the integration of Swagger and Supabase, which were resolved through careful manual merging and dependency checks.

### Additional Information

My focus on the technical backbone of the project, specifically through **Render** and **Supabase**, provided a stable and scalable environment for all feature development. The **Swagger integration** was instrumental in professionalizing our API documentation, which is a key process improvement for team collaboration.

## Berke Kartal

### Responsibilities

I was mainly responsible for the development of the frontend web application. Also, I was responsible for attending/ contributing to the discussions about planning, and preparing the related documentation.

### Main contributions

I added the events system to the frontend. Previously in Milestone 1, the backend for events was not done so we were showing mock data. After the backend team implemented the proper API, I integrated it to the frontend, covering all functionalities as getting creating, participating, liking events. I also implemented the notification system which was used to notify a user when a nearby event is created. After we discussed with the backend team we concluded that we should include a polling mechanism at the client side by using the API that the backend implemented. I integrated the notification system by both using the proper API with adding a polling system at the frontend. Lastly, I implemented the dropdown City/Country input selection. In the Milestone 1, we got feedback that the City and Country should not be inputted as raw text field therefore we changed it to a dropdown menu.

### Significant issues

#### Code Related

- [#279 Frontend Events API Integration](https://github.com/bounswe/bounswe2025group3/issues/279)
- [#322 Frontend Notification System Integration](https://github.com/bounswe/bounswe2025group3/issues/322)
- [#323 Frontend Enhance Location Inputing](https://github.com/bounswe/bounswe2025group3/issues/323)

#### Non-code-related 
- [#333 Milestone 2 Documentation](https://github.com/bounswe/bounswe2025group3/issues/333)

### Pull requests that you have created, merged, or reviewed
- [#329](https://github.com/bounswe/bounswe2025group3/pull/329) Created
- [#326](https://github.com/bounswe/bounswe2025group3/pull/326) Created
- [#325](https://github.com/bounswe/bounswe2025group3/pull/325) Created
- [#296](https://github.com/bounswe/bounswe2025group3/pull/296) Created
- [#294](https://github.com/bounswe/bounswe2025group3/pull/294) Reviewed
- [#293](https://github.com/bounswe/bounswe2025group3/pull/293) Reviewed
- [#276](https://github.com/bounswe/bounswe2025group3/pull/276) Reviewed
- [#271](https://github.com/bounswe/bounswe2025group3/pull/271) Reviewed
- [#269](https://github.com/bounswe/bounswe2025group3/pull/269) Reviewed
- [#252](https://github.com/bounswe/bounswe2025group3/pull/252) Reviewed


### Additional information: -

## Muhammet Berkay Keskin

### Responsibilities

I was primarily responsible for ensuring the stability and functionality of core backend features, particularly those involving asynchronous logic and cross-model interaction, such as the Notification System. I also maintained focus on Quality Assurance, including defining and implementing unittests for critical API endpoints, and contributing to requirements compliance checks.

### Main contributions

My most significant contribution during this milestone was the full implementation and debugging of the Event Notification System. This involved creating the necessary models and writing the robust Django Signal Handler logic to trigger notifications specifically when an event is created in a user’s city, ensuring the system scaled efficiently and was resilient to data inconsistencies (e.g., city name capitalization). I successfully implemented this fix after debugging several deployment and database-specific errors encountered in the testing phase. Furthermore, I focused heavily on Quality Assurance by implementing comprehensive unit and integration tests for the new Leaderboard API and validating the core Waste Log submission feature to guarantee data integrity across critical user paths.
I was also a part of the presentation team.

### Significant issues

- [Leaderboard test](https://github.com/bounswe/bounswe2025group3/issues/257)
- [Demo Plan](https://github.com/bounswe/bounswe2025group3/issues/289)
- [Notification](https://github.com/bounswe/bounswe2025group3/issues/291)

### Pull requests that you have created, merged, or reviewed

- [Notification][https://github.com/bounswe/bounswe2025group3/pull/306)
- [Waste Log](https://github.com/bounswe/bounswe2025group3/pull/262) (was not merged in this pr because of a conflict problem. We have added it [here](https://github.com/bounswe/bounswe2025group3/pull/264/commits))


## Mehmet Çağlar Kurt

### Responsibilities
I was primarily responsible for UX/UI and feature design. I handled the event creation mechanism with image drag-and-drop and developed the statistics page using a proper JavaScript–CSS environment. I also collaborated with the backend team to ensure that badges correctly corresponded to specific individuals. Additionally, I developed several unit tests for frontend components.

### Main Contributions
* Fixed the Supabase-related issues for the event creation mechanism with image drag-and-drop  
* Added personal statistics to the frontend and resolved some `.env` file errors in collaboration with the frontend team  
* Implemented a login check mechanism to ensure users are authenticated with correct keys to maintain system security  
* Worked with the backend team on badge implementation to correctly calculate each user’s badges  
* Presented Demo 2 together with Berkay and Nilsu  

### Significant Issues

#### Code-Related
1. [Badges Backend Mechanism](https://github.com/bounswe/bounswe2025group3/issues/304), [Frontend Integration of Badges](https://github.com/bounswe/bounswe2025group3/issues/302)  
2. [Resolving Backend–Frontend Incompatibilities](https://github.com/bounswe/bounswe2025group3/issues/300)  
3. [Personal Stats in Frontend](https://github.com/bounswe/bounswe2025group3/issues/287)  
4. [Frontend Unit Test Example](https://github.com/bounswe/bounswe2025group3/issues/256)  

#### Non-Code Related
1. [Demo 2 Functionality Discussion](https://github.com/bounswe/bounswe2025group3/issues/291)  
2. [Report on Deliverable Status](https://github.com/bounswe/bounswe2025group3/issues/283)  
3. [Feature](https://github.com/bounswe/bounswe2025group3/issues/225)

### Pull Requests Created, Merged, or Reviewed

**Created**
* [Login Check Mechanism](https://github.com/bounswe/bounswe2025group3/pull/299)  
* [Event Image Drag and Drop (committed later, not merged)](https://github.com/bounswe/bounswe2025group3/pull/301)
* [Leaderboard fixed](https://github.com/bounswe/bounswe2025group3/pull/243)

**Merged**
* [Badges Backend](https://github.com/bounswe/bounswe2025group3/pull/303)
* [Language](https://github.com/bounswe/bounswe2025group3/pull/227)
* [View](https://github.com/bounswe/bounswe2025group3/pull/233)

**Reviewed**
* [Branch Management](https://github.com/bounswe/bounswe2025group3/pull/305)



## Ahmet Okta

### Responsibilities

As part of the mobile team, my responsibilities for this milestone included contributing to the development of event-related features, implementing localization support, and creating tests. Also being in close contact with backend and frontend-web team.

### Main Contributions 

Created event screens, event related functions for fetching data, and photo upload functionality when creating events.  
Added a Turkish language switch and integrated i18n standart.  
Developed various test cases for API-related functions, contexts, and services in our app.

### Significant Issues

#### Code Related

- [Issue 292](https://github.com/bounswe/bounswe2025group3/issues/292)
- [Issue 258](https://github.com/bounswe/bounswe2025group3/issues/258)
- [Issue 273](https://github.com/bounswe/bounswe2025group3/issues/273)

### Pull requests that you have created, merged, or reviewed

- [Created - PR events](https://github.com/bounswe/bounswe2025group3/pull/328)
- [Created - PR tests](https://github.com/bounswe/bounswe2025group3/pull/288)
- [Created - PR localization](https://github.com/bounswe/bounswe2025group3/pull/274)
- [Review/Merged - Barathan's request](https://github.com/bounswe/bounswe2025group3/pull/285)

## Nilsu Tüysüz

### Responsibilities

I was mainly responsible for the backend badge system and the coordination of the group/assigning tasks/reviewing work.

### Main contributions

Codewise, I implemented the badge system on the backend where a user can many different badges for surpassing different milestones(first ever log,getting high EcoScores, logging certain amount of plastics etc.). I completed its testinig using Postman with various scenarios. I also tested some of the working parts of the code(token generation, login, waste log etc.)I helped on making the demo draft and structure as well as keeping track of the issues and reviewing and closing the forgotten ones.I tried my best to coordinate the group both from WhatsApp and from Github.

### Significant issues

#### Code Related

- [Issue 302](https://github.com/bounswe/bounswe2025group3/issues/302)
- [Issue 290](https://github.com/bounswe/bounswe2025group3/issues/290)
- [Issue 304](https://github.com/bounswe/bounswe2025group3/issues/304)

#### Non-code-related

- [Issue 291](https://github.com/bounswe/bounswe2025group3/issues/291)
- [Issue 289](https://github.com/bounswe/bounswe2025group3/issues/289)
- [Issue 247](https://github.com/bounswe/bounswe2025group3/issues/247)

### Pull requests that you have created, merged, or reviewed

- [PR badges](https://github.com/bounswe/bounswe2025group3/pull/303)
- [PR correct progress update](https://github.com/bounswe/bounswe2025group3/pull/268)
: (this test wasn’t merged because of an error. On my computer the test worked with import rest.framework from pip intall but on others computers it needed to be import djangorest framework)  

### Additional information

Addition to the tasks listed above, I tried my best on participating in discussions, taking notes in meetings and during demo presentation.

---
## Mustafa Taha Söylemez

### Responsibilities

* Backend reliability and infrastructure, especially Supabase integration.
* Fixing and extending backend test coverage (waste & authentication).
* Environment configuration & deployment readiness (env templates, dev → main merge).
* Creating and tracking documentation / roadmap / research issues.

### Main contributions

* Restored backend waste test suite and route config, unblocking a green backend pipeline (issue [#261](https://github.com/bounswe/bounswe2025group3/issues/261) via PR [#263](https://github.com/bounswe/bounswe2025group3/pull/263)).
* Researched and implemented Supabase Storage integration, including bucket/folder structure and image URL handling (issues [#307](https://github.com/bounswe/bounswe2025group3/issues/307), [#310](https://github.com/bounswe/bounswe2025group3/issues/310) via PR [#312](https://github.com/bounswe/bounswe2025group3/pull/312)).
* Added and documented environment templates for Supabase and production keys (issue [#314](https://github.com/bounswe/bounswe2025group3/issues/314) via PR [#316](https://github.com/bounswe/bounswe2025group3/pull/316)).
* Coordinated `dev-branch` → `main` merge and prepared the backend for deployment (PR [#318](https://github.com/bounswe/bounswe2025group3/pull/318) related to deployment issue [#319](https://github.com/bounswe/bounswe2025group3/issues/319)).
* Opened and drove several testing, documentation, and research tasks ([#187](https://github.com/bounswe/bounswe2025group3/issues/187), [#249](https://github.com/bounswe/bounswe2025group3/issues/249), [#260](https://github.com/bounswe/bounswe2025group3/issues/260), [#308](https://github.com/bounswe/bounswe2025group3/issues/308), [#309](https://github.com/bounswe/bounswe2025group3/issues/310)) to completion with assignees.

### Significant issues

### Code-related

* [#261 – Test Fix Backend Waste Tests](https://github.com/bounswe/bounswe2025group3/issues/261)
  Fixed `NoReverseMatch` issues by aligning waste API URL names with DRF routes and restored all tests in `apps/waste/tests/test_api.py`.

* [#307 – Research Supabase Storage implementation research](https://github.com/bounswe/bounswe2025group3/issues/307)
  Evaluated Supabase Storage concepts, SDKs, and access patterns; defined the architecture that was then implemented in the backend.

* [#310 – Feature Create Supabase storage buckets and define image folder structure](https://github.com/bounswe/bounswe2025group3/issues/310)
  Verified bucket/folder structure and confirmed public URLs using the new Supabase Storage implementation from PR [#312](https://github.com/bounswe/bounswe2025group3/pull/318).

* [#314 – Feature Add and update environment template for Supabase integration](https://github.com/bounswe/bounswe2025group3/issues/314)
  Specified required env variables and their usage for Django + Supabase configuration.

* [#260 – Test Authentication tests.](https://github.com/bounswe/bounswe2025group3/issues/260)
  Opened and scoped the authentication testing task, coordinated with the assignee, and ensured the suite was fixed and passing.

### Non-code-related

* [#187 – Docs Roadmap revision](https://github.com/bounswe/bounswe2025group3/issues/187)
  Updated roadmap with milestone/client meeting dates and documented GitHub roadmap performance issues.

* [#249 – Docs Lab 5 Report](https://github.com/bounswe/bounswe2025group3/issues/249)
  Created and tracked the Lab 5 report task until it was written, added to the wiki, and submitted.

* [#308 – Research Look for possible image storage services](https://github.com/bounswe/bounswe2025group3/issues/308)
  Defined comparison criteria, reviewed the resulting table, and closed the issue after agreeing on Supabase as the best fit.

* [#309 – Connect Backend to Supabase Using API Keys](https://github.com/bounswe/bounswe2025group3/issues/309)]()
  Opened and detailed requirements for secure Supabase key usage on the backend, then reviewed the implementation/docs in PR [#317](https://github.com/bounswe/bounswe2025group3/pull/317).

* [#319 – New Deployment](https://github.com/bounswe/bounswe2025group3/issues/319)
  Coordinated merging the latest backend work and preparing for deployment together with PR [#318](https://github.com/bounswe/bounswe2025group3/pull/318).


### Pull requests

#### Created

* [#263 – issue260:tests-fixed](https://github.com/bounswe/bounswe2025group3/pull/263)
  Fixed waste API tests and URL reverses, resolving issue [#261](https://github.com/bounswe/bounswe2025group3/issues/263).

* [#312 – add supabase api implementation for storage](https://github.com/bounswe/bounswe2025group3/pull/312)
  Implemented Supabase connection with API keys and storage API usage as described in issue [#307](https://github.com/bounswe/bounswe2025group3/issues/307) and partially addressing [#310](https://github.com/bounswe/bounswe2025group3/issues/310).

* [#316 – added production level keys' template](https://github.com/bounswe/bounswe2025group3/pull/316)
  Added required env variables and descriptions for Supabase/Django configuration, completing issue [#314](https://github.com/bounswe/bounswe2025group3/issues/314).

* [#318 – Dev branch](https://github.com/bounswe/bounswe2025group3/pull/318)
  Merged `dev-branch` into `main` so the latest backend changes (including PRs [#312](https://github.com/bounswe/bounswe2025group3/pull/312) and [#316](https://github.com/bounswe/bounswe2025group3/pull/318)) are ready for deployment (issue [#319](https://github.com/bounswe/bounswe2025group3/issues/319)).

#### Reviewed / coordinated

* [#317 – Supabase API key docs](https://github.com/bounswe/bounswe2025group3/pull/318) – Reviewed documentation/implementation for issue [#309](https://github.com/bounswe/bounswe2025group3/issues/309).
* PRs linked to issues [#249](https://github.com/bounswe/bounswe2025group3/issues/249), [#260](https://github.com/bounswe/bounswe2025group3/issues/260), and [#308](https://github.com/bounswe/bounswe2025group3/issues/308) – Followed up with comments and closure once acceptance criteria were met.


### Additional information

* Supabase-related work combined research, architecture decisions, and implementation, and is now the basis for our image storage strategy.
* Several issues were intentionally opened by me (e.g. [[#308](https://github.com/bounswe/bounswe2025group3/issues/308), [#309](https://github.com/bounswe/bounswe2025group3/issues/309)](), [#260](https://github.com/bounswe/bounswe2025group3/issues/260)](), [#249](https://github.com/bounswe/bounswe2025group3/issues/249) to formalise work, ensure visibility, and keep standards consistent across the team.