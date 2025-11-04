# 1. Goals/Objectives for MVP

Our primary aim considering the MVP is to encourage people to participate all kinds of sustainability activities and gather them in this “eco-community” in a more interactive manner. In order to achieve these goals, we are planning to create a personal statistics page showing individual contribution to nature based on the logs, in addition to implementing Events with location-based notifications. 

Taking into account the feedbacks from our clients during the last demo session and our initial desire to increase engagement in the platform, we have been looking for solutions. We believe that displaying the effects of the activities to the users directly and visually is going to play a key role in incentivise people use this application. Moreover, we think that designing location-based alerts to bring people together in real life through events would be a significant step toward expanding this community.

# 2. Implementation Plan
Describe your plan for implementing critical functionality:

Critical Points: Identify the most critical aspects of your MVP and explain how you identified them
Issue Tracking: Show your well-defined, assigned issues. How are you tracking them? What tools/practices are you using?

Execution Practice: How are you executing your plan? Describe your workflow, development practices, and how team members are coordinating.

Progress Tracking: What mechanisms do you have in place to track progress? How do you ensure you're meeting milestones?

# 3. Lessons Learned & Mitigation

### Most Important Lesson Learned from Previous Milestone
The most important lesson we learned from our previous milestone was the significance of community engagement and user motivation. Our client emphasized that the application should not only track waste activities but also foster a sense of shared purpose among users. The client highlighted the need to make recycling feel more meaningful and interactive by showing real-world impact (for example, how many turtles or trees a user helps protect after logging recycled plastic bottles). Additionally, the client advised integrating community-driven features that allow users to share their recycling experiences, report challenges, and contribute feedback on common issues related to waste management. We also learned the importance of replacing manual location input with geolocation to make the experience more seamless and accurate.
### How We Are Addressing or Mitigating Issues from Previous Work
To address these lessons, we have begun developing features that strengthen both engagement and usability:

Motivational Notifications: We are designing a notification system that provides positive reinforcement and contextual achievements (e.g., “You saved 3 turtles today!”). This approach encourages continued participation and creates a more rewarding user experience.

Community Feedback Integration: We are planning to implement a section where users can share recycling-related problems and suggestions, helping us adapt the app to real-world needs.

Geo-Location Feature: We are transitioning from manual location input to automatic geo-location detection, ensuring convenience and improving accuracy in tracking users’ waste activities.

Ongoing Accessibility Enhancements: We continue to refine the color mode, language support, and consent features introduced previously, maintaining inclusivity and trust.

### Changes Made to the Process Based on These Lessons
Based on these insights, we have made several strategic process changes:

Community-Centered Development: We now gather and prioritize user and community feedback as a key input to our feature roadmap.

Motivation-Driven Design: Every feature is evaluated for its potential to engage and motivate users, leading us to incorporate gamified elements and meaningful environmental metrics.

Prototyping for Validation: Early prototypes of key features such as Events, Challenges, and Notifications have been completed and validated through stakeholder and user feedback. Full implementation is now in progress.

Integration of Location Services: Geolocation capabilities are part of our upcoming development plan, with backend integration scheduled for future implementation by the technical teams.

Evolving Focus: Moving forward, our approach will increasingly emphasize user experience and engagement, complementing the strong technical foundation already established.


# 4. Testing Strategy

## 4.1. Report on the Current Status of Unit Test Coverage

### 4.1.1. Quantity

Currently, we have 13 implemented unit tests. The approximate test coverage for the codebase is distributed as follows:

- **Backend**: 43%
- **Frontend (Web)**: 14%
- **Frontend (Mobile)**: 0%

#### Test Distribution Breakdown

**Backend (Core User & Tracking)**:

We have implemented both unit and integration tests for the Authentication and Waste Logging systems.

**Authentication Test Cases**:

- Sign up with username/email and password.
- Login with valid and invalid credentials.
- Verification that the username field is mandatory.
- Password encryption and verification.
- Token and session handling.

**Waste Logging Test Cases**:

- Log new waste entries with valid data.
- Prevent logging with missing or invalid fields.
- Retrieve and display logged data.
- Associate logs correctly with authenticated users.

**Backend (Goals Module)**:

Unit tests have been implemented for the Goals functionality.

**Test Cases**:

- Goal Creation
- Progress Tracking
- Edge Cases

**Frontend (Web)**:

Test cases were implemented for Login Authentication.

**Test Cases**:

- **Successful Login**: Verifies form rendering, submission, API call, localStorage updates, and navigation.
- **Failed Login**: Tests error handling when the API returns an error.

**Frontend (Mobile)**:

Unit tests for mobile (widgets, models, APIs) were planned last semester but were not implemented.

#### Future Plans

We plan to write comprehensive unit tests that cover all functionality for both the Mobile and Web platforms during the current semester.

### 4.1.2. Quality

**Backend**:

The implemented backend tests are meaningful and function well, effectively catching real issues. These tests cover the main application requirements, including Authentication, Waste Logging, and Goals functionality. They successfully validate:

- Login with valid/invalid credentials.
- Mandatory field enforcement (username).
- Password encryption and verification.
- Token/session handling.
- Logging new waste entries (valid and invalid).
- Data retrieval and correct user association.
- Goal creation and progress tracking.

**Frontend (Web)**:

We were unable to complete a successful unit test run for the frontend. Although we created the LoginPage.test.js file and defined test cases, we encountered dependency errors. Successful unit test versions are yet to be implemented.

# 5. Acceptance Test Plan

Provide a sketch/outline of your acceptance test plan. This should focus on business/user acceptance criteria - validating that you are building "the right thing". What criteria will you use to determine if your MVP is acceptable from a stakeholder/user perspective? 

How will you validate that the MVP meets the intended business goals and user needs? 

What scenarios or use cases must the MVP successfully handle to be considered acceptable?
