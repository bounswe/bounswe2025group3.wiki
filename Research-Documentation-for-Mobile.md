# Research Documentation

This section provides insights into the technologies, architecture, and design decisions behind the Greener mobile application.

## Technology Stack

### Overview
The Greener mobile application is built using React Native with Expo, providing a cross-platform solution that ensures a smooth user experience while maintaining development efficiency.

### Core Technologies
- **React Native (v0.79.2)**: Facebook's framework for building native mobile applications using React, chosen for its cross-platform capabilities and alignment with our web frontend.
- **Expo (v53.0.8)**: A platform for universal React applications that simplifies development with pre-built native components and development tools.
- **React Navigation (v7.1.6)**: Powers the tab-based and stack navigation, enabling seamless movement between screens.
- **AsyncStorage (v2.1.2)**: Handles persistent storage for user preferences and temporary data.
- **SecureStore (v14.2.3)**: Securely stores sensitive data like authentication tokens.
- **TypeScript**: Provides static typing to ensure code quality and reduce runtime errors.

### UI Components
- **Expo Vector Icons (v14.1.0)**: Comprehensive icon set used throughout the app.
- **Expo Linear Gradient (v14.1.4)**: Creates visually appealing gradient backgrounds.
- **React Native Gesture Handler (v2.24.0)**: Handles touch interactions and gestures.
- **React Native Reanimated (v3.17.4)**: Powers smooth animations throughout the UI.

### Testing
- **Manual Testing**: Currently using Expo Go to test on physical devices and simulators.
- **Planned Unit Testing**: Configuration for Jest to test components and services.

### Why This Stack?
- **React Native with Expo**: Aligns with our web frontend's React technology, enabling knowledge sharing across teams.
- **TypeScript**: Provides robust type safety, catching errors early in development.
- **Expo**: Accelerates development with simplified native module access and easy testing across devices.
- **React Navigation**: Industry standard for navigation in React Native apps, offering flexible and customizable navigation patterns.

## Architecture

### Overview
The Greener mobile app follows a feature-based architecture with clearly separated concerns, utilizing React Native and Expo's strengths for component modularity.

### Directory Structure
- **app/**: Uses the Expo Router file-based routing system
  - **(tabs)/**: Main application tabs (Dashboard, Waste, Goals, Profile)
  - **(welcome)/**: Authentication and onboarding screens
  - **_layout.tsx**: Root layout configuration
  - **UserContext.tsx**: Global user state management
  - **tokenManager.ts**: Authentication token handling
- **components/**: Reusable UI components organized by feature
- **constants/**: Application constants, including API endpoints
- **services/**: API service functions for communicating with the backend
- **hooks/**: Custom React hooks for shared functionality
- **assets/**: Static assets like images and fonts

### Component Hierarchy
- **_layout.tsx**: Root component, sets up navigation and context providers
- **Tabs**: Top-level components like Home, Waste Management, Goals, Profile
- **Common Components**: ThemedView and ThemedText for consistent styling
- **Feature Components**: EnvironmentalNews, EnvironmentalStat for dashboard elements

### Data Flow
- **API Communication**: Uses the TokenManager for authenticated requests to the backend
- **State Management**: 
  - UserContext maintains global user information and authentication state
  - Component-level state for screen-specific data using React's useState
  - Callbacks and prop-drilling for parent-child communication
- **Persistence**: Combination of AsyncStorage and SecureStore for different data types

### Routing
- Uses Expo Router for file-based routing
- Tab navigation for main screens (Home, Waste, Goals, Profile)
- Stack navigation for drill-down views within each section

### Scalability Considerations
- Modular components allow easy addition of new features
- Role-based architecture simplifies adding privileged features
- TypeScript interfaces ensure consistency across components

## Design Decisions

### React Native with Expo
- **Why**: Aligns with our web frontend's React ecosystem while providing native mobile capabilities
- **Impact**: Faster development cycles, easier debugging, and cross-platform support
- **Trade-offs**: Some limitations on native module access, slightly larger app size

### TypeScript Integration
- **Why**: Provides static typing, improving code quality and maintainability
- **Alternative Considered**: Plain JavaScript (faster to write but more prone to runtime errors)

### Authentication Implementation
- **Why**: JWT-based authentication with secure storage and automatic token refresh
- **Implementation**: Custom TokenManager class handling token lifecycle
- **Security**: SecureStore for encrypted token storage, intercepting requests for authorization

### Role-Based Access Control
- **Why**: Different user types (User, Moderator, Admin) require different permissions
- **Alternative Considered**: Page-level checks (less maintainable and more error-prone)
- **Implementation**: 
  - useRoleProtection hook for route protection
  - Conditional tab rendering based on roles
  - Role-protected API requests

### State Management Approach
- **Why**: Context API over Redux for simpler state management needs
- **Alternative Considered**: Redux (more powerful but over-engineered for current needs)
- **Impact**: Cleaner codebase, easier to understand flow of data

### Styling System
- **Why**: Themed components ensure UI consistency across the app, ensuring visual coherence of different components of the project (Frontend-Mobile)
- **Implementation**: ThemedView and ThemedText wrappers around base components
- **Alternative Considered**: Styled-components (requires additional dependency)

