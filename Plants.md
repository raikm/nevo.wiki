# Infrastructure 

## Hardware

* raspberry pi's distributed in the household (since the bluetooth signal is not the strongest)
* miflora sensors

## API 

* one server running on docker
* receives data from pi's every x hours

* raspberry pi's run js application that sends data from plant sensors to api
    * discover nearby sensors
    * request data from sensor
    * uses library: https://github.com/ChrisScheffler/miflora




