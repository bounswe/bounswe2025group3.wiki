# Individual Contribution Reports

## Personal Information
- **Name**: Selman AKMAN
- **Student ID**: 2022400378
- **Group Number**: 3

## Tasks & Contributions

### 1. Initial Setup and GitHub Collaboration
- Conducted web research in the first week to get familiar with GitHub usage.
- Opened the issue “Create Your Personal Bio & Link It to the Wiki” on GitHub (Issue#1).
- Assigned the task to all team members and provided detailed steps (Issue#1):
  - Create your personal bio page on GitHub Wiki including name, role, skills, projects, and contact info (GitHub, LinkedIn, Email, etc.).
  - Edit the Home Page of the Wiki to add a link to your bio.
  - Comment on the issue after completion.
- Created the Wiki homepage, added About Us and Our Team sections, and completed my personal bio (Issue#1).
- Issue was closed after all members added their bios.

### 2. Meeting Participation & Project Decision
- Actively participated in all team meetings (documented in meeting notes) (Meeting Notes #1-#9).
- Contributed to brainstorming and decision-making, which led to selecting the Zero Waste Challenge as the project topic (Meeting Notes #1-#9, Issue#13).

### 3. Requirements Engineering
- Participated in brainstorming to determine project requirements via Gathering Ideas Issue #13 (see comments). Ideas given involving topics: “Share tips and eco-friendly product recommendations”, “Compete in community sustainability challenges”, “Set and achieve waste reduction goals”, “Waste Reduction Suggestions”, “Waste Categories”, and “Waste Tracking Methods”.
- Reviewed and enhanced the Draft Requirements, Elicitation Questions, and Scenarios, created User & Account Management Requirements (Issue #18).
- Categorized requirements into Functional and Non-Functional, with functional requirements (Issue #18) further divided into:
  - User & Account Management
  - Waste Tracking
  - Goal Setting
  - Tips & Recommendations
  - Challenges & Activity Tracking
  - Leaderboard
  - Achievements & Rewards
- Added Non-Functional Requirements to requirements doc (Issue #20).
- Added new requirements and revised all requirements document based on assistant consultation and customer elicitation responses (Issue #22, 23, 26).
- Contributed to updates in the Glossary and finalized the requirements document (Issue #27, 22, 23, 26).

### 4. Modeling and Design
- Created initial drafts of Use Case and Class Diagrams using PlantUML (Issue #49, see comments).
- Evaluated alternate versions created by Barathan. Because it was more detailed and structured, it was decided to proceed with Barathan’s versions (Issue #49).
- **Sequence Diagrams Created and/or Reviewed/Enhanced**:
  - **Admin Use Cases** (Issue#54, 59 to 66): 8 diagrams created
  - **Moderator Use Cases** (Issue#53, 71, 72, 73): 3 diagrams created, 1 diagram reviewed
  - **Notification System** (Issue#40, see comments): 4 diagrams reviewed and enhanced
  - **Tips & Recommendations** (Issue#55): 8 diagrams reviewed, 5 of them enhanced
  - **Challenge & Activity Tracking** (Issue#43, see comments): 5 diagrams created, 5 other diagrams reviewed and enhanced
  - **Waste Tracking & Scoring** (Issue#41, see comments): 6 diagrams created, 1 diagram reviewed and enhanced
  - **User & Account Management** (Issue#38, see comments): 13 diagrams created
  - **Goal Management** (Issue#74): 7 diagrams created, reviewed, and enhanced

### 5. Technical Research and Team Structure
- The team was split into backend, frontend-web, and frontend-mobile subteams. I joined the frontend-web team (4 members).
- Conducted research on backend, frontend, and mobile structures due to limited initial technical knowledge (Issue#77).
- Studied the tech stack and end-to-end project lifecycle using provided resources (Issue#77). To gain full-stack proficiency and understand both backend and frontend aspects, I performed API tests (login, signup, profile page, dashboard) using Postman and developed a sample basic full-featured project with API endpoints, API tests (GET, POST), and working API integration, which is not visible on the GitHub repo as it was for learning purposes.

### 6. Development Contributions
#### Backend Involvement:
- Contributed to backend fixes when needed: user management, user roles, email/username-based authentication migration (Issue/PR#99, 107).
- Created several basic components for the frontend. To ensure compatibility with the frontend structure, I also made some modifications to backend files. Although I created a pull request, my changes were not merged due to the backend team simultaneously working on their own designs. Therefore, I waited for them to finalize their APIs to avoid conflicts (Issue/PR#93).
- Created/contributed to `feat/frontend-web`, `feature/signup-profile-fix`, `develop` branches (see Branches).

#### Frontend (Web) Contributions:
- Started development after the API documentation was finalized.
- Implemented the frontend web part, including home page, basic login, signup, profile, dashboard, and waste-log pages and functionality for the Zero Waste Challenge app, and integrated it with backend APIs. Other team members continued to enhance basic pages and added other pages and functionalities like blog, leaderboard, challenges, about us, login with Google, forgot password, reset password, etc. (see Issue/PR#102 and commits/pushes to `feat/frontend-web` branch).
- Other frontend work includes (see Issue/PR#102 and commits/pushes to `feat/frontend-web` branch):
  - Folder organization and restructure
  - Component and styling implementation: `Login.js` (user authentication), `WasteLog.js` (displaying and adding waste logs), `HomePage.js`, `Profile.js`, `Dashboard.js`, and `.css` files, etc.
  - API Integration: Used `api.js` for: `GET /api/v1/waste/logs/`, `POST /api/v1/waste/logs/`, `GET /api/v1/waste/subcategories/`
  - Routing: Configured `react-router-dom` in `App.js`
  - Documentation: Created `docs/api_testing.md` for testing APIs, made API tests using Postman

### 7. Testing
- **API Testing in Postman** (see `api_testing.md` in frontend-web folder):
  - `POST /api/token/` for JWT authentication
  - `GET` and `POST /api/v1/waste/logs/` to list and create waste logs (e.g., Plastic Bottles, 0.5 kg, score: 1.0)
  - `GET` and `POST` user information (signup, login, etc.)
- **Frontend Testing (npm test)** (see `LoginPage.test.js` file in `src` folder and testing manual):
  - For frontend testing, I created a unit test file named `LoginPage.test.js`. Despite verifying the correct installation of `react-router-dom`, the presence of the `node_modules` folder, import paths, and file naming, I encountered the following error: `Cannot find module 'react-router-dom' from 'src/components/auth/LoginPage.test.js'`. I couldn't identify the root cause of this issue, so I was unable to complete a successful unit test.

### 8. UI Development
- Created basic Login and Signup screens (enhanced later by teammates) (see Issue/PR#102 and commits/pushes to `feat/frontend-web` branch).
- Developed basically/majorly (see Issue/PR#102 and commits/pushes to `feat/frontend-web` branch):
  - Profile Page
  - Dashboard
  - Waste Logging Page
  - Homepage
- Additional pages and improvements were later added by other team members.

### 9. Documentation
- Created the frontend-web part’s documents (Issue#126):
  - User Manual
  - System Manual
  - Testing Manual
  - Research Document