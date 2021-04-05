## Connecting to broker
The broker is running in the raspberry pi which has an assigned IP of 192.168.1.135. To get it up and running just turn on the rpi and after it boots up the broker should be up and running. If you have any problems, just ssh into the rpi and run `pm2 status` to see if the process is running and if it isn't `pm2 log` to see the broker's log.

## Resources
Aedes is a MQTT broker for node [aedes](https://github.com/moscajs/aedes/blob/master/example.js)

Mosquitto is the most used broker for MQTT [mosquito](https://mosquitto.org/man/mosquitto-8.html)

Node-RED is a flow-based development tool for visual programming developed originally by IBM for wiring together hardware devices, APIs and online services as part of the Internet of Things. Node-RED provides a web browser-based flow editor, which can be used to create JavaScript functions. [node-red](https://nodered.org/)

Still not sure what this does but might be useful [mqtt-node](https://www.npmjs.com/package/mqtt#api)

Node red video [node-red](https://www.youtube.com/watch?v=WxUTYzxIDns&t=478s)

MQTT basics [mqtt](https://www.youtube.com/watch?v=EIxdz-2rhLs&t=5s)

Building IoT project with NodeJS [nodejs](https://betterprogramming.pub/how-to-design-a-complete-iot-solution-using-node-js-674787409e57)

[MQTT Multiplatform Client](http://workswithweb.com/html/mqttbox/downloads.html)