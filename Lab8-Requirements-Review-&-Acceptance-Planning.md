# Lab 8: Requirements Review & Acceptance Planning

## 1. Revisit Requirements & Implementation Plan

Based on the latest user feedback and requirements review, we confirm that the following requirements and features will be fully implemented and delivered by the final project milestone.

### I. Enhanced Data Visualization & Clarity

| Requirement | Implementation Commitment | Rationale (Addressing Feedback) |
| :--- | :--- | :--- |
| **1.6.2 Data Visualization** | **Split Graphs:** The single, confusing graph will be replaced by two distinct charts: **"Points History"** and **"Items Logged."** Item types will use distinct colors. | Directly resolves the feedback that the combined graph was "confusing" and "not very helpful." |

### II. Improved Gamification & User Motivation

| Requirement | Implementation Commitment | Rationale (Addressing Feedback) |
| :--- | :--- | :--- |
| **1.6.3 Gamification (Levels)** | **Contextual Progress Bar:** A visual progress bar will be implemented showing the current level and the specific point threshold needed for the next level (e.g., "235 points to Eco-Guardian"). | Provides clear context for points, resolving the confusion over what point totals represent.  |
| **1.6.3 Badges & Feedback** | **Instant Gratification Pop-ups:** Immediate pop-up modals will be triggered upon earning a badge or successfully logging waste. | Implements immediate feedback, resolving the request to "Show badges when they are earned." |
| **Home Page / Incentives** | **Call to Action Widget:** A dynamic "Next Step" widget will be added to the home page (e.g., "Log 2 more items to plant a tree!"). | Adds the requested immediate incentives and calls-to-action to drive further engagement. |

### III. Refined Logging and Mobile Experience

| Requirement | Implementation Commitment | Rationale (Addressing Feedback) |
| :--- | :--- | :--- |
| **1.2.1 Waste Logging Granularity** | **Expanded Sub-Categories and Visual Emphasis:** We will expand sub-categories for high-impact items (E-waste, specific Batteries) and add a **"High Impact!"** visual tag for important logs (like phones). | Adds requested granularity and highlights the significance of recycling high-value items. |
| **1.8.4 Rich Notifications** | **Informative Notification Payload:** Notifications will be updated to include **Event Date, Location, and Type** directly in the alert text. | Ensures notifications are more informative, addressing the feedback that alerts needed more useful details. |
| **1.2.1.5 Location (Mobile)** | **Active GPS Implementation:** Active geolocation will be implemented on mobile devices to automatically populate city/country during the logging process. | Streamlines the logging process and enhances the mobile user experience. |

### Plan to Address Remaining Requirements

To ensure we finish all remaining requirements on time, we will follow this three-step plan:

### 1. Prioritize Core Functionality First
We are tackling the most complex tasks immediately. We will focus on implementing **Mobile GPS** and fixing the **Graph Visualization** first, as these are critical for the app to function correctly and were the main sources of user confusion.

### 2. Divide and Conquer
We will split our team into two parallel workflows to save time:
* **Frontend Group:** Will implement the visual changes, including the new **Progress Bar**, **Pop-ups**, and **Home Page Widget**.
* **Backend Group:** Will handle the data side, specifically the **GPS logic** and updating the **Notification content**.

### 3. Buffer for Testing
We plan to finish all new coding **3 days before the final deadline**. This "feature freeze" will allow us to focus entirely on testing the new features, fixing bugs, and ensuring the user experience is smooth for the final demo.

## 2. Acceptance Test Planning


For the final delivery, we are shifting our focus from **Verification** ("Does the code run without errors?") to **Validation** ("Did we build the product the user actually needs?"). We will use **User Acceptance Testing (UAT)** to verify that our project meets the needs of our users and the feedback from our instructor.

### 2.1. Test Strategy & Structure

We will conduct our acceptance tests in two distinct phases to ensure both technical stability and user satisfaction. So, we will divide our testing into two main parts:

* **Phase 1: Technical Checks (Internal QA):**
    * **What we will do:** We will run our Unit Tests and Integration Tests.
    * **Goal:** We want to be sure and so verify that the system logic (e.g., split graph data endpoints, badge trigger logic) functions correctly and there are no application crashes.
    * **Environment:** Development/Test Database.
* **Phase 2: User Scenarios (Manual Testing):**
    * **What we will do:** We will act like the user personas we defined (e.g., "Taha, the Visual Chronicler"). We will try to use the app from start to finish. Manual walkthroughs where team members (or external beta testers) adopt specific **User Personas** and attempt to achieve a goal without guidance.
    * **Goal:** We want to see if the user experience is smooth and if the new features (like pop-ups) work as intended. We will validate **the User Experience (UX)** improvements requested by stakeholders. This phase specifically tests "clarity," "motivation," and "feedback loops."
    * **Environment:** Production Deployment (Render) to ensure real-world latency and data are tested.

### 2.2. Acceptance Criteria


