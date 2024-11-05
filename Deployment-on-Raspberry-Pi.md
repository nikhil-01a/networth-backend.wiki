# Deployment Steps for Raspberry Pi

## 1. Setup on Raspberry Pi

### Enable SSH Server on Raspberry Pi

Login to Raspberry Pi using the monitor and in Raspberry Pi's terminal enable SSH Server

```
sudo systemctl enable ssh
```
```
sudo systemctl start ssh
```

### Alternatively: 
On a fresh installation, SSH is disabled by default on Raspberry Pi OS. If you’re setting up the Pi headlessly, you can enable SSH by creating an empty file named ssh in the /boot directory on the microSD card:
#### Steps:
1. Insert the SD card into another computer.
2. Navigate to the boot partition and create an empty file named ssh (no file extension).
3. Reinsert the SD card into the Raspberry Pi and boot it up.

## 2. SSH to Raspberry Pi from your Computer 

Keep both the devices on the same Wifi network unless using an alternative like VPN, Router Port forwarding etc.

1. Open terminal and run the command:

```
ssh nikhil-pi@raspberrypi.local
```

2. When connecting to it for the first time, the SSH will alert you that it doesn’t recognize the Raspberry Pi’s SSH key. Type `yes` and press Enter to accept the key and add the Raspberry Pi to your known hosts.

3. Enter the password: `your password`

You should now be connected to the R-Pi from your terminal




