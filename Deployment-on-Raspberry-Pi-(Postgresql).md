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

4. Update Docker on Raspberry Pi

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

5. Add Users in Docker Group (if needed):

To use Docker as a non-root user, add your user to the docker group:

```
sudo usermod -aG docker $USER
```
## 4. Install PostGreSQL Database using Docker:

---

### 1. Image: Pull PostGreSQL Image

In Terminal, run the following command:

This will automatically pull the appropriate version for your architecture (ARM for Raspberry Pi).
```
docker pull postgres
```
---

#### **Tips**:

1. To check the Images available: `docker images`

2. To remove an Image: `docker rmi imageid`

---

### 2. Container and Volume: Run PostgreSQL Container with Volume:

The docker run command with the -v option automatically creates the volume if it does not already exist. Specifically, if you provide a path to a directory that doesn’t exist, Docker will create the directory on your host system, and it will be mounted as a volume.

Run the following command.

```
docker run --name postgres-pi-container -e POSTGRES_USER=mycustomusername -e POSTGRES_PASSWORD=mycustompassword -e POSTGRES_DB=networth -p 5432:5432 -v /var/lib/postgresql/data:/var/lib/postgresql/data -d postgres
```

Here, 'data' is the name of the volume, you can name the volume however you want.

Note: 
1. Named Volumes: If you use a named volume instead of a host directory path, Docker will automatically create a volume in its internal storage.
2. Host Directory Volumes: If you use a host directory (like /var/lib/postgresql/data), Docker will create that directory on your Raspberry Pi if it doesn’t exist. This approach allows you to easily access the data from the host system, which is useful for backups or manual inspections. In this case, `docker volume ps` won't show your volume.

**Host Directory Volumes**:

* Explanation: The -v /var/lib/postgresql/data:/var/lib/postgresql/data part of the docker run command is specifying a volume mount between the host system (your Raspberry Pi) and the Docker container.

* Adjust Directory Ownership on Host: Since the data is being stored in the host directory /var/lib/postgresql/data, you need to adjust the permissions of this directory on your Raspberry Pi to ensure that Docker has the necessary access.
* Check ownership of the directory/volume:
```
ls -ld /var/lib/postgresql/data
```
* If it shows anything other than the below then you need to change the ownership to use postgres UID or GID:

`drwx------ 19 postgres postgres 4096 Nov 10 11:30 /var/lib/postgresql/data` or

`drwx------ 19 999 999 4096 Nov 10 11:30 /var/lib/postgresql/data` (If 999 belongs to postgres user and group both)

* Check if 999 belongs to postgres user:
```
getent passwd 999
```
* Check if 999 belongs to postgres group:
```
getent group 999
```
* If the number shown in `ls -ld /var/lib/postgresql/data` doesn't belong to postgres user or group then create a new user and group ID for postgres and use that. 

1. Create the postgres Group with a Different GID:
```
sudo groupadd --gid 1001 postgres
```
2. Update the postgres User to it:
```
sudo usermod -g postgres postgres
```
3. Reapply Ownership:
```
sudo chown -R postgres:postgres /var/lib/postgresql/data
```
4. Check again:
```
ls -ld /var/lib/postgresql/data
```
5. You should now see the correct user and group:
```
drwx------ 19 postgres postgres 4096 Nov 10 11:30 /var/lib/postgresql/data
```


---

#### **Tips**:
> Volumes:
1. To check Volume commands: `docker volume`. Won't display Host directory volumes

2. To check all Volumes: `docker volume ls`

3. To remove a Volume: `docker volume rm VOLUME_NAME`
> Containers:

1. Check all Containers: `docker ps -a`

2. Check running Containers: `docker ps`

3. Stop a container: `docker stop CONTAINER_ID_OR_NAME`

4. Remove container: `docker rm CONTAINER_ID_OR_NAME`

5. Get container logs: `docker logs CONTAINER_ID_OR_NAME`

6. Restart a Container: `docker restart CONTAINER_ID_OR_NAME`

---

### 3. Connect to PostgreSQL:

* Install psql on Your R-Pi

```
sudo apt update
```
```
sudo apt install postgresql-client
```
* Verify Installation

```
psql --version
```
* You can connect to the PostgreSQL instance using psql or any database client:
```
psql -h localhost -U myuser -d mydatabase
```
## 5. Connect to R-Pi Postgresql from Macbook:

There are different ways, for example: 1. SSH Tunneling (Connect within Wifi Network) 2. Port-forwarding to your public ip and registering your public with a Dynamic DNS Service eg. duck dns (Connect on the Internet). For our use-case, we can just connect within our wifi network. 

### 1. Set Up SSH Tunneling on Mac OS

To keep the SSH tunnel running without needing to leave the terminal open, you can use autossh:

#### 1. Make sure you have Homebrew on your Mac OS to install autossh, if not then install it using:

Download and install:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
Add Homebrew to your system’s PATH:

For Bash:
```
nano ~/.bash_profile
```
Append the following line to the file:
```
export PATH="/opt/homebrew/bin:$PATH"
```

Save Changes: 

* Press CTRL + O (this writes your changes to the file).
* Press Enter to confirm the file name.
* Press CTRL + X to exit the editor.

Verify Installation:
```
brew --version
```

#### 2. Install PostgreSQL on your Mac:

Use the command:
```
brew install postgresql
```
Verify the Installation:
```
psql --version
```

#### 2. Method 1: Use screen for persistent SSH Tunneling 

Pre-installed: screen is generally included with macOS by default. You can verify if it’s already installed by simply running the following command in the Terminal:

```
screen --version
```
Not Installed: If for some reason it’s not available, you can easily install it using Homebrew:

```
brew install screen
```

Once installed:

1. Start a screen session:

```
screen -S ssh-tunnel
```

-S : flag for session name

ssh-tunnel : This is the custom session name given

2. Inside the session, run your SSH tunnel:

```
ssh -N -L 5432:localhost:5432 nikhil-pi@raspberrypi.local
```

* Press **Enter**

* Enter password to ssh to R-Pi

3. Detach from the session:

* Press Ctrl + A, then D.

4. You can now close your terminal, and the SSH tunnel will continue to run in the background.

5. To reattach to the session later:

```
screen -r ssh-tunnel
```

6. To list all screen sessions:

```
screen -ls
```

7. Kill the Entire Session (Force Close)

* Ctrl + A, then \ (backslash).

8. Kill the Session directly from the terminal:

```
screen -S ssh-tunnel -X quit
```

9. Verify the SSH Tunnel running persistently:

```
sudo lsof -i :5432
```

10. Connect to Postgresql:
```
psql -h localhost -U nikhilpi -d networth
```
Or

* Use pgadmin

#### 2. Method 2: Use regular ssh for SSH Tunneling (Need to keep the SSH terminal open)

Start an SSH Tunneling Connection and leave the terminal open:

```
ssh -L 5432:localhost:5432 nikhil-pi@raspberrypi.local
```

Either use pgadmin or connect to postgresql from another terminal window on mac:
```
psql -h localhost -U myuser -d mydb
```







