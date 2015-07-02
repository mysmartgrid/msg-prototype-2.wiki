The MSGp service is broadly structured into four components: user/value database handling, device database handling, the API, and a hub providing for communication between concurrent api connections.

## User/value database

The user/value database resides in the `db` package. `db/interfaces.go` contains the list of interfaces to the database: there are Users, which have Devices, which have Sensors, which have Values. Data for users, devices and sensors is stored in a BoltDB instance. Sensor values are stored in an InfluxDB instance.

All access to the user database is handled through the Tx object, which behaves a lot like a BoltDB transaction. Access to the influx value database is handled both through User objects attached to transaction (for loading values) and the Db object (for storing values).

Since Users, Devices and Sensors form a hierarchy, removing an instance of any object automatically removes all instances of nested objects. Timeseries in InfluxDB belonging to sensors are deleted when the sensor itself is deleted.

## Device database

The device database lives in the `regdev` package. Like the user database, the device database behave a lot like a BoltDB database. Every physical (or logical) devices that wants to talk to the MSGp service will require an entry in the device database, which stores management and health information of the devices.

In particular, network configurations are stored in the database to allow configuration of devices through a web interface. Health information is stored in the form of heartbeats, which the device may send at any time to retrieve configuration information and inform the service about its current status (including statistics like current memory usage, uptime and so on).

The device database also stores to which user a device has been connected as part of the device configuration information.

## API

The API handles all communication between servers and clients. There are three different APIs, each handling a subset of operations:

* the regdev API (in `regdev/deviceserver.go` handles device configuration, heartbeat and lifecycle management
* the websocket API (in `wsapi.go`) handles everything websocket related (sending updates, retrieving values for display, ...)
* the user API (in `cmd/msgpd/main.go`) handles user-visible configuration of devices and sensors

The websocket API is subdivided into a User API and a Device API.

### websocket User API

The user API is used mainly by the sensor graphing page of the web interface. Each instance of the graphing page opens a websocket connection linked to the logged in user. This connection is then used to request all currently known sensor metadata for display, to retreive and receive recorded sensor values, and to request that devices send realtime updates for sensors which support it.

The device API handles all device actions that involve sensors and sensor values. With the device API, sensors can be created and removed, sensor metadata can be changed and sensor values can be sent.

## Hub

The hub (in `hub/hub.go`) is used to allow different connections pertaining to the same user to communicate with each other. To do so, every connection that is interested in communication may listen on the hub by subscribing to topics, or it may send messages with arbitrary message content to a specific topic.

The hub is used by the user and device API to broadcast updates of sensors values, sensor metadata and other information.