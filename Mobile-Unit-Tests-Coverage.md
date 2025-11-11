# Mobile Unit Test Coverage Analysis

**Project**: bounswe2025group3 - Practice App Mobile
**Analysis Date**: 2025-11-11
**Analyzed Directory**: `practice-app/mobile`

---

## 1. Source Files Inventory (MEDIUM & HIGH Priority Only)

### 1.1 API Layer
| File Path | Priority |
|-----------|----------|
| `api/auth.ts` | HIGH |
| `api/challenges.ts` | HIGH |
| `api/functions.ts` | HIGH |

### 1.2 Services Layer
| File Path | Priority |
|-----------|----------|
| `services/tokenManager.ts` | HIGH |

### 1.3 Hooks & Context
| File Path | Priority |
|-----------|----------|
| `hooks/alertContext.tsx` | HIGH |
| `hooks/authContext.tsx` | HIGH |
| `hooks/themeContext.tsx` | HIGH |
| `hooks/useStorageState.ts` | HIGH |
| `hooks/splash.tsx` | MEDIUM |
| `hooks/use-color-scheme.ts` | MEDIUM |
| `hooks/use-theme-color.ts` | MEDIUM |

### 1.4 UI Components
| File Path | Priority |
|-----------|----------|
| `components/challenges/ChallengeCard.tsx` | HIGH |
| `components/ui/safe-touchable-opacity.tsx` | HIGH |
| `components/ui/custom-alert.tsx` | MEDIUM |
| `components/ui/custom-info-alert.tsx` | MEDIUM |
| `components/ui/icon-symbol.tsx` | MEDIUM |
| `components/ui/multiple-choice.tsx` | MEDIUM |
| `components/ui/pill-button.tsx` | MEDIUM |
| `components/themed-text.tsx` | MEDIUM |

### 1.5 Constants
| File Path | Priority |
|-----------|----------|
| `constants/colors.ts` | MEDIUM |

---

## 2. Missing Test Coverage

### HIGH PRIORITY: API & Services Layer

#### `api/auth.ts`
**Test File**: `api/__tests__/auth.test.ts`

**Functions to test:**
- `login(email, password)`
  - Successful login with valid credentials
  - Failed login with invalid credentials
  - Token saving after successful login
  - Error handling for network failures

- `register(username, email, password, password2)`
  - Successful registration
  - Validation errors
  - Duplicate email/username errors
  - Password mismatch handling

- `reset_password(email)`
  - Successful password reset request
  - Invalid email handling
  - Error responses

---

#### `api/challenges.ts`
**Test File**: `api/__tests__/challenges.test.ts`

**Functions to test:**
- `getChallengeStatus(challenge, referenceDate)`
  - Returns "upcoming" for future challenges
  - Returns "active" for ongoing challenges
  - Returns "past" for ended challenges
  - Edge cases (same day start/end)

- `parseJson<T>(response, fallbackMessage)`
  - Successful JSON parsing
  - Malformed JSON handling
  - Error extraction from response data
  - Fallback message usage

- `getChallenges()`
  - Successful fetch
  - Authentication token usage
  - Error handling

- `getChallengeById(id)`
  - Successful fetch by ID
  - Invalid ID handling

- `joinChallenge(id)`
  - Successful join
  - Already joined scenario
  - Permission errors

- `leaveChallenge(id)`
  - Successful leave
  - Not participating scenario

---

#### `api/functions.ts`
**Test File**: `api/__tests__/functions.test.ts`

**Functions to test:**
- `fetchAllPages<T>(initialUrl)`
  - Single page response
  - Multi-page pagination
  - URL path extraction
  - Error handling during pagination
  - Empty results handling

- `getMyScore()`
  - Successful score fetch
  - Error handling

- `getUserProfile()`
  - Successful profile fetch
  - Error handling

- `updateUserProfile(profileData)`
  - Successful update
  - Partial updates
  - Validation errors

