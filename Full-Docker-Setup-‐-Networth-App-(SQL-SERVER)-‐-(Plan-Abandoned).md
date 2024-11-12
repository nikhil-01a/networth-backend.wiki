# Setup Docker for Networth App

## 1. Install Docker for Mac: https://docs.docker.com/desktop/install/mac-install/

## 2. MS SQL SERVER - Database Container Setup

---

### 1. Image: Pull SQL Server Image

In Terminal, run the following command:

```
docker pull mcr.microsoft.com/mssql/server:2022-latest
```

---

#### **Tips**:

1. To check the Images available: `docker images`

2. To remove an Image: `docker rmi imageid`

---

### 2. Volume: Create a Volume to persist data even if the container is destroyed later:

Run the following command.

```
docker volume create sqlserver
```

Here, 'sqlserver' is the name of the volume, you can name the volume however you want.

---

#### **Tips**:

1. To check Volume commands: `docker volume`

2. To check all Volumes: `docker volume ls`

3. To remove a Volume: `docker volume rm VOLUME_NAME`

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

1. Check all Containers: `docker ps -a`

2. Check running Containers: `docker ps`

3. Stop a container: `docker stop CONTAINER_ID_OR_NAME`

4. Remove container: `docker rm CONTAINER_ID_OR_NAME`

5. Get container logs: `docker logs CONTAINER_ID_OR_NAME`

6. Restart a Container: `docker restart CONTAINER_ID_OR_NAME`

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

