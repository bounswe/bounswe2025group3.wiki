# Customer Milestone 3 Report of CMPE 451 Fall 2025

| Deliverable | Status |
| :--- | :--- |
| **Report Date** | 21.12.2025, 17:00 |
| **Group Number** | [Insert Group Number] |

---

## 4. Technical Status

### 4.2 Status of Requirements

* **Completed:** [List Requirement IDs]
* **In Progress:** [List Requirement IDs]
* **Not Started:** [List Requirement IDs]

### 4.3 API Endpoints

#### API Documentation

* [Link to your live API documentation]

#### Sample Usage Scenarios

##### Scenario 1: [Name of Scenario]

* **Endpoint:** `[METHOD] /api/path`
* **Scenario Description:** [Description]
* **The Request:**
    ```bash
    curl -X POST "[https://api.example.com/path](https://api.example.com/path)" \
      -H "Authorization: Bearer token" \
      -H "Content-Type: application/json" \
      -d '{
        "field": "value"
      }'
    ```
* **The Response:**
    ```json
    {
      "field": "value"
    }
    ```

##### Scenario 2: [Name of Scenario]

* **Endpoint:** `[METHOD] /api/path`
* **Scenario Description:** [Description]
* **The Request:**
    ```bash
    curl -X POST "[https://api.example.com/path](https://api.example.com/path)" \
      -H "Authorization: Bearer token" \
      -H "Content-Type: application/json" \
      -d '{
        "field": "value"
      }'
    ```
* **The Response:**
    ```json
    {
      "field": "value"
    }
    ```

##### Scenario 3: [Name of Scenario]

* **Endpoint:** `[METHOD] /api/path`
* **Scenario Description:** [Description]
* **The Request:**
    ```bash
    curl -X POST "[https://api.example.com/path](https://api.example.com/path)" \
      -H "Authorization: Bearer token" \
      -H "Content-Type: application/json" \
      -d '{
        "field": "value"
      }'
    ```
* **The Response:**
    ```json
    {
      "field": "value"
    }
    ```

### 4.4 User Interface / User Experience

#### Artifacts

* **Link to Frontend Code:** [Link]
* **Screenshots:**
    * [Link] & [Description]
    * [Link] & [Description]

#### UX & Accessibility Analysis (New Work Only)

* **Accessibility & Inclusivity:** [Text/Analysis]
* **Ethical Considerations:** [Text/Analysis]

### 4.5 Utilized Standards

#### Compliance Summary

* [Summary of compliance with relevant standards/regulations]

#### Deep Dive (New Implementations)

**Standard:** [Name of new standard implemented]

* **Evidence:** [Link to code/documentation demonstrating compliance]
* **Reasoning:** [Explanation of why this standard was implemented and its benefits]

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

* **Backend API:** [Link to HTML Report] | [Link to XML]
* **Web App:** [Link to HTML Report] | [Link to XML]
* **Mobile App:** [Link to HTML Report] | [Link to XML]

#### New Test Evidence

* **Integration Tests:** [Link to source code]
* **End-to-end (E2E) Tests:** [Link to source code]
* **UI/UX Tests:** [Link to source code]

#### Impact Analysis

* **Coverage:** [Coverage metrics and analysis]
* **Bug Detection:**
    1.  [Bug 1 description/ID]
    2.  [Bug 2 description/ID]
* **Readiness:** [Assessment of software readiness for final release]

---

## 5. Individual Contributions

### [Member Name] ([Subgroup])

