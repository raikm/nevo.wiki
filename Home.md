Welcome to the HomeApp wiki!


# Planned Component Structure and Communication

![componentdiagramm_homeapp-2](https://user-images.githubusercontent.com/23355792/110523422-5deade80-8112-11eb-8f4b-db263d5de72d.png)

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
