## Project Structure

### Folder & File Structure
```
MobileApp/
├── app/
│   ├── (tabs)/
│   │   ├── index.tsx
│   │   ├── _layout.tsx
│   │   ├── waste/
│   │   │   ├── index.tsx
│   │   │   ├── _layout.tsx
│   │   │   ├── add.tsx
│   │   │   ├── custom_category_request.tsx
│   │   │   └── [id].tsx
│   │   ├── goals/
│   │   │   ├── index.tsx
│   │   │   ├── _layout.tsx
│   │   │   ├── add.tsx
│   │   │   ├── templates.tsx
│   │   │   └── [id].tsx
│   │   ├── profile/
│   │   │   ├── index.tsx
│   │   │   ├── _layout.tsx
│   │   │   ├── edit.tsx
│   │   │   ├── change-password.tsx
│   │   │   ├── jwt-debug.tsx
│   │   │   ├── role-test.tsx
│   │   │   ├── admin-diagnostics.tsx
│   │   │   └── admin-endpoints-test.tsx
│   │   ├── moderator/
│   │   │   ├── index.tsx
│   │   │   ├── _layout.tsx
│   │   │   ├── category-requests.tsx
│   │   │   └── user-management.tsx
│   │   ├── admin/
│   │   │   ├── index.tsx
│   │   │   ├── _layout.tsx
│   │   │   ├── users.tsx
│   │   │   ├── user-management.tsx
│   │   │   └── category-requests.tsx
│   │   └── forum/
│   │       ├── index.tsx
│   │       └── _layout.tsx
│   ├── (welcome)/
│   │   ├── index.tsx
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── _layout.tsx
│   ├── +not-found.tsx
│   ├── tokenManager.ts
│   └── UserContext.tsx
├── components/
│   ├── ui/
│   │   ├── IconSymbol.tsx
│   │   ├── styles.ts
│   │   └── TabBarBackground.tsx
│   ├── ThemedView.tsx
│   ├── ThemedText.tsx
│   ├── CustomAlert.tsx
│   └── HapticTab.tsx
├── constants/
│   ├── api.ts
│   └── Colors.ts
├── hooks/
│   ├── useRoleProtection.ts
│   ├── useThemeColor.ts
│   ├── useColorScheme.ts
│   └── useColorScheme.web.ts
├── assets/
│   ├── images/
│   └── fonts/
├── app.json
├── package.json
├── package-lock.json
├── api_schema.yaml
├── .gitignore
├── README.md
└── README-ROLE-BASED-ACCESS.md
```

## Setup Guide

### Prerequisites
- Node.js: v18.x or later
- Expo CLI: Latest version
- Git: For cloning the repository
- Backend API: Running at http://127.0.0.1:8000/api/
- Android Studio (for Android development)
- Xcode (for iOS development, macOS only)

### Installation
1. Clone the Repository:
```bash
git clone https://github.com/bounswe/bounswe2025group3.git
cd practice-app/MobileApp
```

2. Install Dependencies:
```bash
npm install
```

3. Configure Environment:
- Ensure the backend API is running
- API base URL is configured in constants/api.ts
- Set up environment variables if needed

### Running the Application
1. Development Mode:
```bash
npx expo start
```
- Opens Expo Dev Tools in your browser
- Scan QR code with Expo Go app on your device
- Or press 'a' for Android emulator or 'i' for iOS simulator

2. Build for Production:
```bash
npx expo build:android  # For Android
npx expo build:ios      # For iOS
```

## Component Overview

### Core Components
- **_layout.tsx**: Root layout component, handles navigation structure
- **UserContext.tsx**: Manages global user state and authentication
- **tokenManager.ts**: Handles JWT token management and API authentication

### Page Components
- **Welcome Screens**:
  - Login
  - Registration
  - Welcome

- **Tab Screens**:
  - Waste Logging
  - Goals
  - Profile

### Reusable Components
- **ThemedView**: Base component for themed containers
- **ThemedText**: Text component with theme support
- **CustomAlert**: Custom alert dialog component
- **HapticTab**: Tab component with haptic feedback

## State Management

### Context API
- **UserContext**: Manages:
  - Authentication state
  - User profile data
  - Token management
  - Role-based access control

### Local State
- Uses React's useState and useEffect hooks
- Component-specific state management
- Form state handling

## API Integration

### Configuration
- Base URL: Configured in constants/api.ts
- Token Management: Handled by tokenManager.ts
- Authentication: JWT-based with refresh token support

### Key Endpoints
1. **Authentication**:
   - POST /api/auth/login
   - POST /api/auth/register
   - POST /api/auth/reset-password

2. **Waste Management**:
   - GET /api/waste/logs
   - POST /api/waste/logs
   - GET /api/waste/categories
   - GET /api/waste/eco-scores

3. **Goals**:
   - GET /api/goals
   - POST /api/goals
   - PUT /api/goals/:id
   - GET /api/goals/templates

4. **User Profile**:
   - GET /api/users/profile
   - PUT /api/users/profile
   - GET /api/users/settings

### Error Handling
- Implement proper error boundaries
- Handle network errors
- Manage API response errors
- Provide user feedback

## Navigation

### Tab Navigation
- Bottom tab bar with:
  - Waste Log
  - Goals
  - Profile

### Stack Navigation
- Welcome flow
- Authentication screens
- Modal screens

### Protected Routes
- Role-based access control
- Authentication checks
- Redirect handling

## Theming and Styling

### Theme System
- Custom color schemes
- Consistent styling across components

### Components
- ThemedView for containers
- ThemedText for typography
- Custom styling for specific components

## Error Handling

### API Errors
- Network error handling
- Authentication error management
- User-friendly error messages

### Form Validation
- Input validation
- Error state management
- User feedback

## Performance Optimization

### Best Practices
1. **Rendering Optimization**:
   - Use React.memo
   - Implement useMemo and useCallback
   - Optimize re-renders

2. **Image Optimization**:
   - Use appropriate image formats
   - Implement lazy loading
   - Cache images

3. **Network Optimization**:
   - Implement request caching
   - Use pagination
   - Optimize payload size

## Security Guidelines

### Authentication
- Secure token storage
- Implement biometric authentication
- Handle session management

### Data Protection
- Encrypt sensitive data
- Implement secure storage
- Follow OWASP guidelines

### API Security
- Validate all inputs
- Implement rate limiting
- Use HTTPS

## Deployment

### Android
1. Generate keystore
2. Configure app.json
3. Build APK/AAB
4. Test on multiple devices
5. Submit to Play Store

### iOS
1. Configure certificates
2. Set up provisioning profiles
3. Build IPA
4. Test on devices
5. Submit to App Store

## Troubleshooting

### Common Issues
1. **Build Errors**:
   - Clear node_modules and reinstall
   - Check Expo version compatibility
   - Verify environment setup

2. **API Connection**:
   - Verify backend is running
   - Check API base URL
   - Validate network connectivity

3. **Authentication**:
   - Clear app data
   - Check token validity
   - Verify credentials

4. **Performance Issues**:
   - Check memory usage
   - Monitor network requests
   - Analyze render performance

5. **Platform-Specific Issues**:
   - iOS-specific bugs
   - Android-specific bugs
   - Cross-platform compatibility

## Future Improvements

### Planned Features
1. Offline support
2. Push notifications
3. Enhanced analytics
4. Performance optimizations
5. Advanced waste tracking
6. Social features
7. Gamification elements

### Known Limitations
1. Current feature set
2. Platform-specific considerations
3. API integration points
4. Performance constraints
5. Security considerations 