Our acceptance criteria focus on whether the system truly supports sustainable behavior, is easy to use, and delivers meaningful feedback. These criteria are not about internal code quality, but about real user value and impact. Below you may find more detail:

#### Core Functionality Works as Users Expect
The system must allow users to successfully complete the main tasks it was designed for:

* Users can register and log in without confusion.
* Users can log waste entries in under one minute.
* Users can create and track goals related to waste reduction.
* Users can display their performance on stats.
* Users can join and like sustainability events to feel part of a community.

✅ Acceptance: At least 90% of test users can complete these actions without help.

#### Ethical and Privacy Expectations Are Respected
Users must feel safe using the app.

* Personal data is not shared without consent.
* Leaderboard uses nicknames or anonymized IDs, upon request.
* Events uses nicknames or anonymized IDs, upon request.
* Users can delete their own data.

✅ Acceptance: No sensitive personal data is visible without permission. All data deletion requests succeed.

#### The System Has Real Impact on Awareness & Behavior

The app should not be just a tracker, it should also influence behavior.

* Users understand what they waste the most.
* Users can see improvement over time.
* Users can see their impact based on real-life entitites.
* Users can earn rewards for their activities.

✅ Acceptance: At least 60% of users say the app made them more conscious of their waste habits or they feel incentivised about this.

#### The Data is Clear, Useful, and Meaningful

The information presented is:

* Accurate (matches the data they input)
* Simple (no unnecessary complexity)
* Easy to interpret

✅ Acceptance: At least %75 of the users correctly interpret their dashboard and stats without external explanation.

## 3. Current Compliance Status: What is your current compliance status for each standard? What is your plan to address any compliance gaps? How will you ensure full compliance before final delivery?
According to our feedbacks and W3C standards:

### 3.1. Web Content Accessibility Guidelines (WCAG) 2.1 AA – RELEVANT: 
* We received feedbacks about our stats page and decided to arrange stats page like user will be able to see their stats per category and display graphs part' according to the categories. Also we need to add subcategories to the categories like different types of paper wastes and battery wastes.
* We will add immediate notifications when a specific badge is earned and also we want to add a page like including all badges when it is earned it will be displayed brightly.
* Tree idea will be integrated with the dashboard page so it can be seen by user directly when logged in maybe another units may be used.
* Also we need to provide users with information that showing them what their logs correspond to. We used tree idea here but new ideas can be implemented. For example a page like showing facts ( 1 metal can correspond to x CO2 emission y carbon footprint z water footprint)

### 3.2. Activity Streams 2.0 – RELEVANT:
* We used event system to create a social engagement amongst users. We can add informations like specific district, specific time duration and photo that have information about that event.

### 3.3. Web of Things (WoT) Thing Description – RELEVANT WHERE APPLICABLE
* We do not use web of things

### 3.4. Internationalization (i18n) Standards – RELEVANT
* We added Turkish language support and English is already in use so we think that is enough
* Scores sometimes became very large and hard to read so we will add commas to make large numbers more readable.


## 4. User Experience Assessment


Key UX Feedback & Planned Improvements
-  Stats Page Improvements
The stats graph feels crowded.
Action: Split the graph into two sections or display item names clearly so users can recognize which waste type contributed to large point gains (e.g., seeing high points from logging electronics).
-  Different Battery Types
Users requested clearer differentiation of battery waste types.
Action: Add visually and textually distinct battery categories in logging and statistics.
-  Status Threshold Notifications
Users want immediate feedback when crossing major thresholds.
Action: Implement real-time pop-up notifications when users reach a new eco-level or badge threshold.
-  Dashboard Forest / Tree Count
The “forest” concept was liked but needs more visibility.
Action: Add a tree count or small forest visualization directly on the dashboard.
-  Score Formatting
Scores are hard to read.
Action: Format large numbers using commas (e.g., 100,456).


### Event System Improvements
Users want richer and more informative event details.
 Add when (timestamp)
 Add where with district (ilçe)
 Add duration (“for how long”)
 Add equipment needed field
These details make events more useful and realistic.


### Mobile UX Feedback
When traveling, users want to see options available in their current active area.
Action: Use location-based filtering to show:
Nearby recycle bins
Local events
Nearby sustainability opportunities
This improves usefulness during mobility.


### Content & Engagement Improvements
Did You Know?
Users enjoyed “weird helpful facts.”
Action: Add a Did You Know? section or rotating fun facts in the dashboard.
Progress Documentation
Users want to see examples of real transformation.
Action: Add a progress documentation / story section showing before-after changes, e.g., “Transformation of CMPE Building.”
### UX Goals for Final Delivery
Provide clearer, more informative visualizations in stats.
- Increase immediate feedback through threshold notifications.
- Enhance dashboard engagement with trees, facts, and cleaner score formatting.
- Improve event usability with richer details.
- Strengthen mobile experience with location-aware features.
- Highlight real-world impact through transformation documentation.