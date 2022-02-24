
 # Install using the repository:
   Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and 
   update Docker from the repository.

1. Update the apt package index and install packages to allow apt to use a repository over HTTPS:
   sudo apt-get update
   sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

2. Add docker key:
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg
   sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

3. Set stable repository:
   echo \
   "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

4. Update the apt package index, and install the latest version of Docker Engine and containerd:
   sudo apt-get update
   sudo apt-get install docker-ce docker-ce-cli containerd.io

5. Check status, if active then docker is running:
   sudo systemctl status docker

#  Install mariadb and creating container:
1. start the dockerd daemon:
   sudo systemctl start docker
   sudo gpasswd -a "${USER}" docker

2. Download a MariaDB image for Docker:
   docker search mariadb

3. Create a container for the official MariaDB image:
   docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass -p 3306:3306 -d docker.io/library/mariadb:10.3

4. We can get a list of running containers in this way:
   docker ps

   We should get an output similar to this one:

    CONTAINER ID        IMAGE            COMMAND                CREATED             STATUS            PORTS        NAMES
    819b786a8b48        mariadb          "/docker-entrypoint.   4 minutes ago       Up 4 minutes  

5. To Restart a Container:
   docker restart mariadbtest

# **Entering container and creating database and table with commands:**

1. To access the container via Bash, we can run this command:
   docker exec -it mariadbtest bash

2. Login to mariadb using below command:
   mysql -u root -p Enter passward : <provide root passward >

3. Create database:
   create database **<database_name>**;

4. Enter data into database:
   use **<database_name>**

5. Create a table:
   create table **<table_name>** (column1 datatype ,column2 datatype, column3 datatype, column4 datatype.......);

6. Insert value in the table using below commands:
   insert into **<table_name>** (column1 ,column2, column3,column4.......) values (val1, val2, val3, val4.........);

7. Show data of the table:
   select *from **<table_name>**;



   


   







