[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 5

## Topics covered
During Week 5, I learned about Docker and how to deploy an Apache web server inside a Docker container using Ubuntu.

The main topics covered were:

Understanding Docker containers and Docker images.

Installing and using Docker on Ubuntu Linux.

Understanding the purpose of a Dockerfile.

Building a custom Docker image.

Running an Apache web server inside a Docker container.

Mapping container ports to virtual machine ports.

Checking running containers and viewing container logs.

Accessing a web server from a Windows host machine.

Stopping and removing Docker containers.

I also used Vagrant to create and manage an Ubuntu virtual machine and SSH to connect to it.

## Personal Notes and research following this session
I learned that Docker allows applications to run inside isolated containers. A container includes the application and the environment required to run it.

I also learned the difference between a Docker image and a Docker container:

Docker image: A template used to create containers.

Docker container: A running or stopped instance of an image.

Dockerfile: A file containing instructions used to build a Docker image.

Port mapping: Allows traffic from a port on the host or virtual machine to reach a port inside the container.

During the practical, I used the following commands:

Command

Purpose

vagrant up

Starts the Ubuntu virtual machine.

vagrant ssh

Connects to the virtual machine.

cd /vagrant/docker-examples/docker-apache

Opens the Apache Docker project folder.

ls -la

Lists files in the directory.

docker build -t my-apache .

Builds the Apache Docker image.

docker run -d -p 8081:80 --name apache-1 my-apache

Creates and runs the Apache container.

docker ps

Displays running containers.

docker logs apache-1

Displays container logs.

docker kill apache-1

Stops the container.

docker rm apache-1

Removes the container.

docker ps -a

Displays all containers, including stopped containers.

Useful research resources:

Docker documentation: https://docs.docker.com/

Docker getting started: https://docs.docker.com/get-started/

Dockerfile reference: https://docs.docker.com/reference/dockerfile/

Ubuntu Server documentation: https://documentation.ubuntu.com/server/

Apache HTTP Server documentation: https://httpd.apache.org/docs/


## Exercises and results
Exercise 5.1 – Installing Docker and deploying Apache

Step 1: Start the virtual machine

I navigated to the Week 5 example5_1 project directory and ran:

vagrant up

The Ubuntu virtual machine started successfully. Docker and its required packages were installed during provisioning.

Step 2: Connect to Ubuntu

I connected to the virtual machine using:

vagrant ssh

The Ubuntu 24.04.3 LTS terminal opened successfully.

Step 3: Navigate to the Apache project

I opened the Docker Apache project directory:

cd /vagrant/docker-examples/docker-apache

I used ls -la to check the directory and confirmed that the Dockerfile was present.

Step 4: Build the Docker image

I ran:

docker build -t my-apache .

The build completed successfully. Docker downloaded the Ubuntu 22.04 base image, updated the package lists, installed Apache2 and created the image named my-apache:latest.

Step 5: Run the Apache container

I created the container using:

docker run -d -p 8081:80 --name apache-1 my-apache

Docker returned a container ID, confirming that the container was created.

Step 6: Verify the container

I ran:

docker ps

The output confirmed that:

The container name was apache-1.

The image was my-apache.

The container status was Up.

Port 8081 on the virtual machine was mapped to port 80 inside the container.

Step 7: Test the Apache website

I opened the following address in my Windows web browser:

http://192.168.56.10:8081

The Ubuntu Apache2 Default Page appeared successfully. This confirmed that Apache was running inside the Docker container and that the port mapping was working.

Step 8: Check container logs

I ran:

docker logs apache-1

Apache displayed a warning about not being able to determine the fully qualified domain name. This did not prevent Apache from running or serving the website.

Step 9: Clean up the container

After testing, I stopped the container:

docker kill apache-1

I then removed it:

docker rm apache-1

Finally, I checked the result:

docker ps -a

The output showed no remaining containers.

Results

The practical was completed successfully. I built a Docker image, deployed Apache inside a container, accessed the website from my Windows browser and removed the container after testing.



## Summary of learning
During Week 5, I developed my understanding of Docker and containerisation.

I learned how to use Vagrant to start an Ubuntu virtual machine, connect through SSH, build a Docker image using a Dockerfile and run an Apache web server inside a container.

One of the most important things I learned was how port mapping works. By mapping virtual machine port 8081 to container port 80, I could access the Apache website from my Windows browser.

I also learned how to inspect running containers, check logs and clean up containers after completing the practical.

Overall, this session helped me understand how Docker can be used to deploy applications in isolated environments and how it supports network systems automation.