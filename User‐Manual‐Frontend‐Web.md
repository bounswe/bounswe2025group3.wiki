# User Manual (v1.0.0)

This manual provides step-by-step guides for using the **Greener** web application. It covers everything from setting up your account to tracking waste, organizing community events, and managing your privacy settings.

---

## 🚀 Getting Started

### Introduction
Greener is a comprehensive platform designed to gamify sustainability. Users can track their waste footprint, organize local cleanup events, earn badges, and compete on leaderboards while maintaining control over their privacy.

### Account Creation
1. **Visit the Signup Page**:
   - Click "Sign Up" on the homepage or go to `/signup`.
   - **Required Fields**: Username, Email, Password.
   - **Optional Fields**: Bio, City, Country.
   - *Note: The system checks for prohibited words in your Username and Bio. You will receive an immediate error if a banned word is detected.*
2. **Submit**:
   - Click "Sign Up". Upon success, you will be redirected to the Login page.
3. **Log In**:
   - Go to `/login`.
   - Enter your credentials or use the **Google** login button.

### First Steps
- **Check your Dashboard**: See your Eco-Forest status and current level.
- **Log Waste**: Go to `/waste` to make your first entry (and plant your first tree!).
- **Visit the Badge Gallery**: Go to `/badges` to see what achievements you can unlock.
- **Join an Event**: Navigate to `/events` to find sustainability activities near you.

---

## 🧭 Navigation Guide

### Public Navigation
- **Homepage (`/`)**: Hero section, mission statement, and "Next Step" widget.
- **About Us (`/about`)**: Team information and project mission.
- **Login/Signup**: Account access.

### Authenticated Navigation
- **Dashboard (`/dashboard`)**: Your central hub with Eco-Score, Level Progress, and Quick Actions.
- **Waste Log (`/waste`)**: Form to log waste items with photo evidence.
- **Events (`/events`)**: List of active community events (New in v1.0.0).
- **Badges (`/badges`)**: Trophy case showing earned and locked badges (New in v1.0.0).
- **Leaderboard (`/leaderboard`)**: Rankings (respects Anonymous Mode).
- **Profile (`/profile`)**: Settings, Privacy Controls, and Bio management.

---

## 📖 Feature Guides

### 1. Dashboard & Stats
**Purpose:** Visualize your impact and progress.

- **Eco-Forest**: Watch your virtual forest grow! You earn 1 tree for every 500 points.
- **Level Progress**: A bar shows exactly how many points you need to reach the next tier (e.g., "Eco Warrior").
- **Personal Stats**:
  - Click "View Stats" to see detailed graphs.
  - **Split Charts**: View your "Points History" and "Items Logged" separately to better understand your impact.
  - **Filters**: Toggle between Weekly, Monthly, or Yearly views.

### 2. Waste Logging
**Purpose:** Track your daily waste reduction efforts.

1. **Navigate to `/waste`**.
2. **Select Category**:
   - Use the dropdown to find specific items. Categories are grouped (e.g., *Batteries* -> *Lithium-Ion*, *Alkaline*).
3. **Enter Quantity**: Input the amount (kg, units, etc.).
4. **Upload Photo (Optional)**:
   - Drag and drop an image of your recycled item, or click to select a file.
5. **Submit**:
   - You will receive a **Toast Notification** confirming the points earned.
   - If this log unlocks a badge (e.g., "Battery Hero"), a special popup will appear!
6. **Learn More**: Click the "Category Info" link to learn about decomposition times and scoring logic.

### 3. Events Management (New)
**Purpose:** Organize and join local sustainability activities.

#### Viewing & Joining Events
1. Go to `/events`.
2. **Filter**: Use the search bar to find events by City or Date.
3. **View Details**: Click an event to see:
   - **Exact Location** & **District**.
   - **Duration** (e.g., 2 hours).
   - **Equipment Needed** (e.g., "Gloves, Garbage Bags").
4. **Interact**:
   - Click **"Participate"** to join. The button will turn green.
   - Click the **Heart icon** to like the event.

#### Creating an Event
1. Click **"Create Event"** (top right of Events page).
2. **Fill Details**:
   - **Title**: (e.g., "Beach Cleanup"). *Blacklist validated.*
   - **Type**: Select from list (Cleanup, Workshop, etc.).
   - **Location**: Select Country/City and enter District/Exact Address.
   - **Duration**: Enter estimated hours.
   - **Image**: Drag & drop a cover photo for the event.
3. **Submit**: The event is published immediately.

### 4. Badges Gallery (New)
**Purpose:** Gamification and achievement tracking.

1. Go to `/badges`.
2. **Trophy Case**:
   - **Colored Badges**: Achievements you have already earned.
   - **Grey/Dimmed Badges**: Locked achievements.
3. **Inspect**: Hover over or click a locked badge to see the requirements (e.g., "Log 10kg of Plastic to unlock").

### 5. Leaderboard
**Purpose:** Friendly competition.

1. Go to `/leaderboard`.
2. **Filters**: Switch between "This Week", "This Month", or "All Time".
3. **Anonymity**:
   - You will see other users' scores.
   - Users who have enabled **Anonymous Mode** will appear as "Anonymous User" with a masked avatar.

### 6. Profile & Privacy
**Purpose:** Manage account settings and data privacy.

1. Go to `/profile`.
2. **Edit Bio**: Update your personal description. *Note: Offensive words will be blocked by the Blacklist system.*
3. **Privacy Settings**:
   - **Anonymous Mode**: Toggle this checkbox to **ON**.
   - *Effect:* Your username will be hidden on the Leaderboard and public pages, replaced with "Anonymous User", but your score will still be ranked.
4. **Save**: Click "Save Changes" to apply.

---

## ❓ Troubleshooting

- **"Contains banned word" Error?**
  - The system has detected a prohibited word in your Title or Bio. Please revise your text to be more community-friendly.
- **Photo Upload Failing?**
  - Ensure your image is a standard format (JPG, PNG) and under 5MB.
- **Points Didn't Update?**
  - Refresh the Dashboard. Points are usually instant, but network lag can cause a slight delay.
- **Can't Create Event?**
  - Ensure all required fields (marked with *) including Duration and District are filled.

## 📞 Support
Need help? Visit the **About Us** page (`/about`) to contact the development team or report a bug.