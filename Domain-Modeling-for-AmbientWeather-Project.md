# Domain Model for AmbientWeather Project

## Entities and Relationships

### Main Entities:
1. **User**
2. **Weather**
3. **Lighting**
4. **Device**

### Relationships:
- A **User** interacts with the **Device**.
- The **Device** gathers **Weather** data.
- The **Device** controls **Lighting** based on **Weather** data from the API.

### Domain Model:

#### User (1) --- (M) Device
- A user can have multiple devices.

#### Device (1) --- (M) Weather
- A device can gather multiple weather data entries.

#### Device (1) --- (M) Lighting
- A device can control multiple lighting entries.

## Detailed Domain Description

1. **User Entity**: Represents a person who uses the AmbientWeather application. Each user can have multiple devices (such as weather stations or smart lighting systems).

2. **Device Entity**: Represents a piece of hardware that the user interacts with. Devices gather weather data and control lighting settings. Each device is associated with one user but can have multiple weather and lighting entries.

3. **Weather Entity**: Represents weather data collected by a device. Each weather entry includes temperature, humidity, a description (e.g., clear sky, rain), and the timestamp of the data collection. This data is associated with a specific device.

4. **Lighting Entity**: Represents the lighting settings controlled by a device. Each lighting entry includes the color, intensity, mode (e.g., bright, dim), and the timestamp of when the setting was applied. This data is associated with a specific device.
