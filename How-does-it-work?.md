Bluetooth
---------
While the app is running, it performs a regular Bluetooth scan for other devices running Ensichat. By default, this is done every 15 seconds. When devices find each other, they will connect, and exchange messages.

Internet
--------
Devices connect to the bootstrap node. The bootstrap node forwards messages between connected devices. You can also [run your own server](https://github.com/Nutomic/ensichat/wiki/Running-your-own-server).

Routing
-------
When a message is sent, it will be forwarded to all connected devices. They in turn forward it to all devices they are connected to. This assures every message will eventually reach the target device.

[Wikipedia article on Flood Routing](https://en.wikipedia.org/wiki/Flooding_%28computer_networking%29)

For detailed information, read the [protocol definition](https://github.com/Nutomic/ensichat/blob/master/PROTOCOL.md).