- `getSubcategories()`
  - Successful fetch with pagination
  - Error handling

- `getGoals()`
  - Successful fetch
  - Error handling

- `getGoalTemplates()`
  - Successful fetch
  - Error handling

- `createGoal(goalData)`
  - Successful creation
  - Validation errors

- `createGoalFromTemplate(templateId, goalData)`
  - Successful creation from template
  - Invalid template ID

- `getWasteLogs()`
  - Successful fetch
  - Error handling

- `getWasteLogById(logId)`
  - Successful fetch by ID
  - Invalid ID

- `createWasteLog(wasteLogData)`
  - Successful creation
  - Validation errors

- `updateWasteLog(logId, updateData)`
  - Successful update
  - Invalid ID

- `deleteWasteLog(logId)`
  - Successful deletion
  - Invalid ID

- `createCategoryRequest(requestData)`
  - Successful creation
  - Validation errors

---

#### `services/tokenManager.ts`
**Test File**: `services/__tests__/tokenManager.test.ts`

**Methods to test:**
- `saveTokens(accessToken, refreshToken)`
  - Tokens are saved to SecureStore

- `getAccessToken()`
  - Retrieval of access token
  - Returns null when no token exists

- `getRefreshToken()`
  - Retrieval of refresh token
  - Returns null when no token exists

- `clearTokens()`
  - Both tokens are deleted

- `hasValidTokens()`
  - Returns true when both tokens exist
  - Returns false when either token missing

- `autoLogin()`
  - Successful auto-login
  - Failed auto-login with invalid tokens
  - Returns false when no tokens

- `authenticatedFetch(endpoint, options)`
  - Successful authenticated request
  - Token refresh on 401 error
  - Concurrent requests during refresh
  - Error when no access token
  - Error when refresh fails

- `refreshAccessToken()`
  - Successful token refresh
  - Saves new tokens
  - Error handling
  - Clears tokens on failure

---

### HIGH PRIORITY: Hooks & Context

#### `hooks/alertContext.tsx`
**Test File**: `hooks/__tests__/alertContext.test.tsx`

**Components/Functions to test:**
- `AlertProvider`
  - Context provides showAlert function
  - Context provides hideAlert function
  - Initial visibility is false

- `showAlert(options)`
  - Sets alert visibility to true
  - Applies default values for missing options
  - onConfirm callback execution
  - hideAlert called after confirm

- `hideAlert()`
  - Sets visibility to false

- `useAlert()`
  - Returns context values
  - Throws error when used outside provider

---

#### `hooks/authContext.tsx`
**Test File**: `hooks/__tests__/authContext.test.tsx`

**Components/Functions to test:**
- `SessionProvider`
  - Provides session context
  - Manages loading state

- `signIn(role)`
  - Sets session
  - Sets user role

- `signOut()`
  - Clears session
  - Clears user role

- `useSession()`
  - Returns session values
  - Throws error outside provider

---

#### `hooks/themeContext.tsx`
**Test File**: `hooks/__tests__/themeContext.test.tsx`

**Components/Functions to test:**
- `ThemeProvider`
  - Loads saved theme on mount
  - Loads color blind preference
  - Calculates isDark correctly for each theme mode

- `setTheme(newTheme)`
  - Saves theme to AsyncStorage
  - Updates theme state
  - Error handling

- `setIsColorBlind(enabled)`
  - Saves preference to AsyncStorage
  - Updates state
  - Error handling

- `useTheme()`
  - Returns theme context
  - Throws error outside provider

---

#### `hooks/useStorageState.ts`
**Test File**: `hooks/__tests__/useStorageState.test.ts`

**Functions to test:**
- `setStorageItemAsync(key, value)`
  - Web localStorage setting
  - Web localStorage removal
  - Native SecureStore setting
  - Native SecureStore deletion
  - Error handling

- `useStorageState(key)`
  - Loads value from storage on mount
  - setValue updates state and storage
  - Handles web platform
  - Handles native platform

---

