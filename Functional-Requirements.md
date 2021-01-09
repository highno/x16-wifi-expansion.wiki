This page collects all functional requirements.
We are designing top down, so the requirements start off as simple sentences of desired behaviour and will be detailed later on.

To have some kind of order, this list will work with sections of different topics.

Overall functionality:

* must connect to WiFi networks
* must offload TCP/IP (from X16)
* must manage http and https connections
* should enable bluetooth access
* must provide low level access to functionality
* should provide high level access to functionality
* should provide multiplayer gaming abstraction (for LAN games and WAN games)
* should provide MQTT interface to MQTT broker
* new firmware must be installable over the air, triggered by X16 interface

X16 interface usage:

* data transfers must be done by reading from an auto increment data out register
* the interface must make two sets of data registers available, one for each direction
* BASIC must use open/print/input interface to access data
* BASIC must access different (sub-)channels for controlling the card
* the card must provide access to at least these seperate functional sets: 
    * WiFi configuration
    * System configuration
    * UDP connectivity
    * TCP connectivity
    * HTTP/HTTPS transfers and precalculated/filtered elements
    * MQTT events
    * Multiplayer Gaming Layer (local/remote)
    * DEBUG interface 

Behaviour:

* 

Security:

* 


