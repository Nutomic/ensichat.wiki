## Simple Setup

Download and extract the [release](https://github.com/Nutomic/ensichat/releases). On the command line, execute `./bin/ensichat-server` (Unix) or `./bin/ensichat-server.bat` (Windows). Ensichat will automatically connect to other devices and exchange messages. To connect an Android device to your server, enter the IP:Port in Settings -> Servers (the default port is 26344).

To support the network, please consider running a permanent, public server.

## Installing as a Service

These instructions are for Ubuntu, tested with Ubuntu 15.10.

First, download the same release as above and extract it. Copy the start script in `/bin/ensichat-server` to `/usr/bin/ensichat`. Then, copy all files in the `lib/` folder into `/usr/lib/`. Finally, copy the systemd unit defintion from `etc/linux-systemd/` into `/lib/systemd/system/`.
```
useradd ensichat
mkdir /var/lib/ensichat
chown ensichat:ensichat /var/lib/ensichat
```

Ensichat will now start automatically on boot, and you can use `service ensichat start/stop/restart` to manage the service.

## Default Servers

46.101.249.188:26344 (provided by @nutomic)
46.101.238.107:26344 (provided by @nutomic)

Please contact me to have your server added to the defaults.