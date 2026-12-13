# plant-mqtt-gateway
Edge IIoT gateway for steel production lines: Node-RED collects data from WinCC 7.5 (OPC UA &amp; OPC DA), InTouch (DDE) and S7-400 PLCs, maps it to a single MQTT/JSON format, and buffers it in RabbitMQ with store-and-forward, self-healing read loops and health monitoring.
