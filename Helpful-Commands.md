## generate SVG Icons for vue-svgicon

```npm run generate-icons```

## run unit tests

```npm run test:unit-watch```

## (re-)build docker container

```sudo docker build -t pi/homepanorama .```

## copy database from docker container

```sudo docker cp home-django-server:/code/panorama_data.sqlite3 /mnt```

## run docker container with local config

```docker run -d —network=host —name home-assistant -v /home/pi/Documents/Docker/Home_Assistant:/config  homeassistant/home-assistant```


