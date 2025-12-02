# Lab 8: Requirements Review & Acceptance Planning

## 1. Revisit Requirements & Implementation Plan


## 2. Acceptance Test Planning

For the final delivery, we are changing our focus. Instead of just checking "Does the code work?", we want to answer "Is this useful for the user?". We will use **User Acceptance Testing (UAT)** to verify that our project meets the needs of our users and the feedback from our instructor.

### 2.1. Test Strategy

We will divide our testing into two main parts:

* **Phase 1: Technical Checks (Internal QA):**
    * **What we will do:** We will run our Unit Tests and Integration Tests.
    * **Goal:** We want to be sure that the system calculates points correctly and there are no application crashes.
* **Phase 2: User Scenarios (Manual Testing):**
    * **What we will do:** We will act like the user personas we defined (e.g., "Taha, the Visual Chronicler"). We will try to use the app from start to finish.
    * **Goal:** We want to see if the user experience is smooth and if the new features (like pop-ups) work as intended.

### 2.2. Acceptance Criteria


## 3. Current Compliance Status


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