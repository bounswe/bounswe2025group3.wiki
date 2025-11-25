### Demo Strategy

We intend to show our new functionalities, which include Events & Personal Stats in the second demo. In order to  highlight these features, we need to have users that are located in certain cities, so that they are notified when a new event in their city is created. Moreover, we should have users that logged several wastelogs in a week span. In this way, we will be able to display a meaningful and functional graph for personal stats in the dashboard. Additionally, user badges will be introduced in this demo. Therefore, a user with no previous log or a user with no event creation before should exist in our demo. 

- User in a certain city
- User with past logs
- User with no log

Our scenarios should align with those features and user types listed above.

### Demo cases

#### Web Demo Case: Functional Walkthrough

1. Waste Logging & Welcome Badge
* Action: User navigates to the "Log Waste" form on the dashboard.
* Input:
  * Category: Plastic
  * Amount: 5 items
* Result: Upon clicking "Submit", a simple modal appears.
  * Visual: A static icon of the "Green Starter" Badge.
  * Text: "Great job! You've logged your first waste and earned a badge."

2. Activity History (Histogram Plot)
* Action: User navigates to the "My Stats" page.
* Visual Display: A bar chart (histogram) covers the center of the screen showing the last 7 days.
  * X-Axis (Dates): Nov 12, Nov 13, ..., Nov 18.
  * Y-Axis (Count): Number of items logged (0 to 10).
  * Data: Visual bars showing varying heights (e.g., a tall bar on Nov 15 indicating 8 items, a short bar on Nov 18 indicating 2 items).

3. Event Details (With Images & Address)
* Action: User clicks on an event card titled "Coastal Cleanup Initiative".
* Display: The details page loads with the following specific content:
  * City: Istanbul
  * Address: Bebek Sahili, Cevdet Paşa Cd. No:12, Beşiktaş.
  * Time: 14:00 - 16:00
  * Images: Two static images displayed side-by-side:
    * Image 1 (Label: Before): A photo of a grassy area covered in plastic wrappers.
    * Image 2 (Label: After): A photo of the same area completely green and clean.
  * Recommended Tools: "Gloves, Trash Bags".
  * Age Restriction: "18+".

4. Notification & Joining
* Trigger: A new event is created in the user's city.
  * Example Text: "Park Restoration" (500m away)"
* Display: A floating card appears in the top-right.
  * "A new event 'Park Restoration' was created in your city!"
* Action: The user clicks on the notification banner.

### Demo plan (presentation flow, key scenarios)

**Total Duration: 10-15 Minutes**
The presentation is structured to sequentially showcase the three user types defined in the strategy.

#### Part 1: Introduction
- Briefly introduce the "Zero Waste" concept.
- We will demonstrate three core pillars of our platform:  
        1.  A **New User** (to show onboarding and first rewards).  
        2.  An **Active User** (to show historical data and graphs).  
        3.  A **Location-Specific User** (to show city-based event notifications).  
#### Part 2: The "Zero-to-One" Experience (New User)
* **Persona:** User with no log.
* **Scenario:** First interaction and immediate gratification.
* **Flow:**
    1.  Open the Dashboard as a fresh user.
    2.  Navigate to **"Log Waste"**.
    3.  Select **"Plastic"**, enter quantity **"5"**, and submit.
    4.  **Key Moment:** Pause to show the **"Green Starter" Badge Modal**. Read the text: *"Great job! You've logged your first waste..."* to highlight the gamification aspect.

#### Part 3: The Analytical View (User with Past Logs)
* **Persona:** User with past logs (Active since Nov 22).
* **Scenario:** Reviewing personal impact over the week.
* **Flow:**
    1.  Switch account/view to the experienced user.
    2.  Navigate to the **"My Stats"** page.
    3.  **Key Moment:** Point to the **Histogram (Bar Chart)**.
    4.  *Narrative:* "Unlike the new user, this user sees a rich history. Here is the data from Nov 22 to Nov 25. Notice the spike on Nov 25 where they logged 8 items."

#### Part 4: The Local Community Experience (User in a Certain City)
* **Persona:** User located in Istanbul.
* **Scenario:** Discovering and exploring local events.
* **Flow:**
    1.  **Trigger:** While on the dashboard, point out the **Notification Banner**: *"Nearby Event Found: 'Park Restoration' (500m away)."*
    2.  *Narrative:* "The system knows this user is in Istanbul/Beşiktaş and pushes relevant alerts."
    3.  Click on the specific event card: **"Coastal Cleanup Initiative"**.
    4.  **Key Moment (Event Details):**
        * Highlight the specific address: *Bebek Sahili, Cevdet Paşa Cd...*
        * Show the **Before/After comparison images**. Explain that these visuals motivate users to join.
        * Point out the logistics: *"Gloves, Trash Bags"* and *"18+"* restriction.
Presentors List

#### Part 5: The Re-Engagement Story (Returning Skeptical User)

* **Persona:** Ömer, a senior university student who previously abandoned the app.
* **Scenario:** Rediscovering value through community events.
* **Flow:**
    1.  Log in as Ömer (returning user with minimal past activity).
    2.  Navigate to the **"Events"** tab.
    3.  *Narrative:* "Ömer didn't see the point before. Now he notices real local initiatives—beach cleanups, park restorations. The community aspect resonates with him."
    4.  Click on an existing event and hit **"Participate"**.
    5.  Click **"Create Event"** button.
    6.  **Key Moment (Event Creation):**
        * Fill in event details (title, location, description).
        * Upload a **photo** showing the area.
        * Submit the event.
    7.  *Narrative:* "Ömer went from skeptic to organizer. Events gave him a reason to return."


#### Part 6: The Memory-Making Experience (Regular User Discovers Photo Logs)

* **Persona:** Taha, a regular user who loves the platform's mission.
* **Scenario:** Discovering the new photo attachment feature.
* **Flow:**
    1.  Log in as Taha (active user with consistent logging history).
    2.  Navigate to **"Log Waste"** page.
    3.  Click **"Add New Log"**: Select waste type and enter quantity.
    4.  **Key Moment (Photo Attachment):**
        * Click **"Attach Photo"** button and upload an image.
        * *Narrative:* "This isn't just data anymore—it's a memory. Each log tells a story."
    5.  Submit the log successfully.
    6.  Navigate to **"My Photos"** / **"Waste Log Gallery"**.
    7.  *Narrative:* "Taha scrolls through his visual waste journey. Each photo is a moment of conscious action—a personal timeline of impact."

Team members: <br/>
Mustafa Taha Söylemez - Introduction<br/>
Muhammet Berkay Keskin - Backend<br/>
Mehmet Çağlar Kurt - Frontend<br/>
Barathan Aslan - Mobil<br/>

### Status of software requirements compliance


- Backend (4 Days)

-Implement event processing and notification mechanism: Develop the backend logic for handling event processing, including the successful completion of an event (e.g., "OK" status) and sending out corresponding notifications.<br/>
-Introduce Badge System: Plan and implement the necessary services and API endpoints to support a new "badge" or "achievement" system, allowing users to earn badges upon specific event completion.

- Mobile (5 Days)

-Image Upload Functionality: Implement the feature allowing users to upload photos/images within the mobile application.<br/>
-Docker File Creation: Create and configure a Docker file for containerizing the mobile application's build/testing environment.

- Frontend (4 Days)

-Event API Integration: Integrate the frontend application with the new backend event APIs to send and receive event-related data and notifications.<br/>
-Display Personal Statistics: Develop a component or section to showcase personal user statistics (e.g., event completion rate, earned badges, etc.).


