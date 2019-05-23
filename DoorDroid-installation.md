# Asterisk SIP server
* this guide assumes you run HomeAssistant in Docker, imho the best way to run it (;-)
* Add the following to your `docker-compose` file

```
  asterisk:
    image: asterisk:testing
    network_mode: "host"
    volumes:
     - "./asterisk/conf:/etc/asterisk"
    labels:
     - "traefik.enable=false"
```

# Android
* Download and install the Android app
* Follow the onboarding wizard
* HINT: give your android phone a static ip-address, it will make things easier in the end