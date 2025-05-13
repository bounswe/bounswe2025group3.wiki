# Project Structure

## Folder & File Structure

practice-app/frontend-web/  
├── docs/  
│   ├── research/  
│   │   ├── architecture.md  
│   │   ├── design-decisions.md  
│   │   ├── technology-stack.md  
│   ├── system-manual/  
│   │   ├── api-integration.md  
│   │   ├── component-overview.md  
│   │   ├── routing.md  
│   │   ├── setup-guide.md  
│   │   ├── state-management.md  
│   ├── testing/  
│   │   ├── sample-tests.md  
│   │   ├── testing-guide.md  
│   ├── user manual/  
│   │   ├── feature-guides/  
│   │   │   ├── about-us.md  
│   │   │   ├── authentication.md  
│   │   │   ├── blog.md  
│   │   │   ├── challenges.md  
│   │   │   ├── dashboard.md  
│   │   │   ├── leaderboard.md  
│   │   │   ├── profile.md  
│   │   │   ├── waste-logging.md  
│   │   ├── getting-started.md  
│   │   ├── navigation-guide.md  
│   ├── api_testing.md  
│   ├── README.md  
├── node_modules/  
├── public/  
│   ├── icons/  
│   │   ├── challenge.png  
│   │   ├── first-step.png  
│   │   ├── plastic-buster.png  
│   │   ├── reward.png  
│   │   ├── streak.png  
│   │   ├── waste.png  
│   ├── favicon.ico  
│   ├── index.html  
│   ├── logo192.png  
│   ├── logo512.png  
│   ├── manifest.json  
│   ├── robots.txt  
│   ├── wasteimage.png  
├── src/  
│   ├── components/  
│   │   ├── aboutus/  
│   │   │   ├── AboutUsPage.css  
│   │   │   ├── AboutUsPage.js  
│   │   ├── auth/  
│   │   │   ├── ForgotPasswordPage.css  
│   │   │   ├── ForgotPasswordPage.js  
│   │   │   ├── LoginPage.js  
│   │   │   ├── LoginPage.css  
│   │   │   ├── LoginPage.test.js  
│   │   │   ├── ResetPasswordPage.js  
│   │   │   ├── SignupPage.css  
│   │   │   ├── SignupPage.js  
│   │   ├── blog/  
│   │   │   ├── BlogComponents/  
│   │   │   │   ├── first.png  
│   │   │   │   ├── second.png  
│   │   │   │   ├── third.png  
│   │   │   ├── BlogPage.css  
│   │   │   ├── BlogPage.js  
│   │   │   ├── BlogPostPage.css  
│   │   │   ├── BlogPostPage.js  
│   │   ├── challenges/  
│   │   │   ├── ChallengeCard.css  
│   │   │   ├── ChallengeCard.js  
│   │   │   ├── ChallengesPage.css  
│   │   │   ├── ChallengesPage.js  
│   │   ├── common/  
│   │   │   ├── Navbar.js  
│   │   │   ├── Navbar.css  
│   │   ├── dashboard/  
│   │   │   ├── Dashboard.js  
│   │   │   ├── Dashboard.css  
│   │   ├── home/  
│   │   │   ├── Home.js  
│   │   │   ├── Home.css  
│   │   │   ├── icon.png  
│   │   ├── leaderboard/  
│   │   │   ├── LeaderBoardPage.css  
│   │   │   ├── LeaderBoardPage.js  
│   │   ├── profile/  
│   │   │   ├── Profile.js  
│   │   │   ├── Profile.css  
│   │   ├── waste/  
│   │   │   ├── WasteLog.js  
│   │   │   ├── WasteLog.css  
│   ├── services/  
│   │   ├── api.js  
│   ├── App.css  
│   ├── App.js  
│   ├── App.test.js  
│   ├── index.js  
│   ├── index.css  
│   ├── logo.svg  
│   ├── reportWebVitals.js  
│   ├── setupTests.js  
├── .gitignore  
├── Dockerfile  
├── package-lock.json  
├── package.json  
├── README.md  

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

    npm install react-router-dom @reduxjs/toolkit react-redux axios

