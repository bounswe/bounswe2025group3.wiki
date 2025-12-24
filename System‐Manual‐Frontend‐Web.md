# Project Structure

# Setup Guide

## Prerequisites
- **Node.js**: v18.x or later (includes npm).
- **Git**: For cloning the repository.
- **Backend API**: Running at `http://127.0.0.1:8000/api/` (see backend docs at `http://127.0.0.1:8000/api/docs/`).

## Installation
1. **Clone the Repository**:
   ```bash
   git clone <repository-url> (https://github.com/bounswe/bounswe2025group3.git)
   cd practice-app/frontend-web

## Install Dependencies

    npm install

## Configure Environment
- Ensure the backend API is running.
- No .env file is needed as api.js uses a hardcoded baseURL (http://127.0.0.1:8000/api/), but you can configure REACT_APP_API_URL if needed for production.

## Running the Application
- Development Mode:
    npm start
- Opens http://localhost:3000 in your browser.

## Build for Production
    npm run build
- Outputs optimized files to the build/ directory.

## Run Tests
    npm test
- Launches Jest in watch mode.

## Troubleshooting
- Port Conflict: If 3000 is in use, set PORT environment variable or kill the process.
- API Errors: Verify backend is running and accessible.
- Dependency Issues: Run npm install again or clear node_modules and package-lock.json.

# Component Overview

## Core Components
- **App.js**: Root component, sets up routing and the global `ToastContainer`.
- **Navbar.js**: Navigation bar, updates dynamically based on auth status and language (i18n).
- **Footer.js**: Application footer with links.

## Page Components
- **Home.js**: Public landing page with hero, mission, and "Next Step" widget.
- **Dashboard.js**: User hub with Eco-Forest visualization, level progress, and quick actions.
- **WasteLog.js**: Form for logging waste with Category Grouping and Photo Upload.
- **PersonalStats.js**: Displays split graphs ("Points" vs "Items") and detailed history.
- **LeaderboardPage.js**: Displays ranked users, handling Anonymous Users correctly.
- **EventsPage.js**: Lists active events with filtering (Date/Location).
- **EventCreate.js**: Form to create events with Drag & Drop image upload and rich details (District, Duration).
- **BadgesGallery.js**: "Trophy Case" view showing earned vs. locked badges.
- **CategoryInfo.js**: Educational page detailing waste types and scoring.
- **Profile.js**: User settings, including the Anonymous Mode toggle and Blacklist validation.

## Component Structure
- **Reusable Components**: `Navbar`, `ChallengeCard`, `Icon`, `ToastNotification`.
- **Feature-Specific**: Organized under `src/components/<feature>/`, e.g., `events/`, `stats/`.
- **UI Libraries**:
  - Recharts**: Used in `PersonalStat`s for Pie and Bar charts.
  - React-Toastify**: Used globally for gamification feedback (Level Up, Badge Earned).

## Styling
- Theming: Implements a High Contrast Blue Theme alongside the default Green theme via CSS variables in `index.css`.
- CSS Modules: Component-specific styles (e.g., `EventCreate.css`, `BadgesGallery.css`).

## API Integration
- Components like `WasteLog`, `Dashboard`, and `Profile` use `api.js` services for data fetching and updates.

# State Management

## Overview
The Greener frontend uses **Redux Toolkit** for global state management (Authentication, User Profile) and **React Hooks** for local UI state. As of Milestone 3, `react-toastify` is used to manage transient UI feedback such as success and error notifications.

## Global State with Redux Toolkit

- **Store**
  - Configured in `src/store.js` using Redux Toolkit’s `configureStore`.

- **Slices**
  - `authSlice`
    - Manages authentication state.
    - Stores login status, access token, and refresh token.
  - `userSlice`
    - Stores user profile data.
    - Includes the `is_anonymous` flag introduced in Milestone 3.

- **Usage**
  - `Profile.js` dispatches `setUser` to update profile and privacy (anonymity) settings.
  - `Navbar.js` reads from `userSlice` to display the user avatar or username conditionally.

## Local State with React Hooks

- **useState**
  - `PersonalStats.js`: Toggles between **Points** and **Items** charts.
  - `EventCreate.js`: Handles form inputs (e.g., duration, district) and image preview state.
  - `LeaderboardPage.js`: Manages selected leaderboard period (Weekly / Monthly).

- **useEffect**
  - Used for side effects such as:
    - Fetching initial data.
    - Polling notifications in `Navbar.js`.

## Data Flow & User Feedback

1. **Action**
   - User submits a form (e.g., creates an event).

2. **API Response**
   - Backend validates input.
   - Example error:
     ```json
     {
       "title": "Contains banned word"
     }
     ```

3. **UI Handling**
   - Field-level validation messages are displayed directly under the relevant input.
   - On success, `react-toastify` shows a global success notification.

---

# Routing

## Overview
Client-side routing is handled using **react-router-dom (v6+)**, configured in `src/App.js`.

## Route Structure

### Public Routes
- `/` – Home
- `/about` – AboutUsPage
- `/login` – LoginPage
- `/signup` – SignupPage

### Authenticated Routes (Protected)
- `/dashboard` – Dashboard
- `/waste` – WasteLog
- `/category-info` – CategoryInfo *(New)*
- `/leaderboard` – LeaderboardPage
- `/events` – EventsPage *(New)*
- `/events/create` – EventCreate *(New)*
- `/badges` – BadgesGallery *(New)*
- `/profile` – Profile

## Protected Route Logic

- Authenticated routes are wrapped with `<ProtectedRoute>`.
- If `isAuthenticated === false`, the user is redirected to `/login`.

### App.js Routing Setup

```jsx
<Routes>
  {/* Public Routes */}
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<AboutUsPage />} />
  <Route path="/login" element={<LoginPage />} />
  <Route path="/signup" element={<SignupPage />} />

  {/* Authenticated Routes */}
  <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
  <Route path="/events" element={<ProtectedRoute><EventsPage /></ProtectedRoute>} />
  <Route path="/events/create" element={<ProtectedRoute><EventCreate /></ProtectedRoute>} />
  <Route path="/badges" element={<ProtectedRoute><BadgesGallery /></ProtectedRoute>} />
  <Route path="/waste" element={<ProtectedRoute><WasteLog /></ProtectedRoute>} />
