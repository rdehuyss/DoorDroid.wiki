# Asterisk SIP server
This guide assumes you run HomeAssistant in Docker, imho the best way to run it (;-)

## Update `docker-compose.yml` file
Add the following to your `docker-compose` file

```
  asterisk:
    image: asterisk:testing
    network_mode: "host"
    volumes:
     - "./asterisk/conf:/etc/asterisk"
    labels:
     - "traefik.enable=false"
```

## SSL certificates
TODO: how to create SSL certificates so that you can use chome audio (only works if using https and wss)

## Configuration
Asterisks needs the following 5 files to work:

### sip.conf
Provides general configuration like IP-address and all allowed users.
```
[general]
externip = 192.168.1.61
media_address=192.168.1.61
localnet=192.168.0.0/255.255.0.0;
nat=yes
transport=udp,tcp,ws,wss
directmedia=no
icesupport=yes

[21]
permit=192.168.1.0/255.255.255.0
type=friend
context=phones
host=dynamic
secret=test123
nat=no

[22]
permit=192.168.1.0/255.255.255.0
type=friend
context=phones
host=dynamic
secret=test123
avpf=yes ; Tell Asterisk to use AVPF for this peer
icesupport=yes ; Tell Asterisk to use ICE for this peer
directmedia=no ; Asterisk will relay media for this peer
transport=wss ; Asterisk will allow this peer to register WebSockets
force_avp=yes ; Force Asterisk to use avp. Introduced in Asterisk 11.11
dtlsenable=yes ; Tell Asterisk to enable DTLS for this peer
dtlsverify=no ; Tell Asterisk to verify DTLS fingerprint
dtlscertfile=/etc/asterisk/keys/asterisk.pem ; Tell Asterisk where your DTLS cert file is
dtlsprivatekey=/etc/asterisk/keys/asterisk.key
dtlscafile=/etc/asterisk/keys/ca.crt
dtlssetup=actpass ; Tell Asterisk to use actpass SDP parameter when setting up DTLS
rtcp_mux=yes ; Tell Asterisk to do RTCP mux
nat=force_rport,comedia

[23]
permit=192.168.1.0/255.255.255.0
type=friend
context=phones
host=dynamic
secret=test123
nat=force_rport,comedia

```

### extensions.conf
```
[globals]

[general]

[internal]
exten => _XX,1,Dial(SIP/${EXTEN})

[phones]
include => internal
```

### httpd.conf
```
;http.conf
[general]
enabled=yes
bindaddr=0.0.0.0 ; Replace this with your IP address
bindport=8088 ; Replace this with the port you want to listen on
tlsenable=yes
tlsbindaddr=0.0.0.0:8089 ; Replace this with your IP address
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlsprivatekey=/etc/asterisk/keys/asterisk.key
enablestatic=yes
```

### modules.conf
```
[modules]
autoload=yes
```

### rtp.conf
```
[general]
rtpstart=10000
rtpend=10010
```

# Android
* Download and install the Android app
* Follow the onboarding wizard
* HINT: give your android phone a static ip-address, it will make things easier in the end