## Configure Environment
- Ensure the backend API is running.
- No .env file is needed as api.js uses a hardcoded baseURL (http://127.0.0.1:8000/api/).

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
- **App.js**: Root component, sets up routing with `react-router-dom`.
- **Navbar.js**: Navigation bar, conditional based on authentication status.

## Page Components
- **Home.js**: Public landing page with hero, mission, tips, and rewards.
- **AboutUsPage.js**: Displays team and mission information.
- **BlogPage.js** and **BlogPostPage.js**: Lists and displays blog content.
- **LoginPage.js**, **SignupPage.js**, **ForgotPasswordPage.js**, **ResetPasswordPage.js**: Handle authentication flows.
- **Dashboard.js**: User hub with eco-score, quick links, and tips.
- **WasteLog.js**: Form and list for logging waste.
- **LeaderboardPage.js**: Displays ranked users by eco-score.
- **ChallengesPage.js** and **ChallengeCard.js**: Lists and displays eco-challenges.
- **Profile.js**: User profile management.

## Component Structure
- **Reusable Components**: `Navbar`, `ChallengeCard`, `Icon` (custom).
- **Feature-Specific**: Organized under `src/components/<feature>/`, e.g., `auth/`, `challenges/`.
- **Props and State**:
  - Most components use `useState` and `useEffect` for local state and API calls.
  - Redux Toolkit manages global state (e.g., user data).

## Styling
- Each component has a corresponding `.css` file (e.g., `Home.css`).
- CSS Modules ensure scoped styles.
- Global styles in `index.css` and `App.css`.

## API Integration
- Components like `WasteLog`, `Dashboard`, and `Profile` use `api.js` services for data fetching and updates.

# State Management

## Overview
The Greener frontend uses a combination of Redux Toolkit for global state and React's built-in hooks (`useState`, `useEffect`) for local component state. This approach balances scalability with simplicity, suitable for managing user authentication, API data, and UI state.

## Global State with Redux Toolkit
- **Purpose**: Manages application-wide data, such as user authentication status, user profile, and shared API responses (e.g., waste logs, eco-scores).
- **Setup**:
  - **Store**: Configured in `src/store.js` using `configureStore` from `@reduxjs/toolkit`.
  - **Slices**: Defined in `src/slices/` (e.g., `authSlice.js`, `userSlice.js`).
    - `authSlice`: Handles login status, tokens, and user ID.
    - `userSlice`: Stores user profile data (e.g., username, email, bio).
  - **Provider**: Wraps the app in `src/index.js` with `<Provider store={store}>` from `react-redux`.
- **Key Features**:
  - **Actions**: Defined in slices (e.g., `login`, `logout`, `setUser`).
  - **Reducers**: Manage state updates, e.g., storing tokens in `authSlice`.
  - **Selectors**: Used to access state, e.g., `useSelector((state) => state.auth.isAuthenticated)`.
- **Usage**:
  - Components like `Navbar` use `useSelector` to check `isAuthenticated` and render conditional links.
  - `LoginPage` dispatches `login` action on successful API response, updating tokens in localStorage and state.
  - `Profile` fetches user data via API and updates `userSlice` with `setUser`.

## Local State with React Hooks
- **Purpose**: Handles component-specific state, such as form inputs, loading states, and UI toggles.
- **Tools**:
  - **`useState`**: Manages local data, e.g., form fields in `WasteLog` (`category`, `quantity`).
  - **`useEffect`**: Handles side effects, e.g., fetching waste logs in `WasteLog` on mount.
- **Examples**:
  - **WasteLog.js**: Uses `useState` for form inputs and `useEffect` to fetch subcategories and logs.
  - **ChallengeCard.js**: Uses `useState` to toggle "Join Challenge" button state.
  - **Dashboard.js**: Uses `useState` to store eco-score and quick links data locally after API fetch.

## Data Flow
1. **Initialization**:
   - On app load, `authSlice` checks localStorage for `access_token` to set `isAuthenticated`.
   - Components like `Dashboard` fetch data via `api.js` and store results in Redux or local state.
2. **Updates**:
   - User actions (e.g., logging waste) trigger API calls via `api.js`.
   - Successful responses update Redux (e.g., `userSlice` for profile) or local state (e.g., `WasteLog` form reset).
3. **Propagation**:
   - Redux state changes re-render components via `useSelector`.
   - Local state updates trigger component re-renders via `useState`.

## Best Practices
- **Minimize Global State**: Only store data in Redux if shared across components (e.g., user profile). Use `useState` for transient UI state.
- **Async Handling**: Use `createAsyncThunk` in slices for API calls (e.g., fetching user data).
- **Immutability**: Redux Toolkit uses Immer, allowing direct state mutations in reducers for simplicity.
- **Testing**: Mock Redux store in tests using `@reduxjs/toolkit` utilities (see `docs/testing/`).

## Example
**authSlice.js**:
```javascript
import { createSlice } from '@reduxjs/toolkit';

const authSlice = createSlice({
  name: 'auth',
  initialState: {
    isAuthenticated: !!localStorage.getItem('access_token'),
    accessToken: localStorage.getItem('access_token') || null,
    userId: null,
  },
  reducers: {
    login(state, action) {
      state.isAuthenticated = true;
      state.accessToken = action.payload.access;
      state.userId = action.payload.user_id;
      localStorage.setItem('access_token', action.payload.access);
    },
    logout(state) {
      state.isAuthenticated = false;
      state.accessToken = null;
      state.userId = null;
      localStorage.removeItem('access_token');
    },
  },
});

export const { login, logout } = authSlice.actions;
export default authSlice.reducer;
```
## Why Redux Toolkit?
- Simplicity: Reduces boilerplate compared to vanilla Redux.
- Scalability: Suitable for growing apps with complex state needs.
- Alternative Considered: React Context (lighter but less robust for frequent updates).

# Routing

## Overview
The Greener frontend uses `react-router-dom` (v7.5.3) for client-side routing, enabling seamless navigation without full page reloads. Routing is configured in `src/App.js`, mapping URLs to components.

## Setup
- **Dependency**: `react-router-dom` is installed via `package.json`.
- **Root Configuration**: In `src/App.js`, the app is wrapped with `<BrowserRouter>` to enable routing.
- **Routes**: Defined using `<Routes>` and `<Route>` components.

## Route Structure
Routes are organized into public and authenticated sections, with some routes protected based on authentication status.

### Public Routes
- `/`: `Home` (landing page with hero, mission, tips).
- `/about`: `AboutUsPage` (team and mission details).
- `/blog`: `BlogPage` (list of blog posts).
- `/blog/:id`: `BlogPostPage` (individual blog post).
- `/login`: `LoginPage` (authentication form).
- `/signup`: `SignupPage` (registration form).
- `/forgot-password`: `ForgotPasswordPage` (password reset request).
- `/reset-password/:uid/:token`: `ResetPasswordPage` (password reset confirmation).

### Authenticated Routes
- `/dashboard`: `Dashboard` (user hub with eco-score and links).
- `/waste`: `WasteLog` (waste tracking form and logs).
- `/leaderboard`: `LeaderboardPage` (ranked users by eco-score).
- `/challenges`: `ChallengesPage` (eco-challenges list).
- `/profile`: `Profile` (user profile management).

## Protected Routes
- Authenticated routes are wrapped in a custom `ProtectedRoute` component.
- **Logic**:
  - Checks `localStorage.getItem('access_token')` or Redux `auth.isAuthenticated`.
  - Redirects to `/login` if unauthenticated.
- **Implementation** (in `src/components/common/ProtectedRoute.js`):
```javascript
import { Navigate } from 'react-router-dom';
import { useSelector } from 'react-redux';

const ProtectedRoute = ({ children }) => {
  const isAuthenticated = useSelector((state) => state.auth.isAuthenticated);
  return isAuthenticated ? children : <Navigate to="/login" />;
};

export default ProtectedRoute;
```
## Usage in App.js:
```javascript
<Route
  path="/dashboard"
  element={<ProtectedRoute><Dashboard /></ProtectedRoute>}
/>
```
## App.js Routing Setup:

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import ProtectedRoute from './components/common/ProtectedRoute';
import Home from './components/home/Home';
import LoginPage from './components/auth/LoginPage';
// ... other imports

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Public Routes */}
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<AboutUsPage />} />
        <Route path="/blog" element={<BlogPage />} />
        <Route path="/blog/:id" element={<BlogPostPage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/signup" element={<SignupPage />} />
        <Route path="/forgot-password" element={<ForgotPasswordPage />} />
        <Route path="/reset-password/:uid/:token" element={<ResetPasswordPage />} />

        {/* Authenticated Routes */}
        <Route
          path="/dashboard"
          element={<ProtectedRoute><Dashboard /></ProtectedRoute>}
        />
        <Route
          path="/waste"
          element={<ProtectedRoute><WasteLog /></ProtectedRoute>}
        />
        <Route
          path="/leaderboard"
          element={<ProtectedRoute><LeaderboardPage /></ProtectedRoute>}
        />
        <Route
          path="/challenges"
          element={<ProtectedRoute><ChallengesPage /></ProtectedRoute>}
        />
        <Route
          path="/profile"
          element={<ProtectedRoute><Profile /></ProtectedRoute>}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```
## Navigation
- Navbar: Renders links based on isAuthenticated (see src/components/common/Navbar.js).
    - Public: Links to /, /about, /blog, /login, /signup.
    - Authenticated: Links to /dashboard, /waste, /leaderboard, /challenges, /profile, /logout.
- Programmatic Navigation:
    - Uses useNavigate hook, e.g., in LoginPage to redirect to /dashboard after login.
    - Example:
```javascript
import { useNavigate } from 'react-router-dom';

const LoginPage = () => {
  const navigate = useNavigate();
  const handleSubmit = async () => {
    // ... login logic
    navigate('/dashboard');
  };
};
```
## Dynamic Routes
- Blog Posts: /blog/:id uses useParams to fetch the post ID.
    - Example in BlogPostPage.js:
```javascript
import { useParams } from 'react-router-dom';

const BlogPostPage = () => {
  const { id } = useParams();
  // Fetch post with id
};
```
- Password Reset: /reset-password/:uid/:token extracts uid and token for reset logic.

## Best Practices
- Route Protection: Always wrap authenticated routes with ProtectedRoute.
- 404 Handling: Consider adding a <Route path="*" element={<NotFound />} /> for invalid URLs.
- Lazy Loading: For larger apps, use React.lazy to load components on demand.
- Testing: Test routes with react-router-dom mocks (see docs/testing/).

## Why React Router?
- Client-Side Routing: Fast navigation without server requests.
- Declarative API: Simplifies route definitions.
- Alternative Considered: Next.js (server-side rendering, but overkill for this project).


# API Integration

## Overview
The frontend communicates with a backend API at `http://127.0.0.1:8000/api/` using Axios, configured in `src/services/api.js`.

## Configuration
- **Base URL**: `http://127.0.0.1:8000/api/`.
- **Interceptors**: Automatically add `Authorization: Bearer <token>` to requests if `access_token` is in localStorage.

## Key API Endpoints
- **Authentication**:
  - `POST /api/token/`: Login (returns access/refresh tokens).
  - `POST /api/auth/register/`: Signup.
  - `POST /api/auth/password_reset/`: Request password reset.
  - `POST /api/auth/password_reset_confirm/:uid/:token/`: Confirm password reset.
- **Waste Management**:
  - `GET /v1/waste/logs/`: Fetch user waste logs.
  - `POST /v1/waste/logs/`: Add a waste log.
  - `GET /v1/waste/subcategories/`: Fetch waste subcategories.
  - `GET /v1/waste/scores/me/`: Fetch user eco-score.
- **User Profile**:
  - `GET /user/me/`: Fetch user profile.
  - `PATCH /user/me/`: Update user profile.

## Usage in Components
- **WasteLog.js**:
  - Fetches logs and subcategories with `getWasteLogs` and `getSubCategories`.
  - Submits new logs with `addWasteLog`.
- **Dashboard.js**:
  - Fetches eco-score with `getUserScore`.
- **Profile.js**:
  - Fetches and updates profile with `getUserProfile` and `updateUserProfile`.

## Error Handling
- Components catch API errors and display user-friendly messages.
- Common errors: 401 (Unauthorized), 400 (Bad Request), 500 (Server Error).

## Authentication Flow
1. User logs in, tokens are stored in localStorage.
2. Axios interceptor adds token to subsequent requests.
3. On 401 errors, users are redirected to `/login`.
