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

### 3. Container: Run SQL Server Container from the Image downloaded and attach the Volume to it

Run the following command:

```
docker run -d --name networth_sqlserver -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=DB_Password' -v sqlserver:/var/opt/mssql -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest 
```
**Important:** When attaching volume, the first time you create the sqlserver container, its password gets stored in the volume. After that even if you delete your sqlserver container and run it again the password will still be same as the first container's password. Just delete the volume if the setup is in the initial stage to set a new password. Otherwise explore other options to change db connection password.

**Here:**

* `-d` — launches your Docker container name in the daemon mode, enabling it to run in the background, without the need to keep your Terminal window open. 
* `--name` — specifies the name for your Docker container. In our example, the name is SQL_Server_Docker. 
* `-e 'ACCEPT_EULA=Y'` — confirms that you accept the Docker EULA (End User License Agreement). 
* `-e 'SA_PASSWORD=DB_Password'` — sets your database password. In our example, the password is DB_Password. 
* `-v sqlserver:/var/opt/mssql` - Attaches the volume to container. In our case, the volume chosen is 'sqlserver' and the address at which we are storing the volume data is '/var/opt/mssql' in docker VM.
* `-p 1433:1433` — maps your Docker container to the local port 1433. 
* After `-p 1433:1433` — selects an image file for Docker to use.

---

#### **Tips**:



---

### 4. Change SQLSERVER DB Container Password (Persisted by Volume): 

---

1. Connect to the SQL Server Container

```
docker exec -it networth_sqlserver /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "current_password"
```

**Here:**

1. `docker exec` - Runs a command in a running Docker container.

2. `-it`
   - `-i`: Interactive mode; keeps STDIN open.
   - `-t`: Allocates a pseudo-TTY for better terminal interaction.

3. `networth_sqlserver` - Name of the running SQL Server container to execute the command in.

4. `/opt/mssql-tools/bin/sqlcmd` - Path to the 'sqlcmd' utility inside the container, used for executing SQL commands.

5. `-S localhost` - Specifies the server to connect to; 'localhost' refers to the SQL Server instance in the same container.

6. `-U SA` - Specifies the username for authentication; 'SA' is the default system administrator account in SQL Server.

7. `-P "current_password"` - Specifies the password for the 'SA' account; must be provided for authentication.

---

2. Change the SA Password Using SQL Command:

```
ALTER LOGIN SA WITH PASSWORD = 'new_password';
GO
```

---

3. Restart the Container:

```
docker restart networth_sqlserver
```














