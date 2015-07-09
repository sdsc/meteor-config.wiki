# Additional Documentaion

## Fixing Pi Problems:

* ### **Changing network names**
It is confusing to refer to each raspberry pi by their ip addresses, but all their network names are "raspberrypi". In order to make the raspberry pi naming simpler, the hostname of each pi was set to their respective location in the cluster (0-4 from left to right, 0-2 from bottom to top).

1. sudo nano /etc/hostname
2. change raspberrypi to respective tile name (tile-X-Y) (X is 0-4) (Y is 0-2)
3. save and exit file with ctrl-X and Y to save
4. sudo nano /etc/hosts
5. on the line that says raspberrypi, change to the respective tile name
6. save and exit file with ctrl-X and Y to save
7. sudo shutdown -r now (reboots the pi)


* ### **Keeping the Pi from Sleeping**
To keep the pi from sleeping and closing the monitors, change the following configuration file:

1. sudo nano /etc/lightdm/lightdm.conf
2. scroll down to [SeatDefaults]
3. add xserver-command=X -s 0 dpms (to the line underneath [SeatDefaults])
4. save and exit file with ctrl-X and Y to save
5. sudo shutdown -r now (reboots the pi)


* ### **Network Configuration**
To configure the pi for network access in the sandbox server, change the following configuration file:

1. sudo nano /etc/network/interfaces
2. change the code to look like this:
Configuration for network access

auto lo
iface lo inet loopback

auto eth0
allow-hotplug eth0

iface eth0 inet static
address 10.0.0.250 (Change this address for each pi)
netmask 255.255.255.0
gateway 10.0.0.1

auto wlan0
allow-hotplug wlan0
iface wlan0 inet static
address 10.0.0.250 (Change this address for each pi)
netmask 255.255.255.0
gateway 10.0.0.1
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
auto wlan1

allow-hotplug wlan1
iface wlan1 inet manual
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

3. Ctrl-X and Y to save and exit the file
4. Make sure the ethernet cable from the ethernet switch are connected to port C on the wall and the ethernet cable from meteor are connected to port B on the wall
5. Start the sandbox server