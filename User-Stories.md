# User Stories for AmbientWeather

### User Story 1: Real-Time Weather Integration

**As a** user,  
**I want** the AmbientWeather application to retrieve real-time weather data from a reliable weather API,  
**so that** my indoor lighting can dynamically adjust to reflect the current outdoor weather conditions.

**Acceptance Criteria:**

- The system fetches weather data every 10 minutes.
- The weather data includes conditions such as sunny, cloudy, rainy, and snowy.
- The lighting changes within 30 seconds of fetching new data.

### User Story 2: Dynamic Lighting Adjustment

**As a** user,  
**I want** the indoor lighting to adjust dynamically based on real-time weather data,  
**so that** my indoor environment always reflects the current weather conditions, enhancing my comfort and well-being.

**Acceptance Criteria:**

- The lighting adjusts to different weather conditions (e.g., bright for sunny, dim for cloudy, blue for rainy).
- Transitions between lighting states are smooth and not abrupt.
- Lighting adjustments consider the time of day to avoid excessive brightness at night.

### User Story 3: Customizable Lighting Preferences

**As a** user,  
**I want** to customize my lighting preferences for different weather conditions,  
**so that** I can have a personalized indoor environment that suits my specific needs and preferences.

**Acceptance Criteria:**

- Users can set preferred lighting levels and colors for each weather condition.
- The settings are saved and persist across sessions.
- Users can reset to default settings at any time.

### User Story 4: Basic Scheduling

**As a** user,  
**I want** to schedule when the dynamic lighting adjustments should be active,  
**so that** I can control the system’s operation according to my daily routine.

**Acceptance Criteria:**

- Users can create, edit, and delete schedules.
- The schedule includes start and end times for dynamic adjustments.
- The system adheres to the user

### User Story 5: User Authentication with OAuth

**As a** user,  
**I want** to securely log in to the AmbientWeather application using OAuth,  
**so that** my personal settings and preferences are protected and accessible only by me.

**Acceptance Criteria:**

- The system supports OAuth login with major providers (e.g., Google, Facebook).
- Users can log in and log out securely.
- User data and preferences are only accessible after authentication.