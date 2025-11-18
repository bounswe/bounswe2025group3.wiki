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
* Trigger: A simplified notification banner appears at the top of the screen.
  * Text: "Nearby Event Found: 'Park Restoration' (500m away)."
* Action: User clicks

### Demo plan (presentation flow, key scenarios)

    ...

### Status of software requirements compliance


- Backend (4 Days)

-Implement event processing and notification mechanism: Develop the backend logic for handling event processing, including the successful completion of an event (e.g., "OK" status) and sending out corresponding notifications.
-Introduce Badge System: Plan and implement the necessary services and API endpoints to support a new "badge" or "achievement" system, allowing users to earn badges upon specific event completion.

- Mobile (5 Days)

-Image Upload Functionality: Implement the feature allowing users to upload photos/images within the mobile application.
-Docker File Creation: Create and configure a Docker file for containerizing the mobile application's build/testing environment.

- Frontend (4 Days)

-Event API Integration: Integrate the frontend application with the new backend event APIs to send and receive event-related data and notifications.
-Display Personal Statistics: Develop a component or section to showcase personal user statistics (e.g., event completion rate, earned badges, etc.).

