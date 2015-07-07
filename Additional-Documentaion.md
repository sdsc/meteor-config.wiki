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