### MEDIUM PRIORITY: Hooks

#### `hooks/use-theme-color.ts`
**Test File**: `hooks/__tests__/use-theme-color.test.ts`

**Functions to test:**
- `useThemeColor(props, colorName)`
  - Returns prop color when provided
  - Returns theme color when no prop
  - Handles light theme
  - Handles dark theme

---

#### `hooks/use-color-scheme.ts`
**Test File**: `hooks/__tests__/use-color-scheme.test.ts`

**Functions to test:**
- `useColorScheme()`
  - Returns current color scheme
  - Responds to system changes

---

#### `hooks/splash.tsx`
**Test File**: `hooks/__tests__/splash.test.tsx`

**Components to test:**
- `SplashScreenController`
  - Hides splash when not loading
  - Doesn't hide when loading

---

### HIGH PRIORITY: UI Components

#### `components/challenges/ChallengeCard.tsx`
**Test File**: `components/challenges/__tests__/ChallengeCard.test.tsx`

**Component to test:**
- `ChallengeCard`
  - Renders challenge name correctly
  - Displays correct status badge (active/upcoming/past)
  - Shows category name when provided
  - Formats dates correctly
  - Formats goal quantity with proper locale
  - Displays participation notice when isParticipating=true
  - Action button disabled state
  - onPress callbacks
  - Description truncation at 160 chars

---

#### `components/ui/safe-touchable-opacity.tsx`
**Test File**: `components/ui/__tests__/safe-touchable-opacity.test.tsx`

**Component to test:**
- `SafeTouchableOpacity`
  - Prevents rapid double-clicks (< delay)
  - Allows click after delay period
  - Custom delay parameter
  - onPress callback execution

---

### MEDIUM PRIORITY: UI Components

#### `components/ui/custom-alert.tsx`
**Test File**: `components/ui/__tests__/custom-alert.test.tsx`

**Component to test:**
- `CustomAlert`
  - Renders when visible=true
  - Doesn't render when visible=false
  - Displays title and message
  - Cancel button calls onClose
  - Confirm button calls onConfirm
  - Confirm button text customization

---

#### `components/ui/custom-info-alert.tsx`
**Test File**: `components/ui/__tests__/custom-info-alert.test.tsx`

**Component to test:**
- `CustomInfoAlert`
  - Renders when visible=true
  - Doesn't render when visible=false
  - Displays title and message

---

#### `components/ui/multiple-choice.tsx`
**Test File**: `components/ui/__tests__/multiple-choice.test.tsx`

**Component to test:**
- `MultipleChoiceModal`
  - Renders options correctly
  - Slide-in animation
  - Slide-out animation
  - Option selection updates radio button
  - onSelect callback with selected option
  - onClose callback
  - Overlay press closes modal
  - Selected option pre-selection

---

#### `components/ui/pill-button.tsx`
**Test File**: `components/ui/__tests__/pill-button.test.tsx`

**Component to test:**
- `PillButton`
  - Renders text correctly
  - Applies custom backgroundColor
  - Applies custom borderColor
  - Applies custom textColor
  - Disabled state prevents onPress
  - onPress callback

---

#### `components/ui/icon-symbol.tsx`
**Test File**: `components/ui/__tests__/icon-symbol.test.tsx`

**Component to test:**
- `IconSymbol`
  - Renders correct MaterialIcon for each mapping
  - Applies size prop
  - Applies color prop
  - Applies style prop

---

#### `components/themed-text.tsx`
**Test File**: `components/__tests__/themed-text.test.tsx`

**Component to test:**
- `ThemedText`
  - Applies theme color correctly
  - type='default' styles
  - type='title' styles
  - type='defaultSemiBold' styles
  - type='subtitle' styles
  - type='link' styles
  - Light/dark color props override

---

### MEDIUM PRIORITY: Constants

#### `constants/colors.ts`
**Test File**: `constants/__tests__/colors.test.ts`

