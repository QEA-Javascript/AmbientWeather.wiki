# Software Requirements Document

## Vision
WeatherAmbient seamlessly integrates real-time weather data with indoor lighting, creating a harmonious environment. It addresses the dissonance between indoor and outdoor atmospheres by dynamically adjusting lighting based on current weather conditions. WeatherAmbient enhances user comfort and well-being, providing a personalized and weather-responsive indoor experience.

## Scope
### IN
- Real-time Weather Integration
- Dynamic Lighting Adjustment
- User Settings
- Scheduling

### OUT
-IoT Integration: WeatherAmbient will not integrate directly with IoT devices such as thermostats or smart speakers but with rasperby pi picon


## Minimum Viable Product (MVP)
### MVP Functionality
- Retrieve real-time weather data
- Dynamically adjust indoor lighting
- Allow users to customize lighting preferences
- Implement basic scheduling
- OAuth for user login authentication

### Stretch Goals
- Support for advanced lighting effects
- Mobile app companion
- Integration with smart home platforms

## Functional Requirements
- User Authentication
- Weather Data Retrieval
- Lighting Control
- Customization

## Data Flow
1. Basic end CLI authenticates user.
3. App fetches real-time weather data.
4. App processes weather data and adjusts lighting.
5. Lighting settings are updated based on weather and user preferences.
6. Users can customize settings or schedule adjustments.

## Non-Functional Requirements
### Security
- Implement user authentication using encryption protocols.

### Usability
- Prioritize user-friendly interface with intuitive controls.
