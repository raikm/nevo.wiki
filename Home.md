Welcome to the HomeApp wiki!


# Planned Component Structure and Communication

![componentdiagramm_homeapp](https://user-images.githubusercontent.com/23355792/110523529-84107e80-8112-11eb-82c6-e7d1fbe95e38.png)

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