**Functions to test:**
- `useColors()`
  - Returns colorBlind colors when isColorBlind=true
  - Returns colorBlind colors when theme='colorBlind'
  - Returns dark colors when isDark=true
  - Returns light colors by default

---

## 3. Task Split (Two Independent Tasks)

### TASK 1: API Layer, Services & Core Hooks

**Scope:**
- All API files (auth.ts, challenges.ts, functions.ts)
- Service layer (tokenManager.ts)
- Core context hooks (alertContext.tsx, authContext.tsx, themeContext.tsx, useStorageState.ts)
- Theme hooks (use-theme-color.ts, use-color-scheme.ts, splash.tsx)

**Test Files to Create:**
1. `api/__tests__/auth.test.ts`
2. `api/__tests__/challenges.test.ts`
3. `api/__tests__/functions.test.ts`
4. `services/__tests__/tokenManager.test.ts`
5. `hooks/__tests__/alertContext.test.tsx`
6. `hooks/__tests__/authContext.test.tsx`
7. `hooks/__tests__/themeContext.test.tsx`
8. `hooks/__tests__/useStorageState.test.ts`
9. `hooks/__tests__/use-theme-color.test.ts`
10. `hooks/__tests__/use-color-scheme.test.ts`
11. `hooks/__tests__/splash.test.tsx`

**Required Mocks:**
- `@react-native-async-storage/async-storage`
- `expo-secure-store`
- `fetch` API
- Context providers

---

### TASK 2: UI Components

**Scope:**
- Challenge components (ChallengeCard.tsx)
- UI components (custom-alert, custom-info-alert, multiple-choice, pill-button, safe-touchable-opacity, icon-symbol)
- Themed components (themed-text)
- Color utilities (useColors from colors.ts)

**Test Files to Create:**
1. `components/challenges/__tests__/ChallengeCard.test.tsx`
2. `components/ui/__tests__/custom-alert.test.tsx`
3. `components/ui/__tests__/custom-info-alert.test.tsx`
4. `components/ui/__tests__/multiple-choice.test.tsx`
5. `components/ui/__tests__/pill-button.test.tsx`
6. `components/ui/__tests__/safe-touchable-opacity.test.tsx`
7. `components/ui/__tests__/icon-symbol.test.tsx`
8. `components/__tests__/themed-text.test.tsx`
9. `constants/__tests__/colors.test.ts`

**Required Mocks:**
- `@react-native-community/blur`
- `@expo/vector-icons`
- Theme context
- Color scheme hooks

---

## 4. Testing Setup Requirements

### Install Dependencies
```bash
cd practice-app/mobile
npm install --save-dev jest @testing-library/react-native @testing-library/jest-native @types/jest jest-expo
```

### Create Jest Configuration
Create `jest.config.js`:

```javascript
module.exports = {
  preset: 'jest-expo',
  transformIgnorePatterns: [
    'node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)'
  ],
  setupFilesAfterEnv: ['@testing-library/jest-native/extend-expect'],
  collectCoverageFrom: [
    '**/*.{ts,tsx}',
    '!**/*.d.ts',
    '!**/node_modules/**',
    '!**/.expo/**',
    '!**/coverage/**',
    '!**/app/**',
  ],
  testMatch: [
    '**/__tests__/**/*.test.{ts,tsx}',
    '**/*.test.{ts,tsx}'
  ],
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx'],
  testEnvironment: 'node',
};
```

### Update package.json
Add test scripts:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:task1": "jest api services hooks",
    "test:task2": "jest components constants"
  }
}
```

### Create Setup File (Optional)
Create `jest.setup.js`:

```javascript
import '@testing-library/jest-native/extend-expect';

jest.mock('expo-secure-store');
jest.mock('@react-native-async-storage/async-storage');
jest.mock('expo-router');
jest.mock('expo-haptics');
jest.mock('expo-linking');

global.console = {
  ...console,
  warn: jest.fn(),
  error: jest.fn(),
};
```

---