1.  **Responsibilities:** [List of core roles and duties]
2.  **Main Contributions:** [Detailed list of completed tasks, features, and fixes]
3.  **Significant Issues (Top 3 per category):**
    * **Code-Related:**
        * [Issue #ID]: [Brief explanation]
        * [Issue #ID]: [Brief explanation]
    * **Non-Code-Related:**
        * [Issue #ID]: [Brief explanation]
4.  **Pull Requests:**
    * [PR #ID]: [Description] - [Conflict Resolution if applicable]
5.  **Additional Information:** [Any other relevant personal information or achievements]

---
## Selman Akman (Frontend-Web Team)

1. **Responsibilities:**
   - Leading frontend-web development for Events, PersonalStats, Leaderboard and Profile modules.
   - Implementing Data Visualization improvements (Charts/Stats) based on customer feedback (MS2).
   - Ensuring GDPR/Privacy compliance through the implementation of Anonymous Mode.
   - Managing Localization (i18n) and UI/UX refinements across the application.
   - Managing Acceptance Test planning and Demo Strategy documentation.

2. **Main Contributions:**
   - **Events Module Overhaul:** Updated both frontend and backend (Serializers) to support new event fields (duration, equipment, location details).
   - **Personal Stats & Visualization:** Refactored the Personal Stats page by splitting confusing combined graphs into clear, dynamic charts and implemented a "Level/Progress" system.
   - **Privacy Features:** Implemented the "Anonymous Mode" allowing users to hide their identity on the Leaderboard and Profile settings.
   - **Gamification & Feedback:** Implemented the instant Feedback System, fixed Badge logic, and added the UI for Blacklist word validation to SignUp, Profile and Event Pages.
   - **Backend Reliability:** Fixed critical bugs regarding user event participation/like states.
   - **Documentation & Planning:** Prepared the Acceptance Test Plan (Lab 8) and the Milestone 3 Demo Strategy.

3. **Significant Issues:**
   1. **Code-Related:**
      - **[Feature] Splitting Graphs for Clearer UX ([Issue #346](https://github.com/bounswe/bounswe2025group3/issues/346)):** Addressed MS2 feedback regarding "confusing graphs" by decoupling item counts from scores and implementing responsive, time-filtered charts.
      - **[Feature] Implement Anonymous Mode ([Issue #359](https://github.com/bounswe/bounswe2025group3/issues/359)):** Developed the full stack logic (Backend model update + Frontend UI) to mask user data on the leaderboard.
      - **[Fix] Update EventSerializer to Expose New Fields ([Issue #389](https://github.com/bounswe/bounswe2025group3/issues/389)):** Solved a critical data sync issue where new event details were not persisting by updating Django serializers.
   2. **Non-Code-Related:**
      - **[Docs] Acceptance Test Planning ([Issue #338](https://github.com/bounswe/bounswe2025group3/issues/338)):** Structured the acceptance test plan and defined the methodology for Lab 8 requirements review.
      - **[Docs] Milestone 3 Demo Plan ([Issue #349](https://github.com/bounswe/bounswe2025group3/issues/349)):** Analyzed previous feedback to restructure the demo narrative, focusing on user feedback loops and data clarity.
      - **[Task] Merge Conflict Resolution ([Issue #385](https://github.com/bounswe/bounswe2025group3/issues/385)):** Resolved complex conflicts in `PersonalStats.js` and localization files to ensure a stable release candidate.

4. **Pull Requests:**
   - **[PR #383](https://github.com/bounswe/bounswe2025group3/pull/383):** fix: Improve logic and UI for Personal Stats, Leaderboard, and Dashboard.
   - **[PR #373](https://github.com/bounswe/bounswe2025group3/pull/373):** feat: Gamification Feedback System, Badge Logic Fixes & Localization Overhaul.
   - **[PR #366](https://github.com/bounswe/bounswe2025group3/pull/366):** feat(privacy): implement anonymous mode, fix WasteLog UI, & Event Module Overhaul.
   - **[PR #365](https://github.com/bounswe/bounswe2025group3/pull/365):** backend: Updated serializers.py for new event fields.
   - **[PR #358](https://github.com/bounswe/bounswe2025group3/pull/358):** feat: Enhance Event Creation Page & Personal Stats Visualization.
   - **[PR #367](https://github.com/bounswe/bounswe2025group3/pull/367):** [Bug] fix(backend-Event Participation/Like State Reset): Diagnosed and fixed a critical issue where participation/like status would reset on page reload. Refactored `get_i_am_participating` and `get_i_liked` methods in the serializer to correctly utilize Django's `prefetch_related` cache instead of direct DB filtering.

5. **Additional Information:**
   - Participated in Milestone 3 Customer Presentation.
   - Actively maintained the project roadmap by adding issues and tracking progress on the GitHub Project board.
   - Acted as a bridge between Frontend and Backend for the Events module to ensure data integrity during the migration to the new schema.
---
## 6. Final Software Release & Setup

* **Release Tag:** `customer-milestone-3_cmpe451-fall2025`
* **Live Deployment:** [URL]
* **README Instructions:** [Link to README.md]
* **Docker Setup:** [Link to docker-compose.yml]
* **Mobile APK:** [Link to release asset]