</Routes>

```

# API Integration

## Overview
The frontend communicates with the backend via **Axios**, using the following base URL:

- **Base URL**: `http://127.0.0.1:8000/api/`.

Axios configuration and interceptors are defined centrally to ensure consistent request handling and authentication.

## Key API Endpoints (v1.0.0)

### Authentication & User
- `POST /api/token/`  
  User login.

- `GET /user/me/`  
  Fetch user profile (includes `is_anonymous` flag).

- `PATCH /user/me/`  
  Update user profile (bio, anonymity).  
  - Input is validated against a blacklist.

### Events Management *(New)*
- `GET /v1/events/`  
  List active events.

- `POST /v1/events/create/`  
  Create a new event.  
  - Uses multipart form data for image upload.

- `POST /v1/events/:id/participate/`  
  Toggle event participation.

- `DELETE /v1/events/:id/`  
  Delete an event (creator only).

### Gamification & Statistics
- `GET /v1/badges/`  
  Fetch all badge definitions.

- `GET /v1/badges/me/`  
  Fetch the user’s earned badges.

- `GET /v1/waste/leaderboard/?period=weekly`  
  Fetch leaderboard data.  
  - Anonymous users are masked.

- `GET /v1/waste/user/stats/?period=monthly`  
  Fetch user statistics split by **Points** and **Items**.

### Waste Management
- `POST /v1/waste/logs/`  
  Log a waste entry.

- `GET /v1/waste/subcategories/`  
  Fetch hierarchical waste categories  
  (e.g., Batteries → Lithium).

## Error Handling

### 400 Bad Request
- Parses field-level validation errors (e.g., blacklist violations).
- Displays validation messages inline under the related form inputs.

### 401 Unauthorized
- Automatically redirects the user to the login page.

## Axios Interceptors

### Request Interceptor
- Automatically attaches the authorization header: `Authorization: Bearer <access_token>`

### Response Interceptor
- Centralized error logging.
- Triggers authentication flow when the token expires.