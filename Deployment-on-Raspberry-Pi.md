# Deployment Steps for Raspberry Pi

## 1. Setup on Raspberry Pi

### A. Enable SSH Server on Raspberry Pi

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





