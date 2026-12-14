[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 6 Docker Compose

## Topics covered
During this session, I learned how to use Docker Compose to manage multiple containers and services together.

The main topics covered were:

Understanding Docker Compose and YAML configuration files.

Building Docker images using Docker Compose.

Running multiple Apache web server containers.

Using official pre-built Docker images.

Mapping container ports to host ports.

Using Docker volumes to share files between the host and containers.

Creating Docker networks and assigning static IP addresses.

Deploying WordPress with a MariaDB database.

Using WordPress CLI to automate WordPress installation.

## Personal Notes and research following this session
I learned that Docker Compose makes it easier to manage applications that require multiple containers.

A Docker Compose YAML file defines the services, images, networks, ports, volumes and environment variables required by an application.

I also learned the difference between building an image using a Dockerfile and using an existing image from Docker Hub.

Example 6.1 – Building an Apache image

In this example, I used a Dockerfile to build my own Apache image based on Ubuntu 22.04. Docker Compose then used the image to run two Apache containers.

Example 6.2 – Using an official Apache image

In this example, I used the official Ubuntu Apache image instead of building my own image. I also learned how Docker volumes allow files from my local computer to be shared with containers.

Example 6.3 – WordPress and MariaDB

In this example, I deployed a WordPress website using Docker Compose. The application required multiple services:

MariaDB for database storage.

WordPress for the website.

WordPress CLI to automate the installation.

I also learned that Docker networks allow containers to communicate with each other using their assigned IP addresses.

Useful research resources:

Docker Compose documentation: https://docs.docker.com/compose/

Docker networking: https://docs.docker.com/engine/network/

Docker volumes: https://docs.docker.com/engine/storage/volumes/

WordPress documentation: https://wordpress.org/documentation/

MariaDB documentation: https://mariadb.org/documentation/



## Exercises and results
Exercise 6.1 – Docker Compose: Building an Apache image

Tasks completed:

Navigated to the example6-1 directory.

Inspected the README.md and docker-compose.yaml files.

Inspected the Apache Dockerfile inside container-fs/apache2.

Built the Docker image using:

docker compose build

Started the containers using:

docker compose up -d

Encountered a container-name conflict because two older containers already existed. Removed the old containers and successfully started the new ones.

Checked the running containers using:

docker compose ps

Tested both Apache web servers in the browser.

Results:

Apache container 1 was accessible through http://localhost:8081.

Apache container 2 was accessible through http://localhost:8082.

Both displayed the Apache2 default page successfully.

Both generated example web pages were accessible.

After testing, I stopped and removed the containers using:

docker compose down

Exercise 6.2 – Docker Compose: Official Apache image and volumes

Tasks completed:

Navigated to the example6-2 directory.

Inspected the README and Docker Compose configuration.

Used the official Ubuntu Apache Docker image.

Started the services using:

docker compose up -d

Checked that both containers were running.

Opened the generated example web pages in the browser.

Results:

Both Apache containers started successfully.

The first Apache website was accessible through http://localhost:8081/examplewebpage.html.

The second Apache website was accessible through http://localhost:8082/examplewebpage.html.

Both displayed the generated success page.

I learned that Docker volumes can share website files between the host computer and containers. This allows changes to website files to be reflected inside the container.

Exercise 6.3 – Docker Compose: WordPress and MariaDB

Tasks completed:

Navigated to the example6-3 directory.

Inspected the README and docker-compose.yaml configuration.

Identified that Docker could not create the original network because its subnet overlapped with an existing Docker network.

Checked the existing Docker networks and their IP address ranges.

Changed the Docker network subnet from 172.20.0.0/24 to 172.21.0.0/24.

Updated the static IP addresses:

MariaDB: 172.21.0.70

WordPress CLI: 172.21.0.80

WordPress: 172.21.0.81

Started the application using:

docker compose up -d

Confirmed that Docker created the network and started the containers.

Opened the WordPress website:

http://localhost:8011/wordpress/

Accessed the WordPress administrator dashboard:

http://localhost:8011/wordpress/wp-admin/

Checked the WordPress CLI logs using:

docker compose logs wordpress-cli

Results:

The terminal confirmed:

Success: WordPress installed successfully.

The WordPress website opened successfully and displayed the default Hello world! post.

I also successfully logged into the WordPress administrator dashboard.

The MariaDB and WordPress containers were running successfully, and the WordPress CLI completed the automated installation.



## Summary of learning
During Session 6, I developed my understanding of Docker Compose and how it can be used to deploy applications consisting of multiple containers.

I successfully completed three examples.

In Example 6.1, I built my own Apache Docker image and used Docker Compose to run two Apache containers.

In Example 6.2, I used an official Apache image and learned how to share files between the host machine and containers using Docker volumes.

In Example 6.3, I deployed a complete WordPress application using Docker Compose, MariaDB and WordPress CLI. I also learned how to troubleshoot Docker network subnet conflicts by changing the network configuration.

The most important thing I learned was how multiple Docker containers work together to provide a complete application.

This session improved my practical understanding of containerisation, Docker networking, volumes, image management and application deployment.
