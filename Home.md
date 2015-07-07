Welcome to the msg-prototype-2 wiki!

See https://gist.github.com/myeisha/97a4ea8ffb4aea4dde65

### Server
./msgpd -config=config.toml

### Commandline usage
```
./msgpc  newRandom save randomdevice.conf
./msgpc  load randomdevice.conf heartbeat print save randomdevice.conf
# Register device 
./msgpc  load randomdevice.conf heartbeat print save randomdevice.conf
./msgpc  load randomdevice.conf genSensors 3 registerSensors save randomdevice.conf
./msgpc  load randomdevice.conf sendUpdates 1s -1
```                         