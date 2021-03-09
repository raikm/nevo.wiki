Welcome to the HomeApp wiki!



# Planned Component Structure and Communication

![Componenten Diagramm](/doc/componentdiagramm_homeapp-2.svg?)

## Backend Docker Container
* Sonos Websocket
* Sonos API node server
* Hafas Websocket
* Homeassistant for device controls
* Django Server
    * plant data
    * scripting data
    * package tracker
    * health data management
    * AutomationTools

## External APIs
* https://openweathermap.org
* https://developers.aftership.com/reference/overview


## Clients
* Electron Vue App for Mac or Windows
* Vue Client for web interface for tablets
