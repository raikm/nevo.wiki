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



### Some integration ideas

To just name a few for the dashboard:

- Integration of a package tracker: see upcoming deliveries and if “delivery today” show it in your *inbox* (tracking [api](https://extcall.17track.net/de))
- Integration of a plant-overview-board (works with [xiaomi plant sensors](https://de.gearbest.com/other-garden-supplies/pp_373947.html) to get current plant information)
- Integration of scene control: control common scenes like “coming home”, “start cleaning” (e.g. integrate with openhab)
- Integration of public transport information: show upcoming trains or buses: e.g.: create routines for mornings to see schedules (use public transport apis from local cities)

*see the [Kanbanboard](https://github.com/raikm/homepanorama/projects/2) for more ideas.*
