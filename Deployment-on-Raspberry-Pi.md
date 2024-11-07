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

## 3. Install Docker on Raspberry Pi

1. Update the Raspberry Pi OS:
```
sudo apt update
```
```
sudo apt upgrade
```
2. Install Docker:

* Apt repository: This is a source (URL) from which your system can download and install software packages. For Docker, this repository contains the Docker Engine and its components.
* Before installation: Before you can install Docker Engine using the apt package manager, you need to tell your Raspberry Pi where to find the Docker packages. This is done by adding Docker’s official repository to your system’s package manager (which is apt on Raspberry Pi).
* This also includes adding Docker’s official GPG key, which is used to verify that the software packages you download are from Docker and not modified by anyone else.

1. Set up Docker's apt repository:

 Add Docker's official GPG key:

```
sudo apt-get update
```
```
sudo apt-get install ca-certificates curl
```
```
sudo install -m 0755 -d /etc/apt/keyrings
```
```
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```
```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the repository to Apt sources:

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
```
sudo apt-get update
```

2. Install the Docker packages:

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

3. Verify that the installation is successful by running the hello-world image:

This command downloads a test image and runs it in a container. When the container runs, it prints a confirmation message and exits.

```
sudo docker run hello-world
```

## 4. Update Docker on Raspberry Pi

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 5. Add Users in Docker Group (if needed):

To use Docker as a non-root user, add your user to the docker group:

```
sudo usermod -aG docker $USER
```
## 6. Install PostGreSQL Database:












