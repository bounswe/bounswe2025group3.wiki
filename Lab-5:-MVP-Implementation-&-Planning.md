# 1. Goals/Objectives for MVP

Our primary aim considering the MVP is to encourage people to participate all kinds of sustainability activities and gather them in this “eco-community” in a more interactive manner. In order to achieve these goals, we are planning to create a personal statistics page showing individual contribution to nature based on the logs, in addition to implementing Events with location-based notifications. 

Taking into account the feedbacks from our clients during the last demo session and our initial desire to increase engagement in the platform, we have been looking for solutions. We believe that displaying the effects of the activities to the users directly and visually is going to play a key role in incentivise people use this application. Moreover, we think that designing location-based alerts to bring people together in real life through events would be a significant step toward expanding this community.

# 2. Implementation Plan

#### Critical Points
The core of our MVP comes from the initial project: account management, waste logging and goal setting. In addition to this basis, we also believe these points below are crucial for our MVP: 
- Interactivity: Events, Leaderboards and Challenges
- Accessibility & Inclusivity: W3C Standards, Language Support and Colour Options
- Engagement: Stats & Notifications

If we successfully implement these functionalities at a certain level, it means we are on the right track to complete the project.

#### Issue Tracking

<img width="949" height="608" alt="Screenshot 2025-11-04 at 16 00 27" src="https://github.com/user-attachments/assets/00cf9a0e-3962-43cc-a940-8a6ddd13d1da" />

An ongoing issue about a documentation.


<img width="949" height="703" alt="Screenshot 2025-11-04 at 16 01 23" src="https://github.com/user-attachments/assets/cd1f93b3-ed10-4948-b306-82f232fedb57" />

A closed issue on a new feature. 


Above are two well-defined issues, following the templates we created before. As one can see, each issue includes a reviewer responsible for analyzing and commenting before closing the issue, which enhances the accuracy of the tasks. Acceptance criteria indicate the bullet points that need to be checked, while the description explains the basis of the issue. Also note that there might be some strict deadlines on some issues. 
In addition to reviewers who keep track of the issues they were assigned as reviewer, we also use project plan to see deadlines. In order to that, we use GitHub and its Project attributes. 

#### Execution Practice

You may see our routine workflow below: 

1. Design: We use Figma to create UI designs, define color codes, and establish the structure of pages.
2. Development: Work is divided among web, mobile, and backend teams. Our tech stack consists of React for the frontend and Django for the backend.
3. Version Control: We use Git for version control.
4. Deployment: We use Render to deploy your application, which provides free tiers for both frontend and backend.

Our coordination plan is shown below:

Main Communication: WhatsApp is our main source of communication. 

Formal Meetings: Google Meet is used for client meetings and other sessions.

Policies: We have established a "Communication Plan" and "Git Policies" to govern team coordination.

#### Progress Tracking

Here are the things we do to track our progress:


- Planning Artifacts: We use a "Greener App Project Plan".
- Regular Reporting: We maintain "Weekly reports" and "additional meeting notes" on our project Wiki to document progress and decisions.
- Formal Documentation: We track progress against our "Revised Software Requirements Specification (SRS)" and "Revised software design (UML diagrams)" to ensure our implementation matches your design.
- Milestone-Based Releases: We create a "Pre-release version of the software" to demonstrate and complete the deliverables for a given milestone.
- Adaptive Planning: We actively re-prioritize tasks in your project plan based on customer feedback (e.g., adding personal stats and notifications).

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

#### **Discussion**
- **Business/User Acceptance Criteria**:
  - **Community Engagement**: Platform successfully fosters an "eco-community" where users feel connected and motivated to participate in sustainability activities
  - **Real-World Impact Visualization**: Users can see direct environmental impact of their activities (e.g., "You saved 3 turtles today!" based on plastic logged) through personal statistics page
  - **Event-Driven Participation**: Location-based notifications successfully bring users together for real-world events, expanding the community beyond digital interaction
  - **Core Functionality**: Account management, waste logging, and goal setting work seamlessly as the foundation
  - **Interactivity Features**: Events, Leaderboards, and Challenges drive user engagement and recurring participation
  - **Accessibility Standards**: W3C compliance, language support (Turkish/English), and color options ensure inclusivity
  - **Motivation System**: Stats page and notifications provide positive reinforcement (e.g., "You saved 3 turtles today!") that encourages continued use

- **Test Scenarios**:
  - **New User Journey**: Registration → first waste log with geolocation → view personal stats → see environmental impact (turtles/trees saved) → receive motivational notification
  - **Event Participation**: User receives location-based event notification → joins event → logs waste during event → sees community leaderboard → shares experience
  - **Community Interaction**: User reports recycling challenge → community discusses solutions → user implements feedback → logs improved results → receives achievement
  - **Accessibility Testing**: User switches language (Turkish/English) → changes color mode → verifies W3C compliance → completes core tasks with accessibility features enabled
  - **Geolocation Features**: App detects user location automatically → suggests nearby events → filters local leaderboard → shows city-specific challenges
  - **Cross-Platform Sync**: User logs waste on mobile with geolocation → views stats on web → participates in challenge on mobile → sees updated leaderboard on both platforms

- **Validation Methods**:
  - **Manual Testing**: QA team and beta users (N≥20) execute critical user journeys in staging environment, focusing on community engagement and motivation features
  - **User Feedback Sessions**: One-on-one interviews with beta users to validate that stats visualization and notifications provide meaningful motivation
  - **Accessibility Audit**: W3C compliance verification using automated tools (WAVE, axe) and manual testing with screen readers
  - **Geolocation Testing**: Test location-based notifications and event discovery in multiple geographic locations
  - **Community Validation**: Beta users share recycling problems/suggestions through community features, validate usefulness of feedback integration
  - **Performance Monitoring**: Track response times for stats calculation, notification delivery, and geolocation services
  - **Stakeholder Review**: Product owner and client validate that features align with vision of fostering meaningful community engagement and environmental impact




