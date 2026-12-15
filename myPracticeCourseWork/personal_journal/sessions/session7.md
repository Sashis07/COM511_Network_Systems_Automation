[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 7 - Network Monitoring and Automation

## Topics covered
During Session 7, I learned about network monitoring and automation using Docker Compose, OpenNMS and Ansible Semaphore.

The main topics covered were:

OpenNMS network monitoring

Installing and configuring OpenNMS using Docker Compose.

Monitoring network devices and servers.

Understanding ICMP and SNMP monitoring.

Discovering devices across different Docker networks.

Monitoring network interfaces and device availability.

Ansible Semaphore

Deploying Semaphore using Docker Compose.

Connecting a GitHub repository to Semaphore.

Creating Ansible inventories.

Configuring SSH key authentication.

Creating and executing Ansible playbook templates.

Automating Apache installation on Ubuntu and AlmaLinux.



## Personal Notes and research following this session
I learned that network monitoring is important because it allows network administrators to identify problems, monitor device availability and understand network performance.

OpenNMS is a network monitoring platform that can discover devices and collect information using different monitoring protocols.

ICMP (Internet Control Message Protocol) is used to check whether devices are reachable across a network. For example, ping can test connectivity between two devices.

SNMP (Simple Network Management Protocol) allows network monitoring systems to collect information about network devices, interfaces, CPU usage, memory and other performance information.

I also learned that Ansible Semaphore provides a graphical interface for managing and executing Ansible automation tasks.

Instead of manually connecting to every Linux server and installing software, Semaphore can execute an Ansible playbook across multiple servers.

SSH key authentication provides a secure method for connecting to remote Linux machines without repeatedly entering passwords.

Docker Compose makes it easier to deploy multiple related services using a single configuration file.


## Exercises and results
Exercise 7.1 – OpenNMS Network Monitoring

For this exercise, I deployed OpenNMS using Docker Compose.

The environment included:

PostgreSQL database.

OpenNMS Horizon.

OpenNMS Minion.

Net-SNMP monitoring containers.

I initially encountered a Docker network subnet conflict because another Docker network was already using the required 172.20.0.0/24 subnet.

I investigated the existing Docker networks and stopped the previous OpenNMS environment. I removed the unused conflicting network without deleting the existing database volumes.

I then started the OpenNMS environment successfully.

Commands used:

docker compose config
docker compose up -d
docker compose ps
docker compose logs horizon

I accessed the OpenNMS web interface through:

http://localhost:8980/opennms

I verified that OpenNMS discovered network devices and displayed their monitoring information.

I also configured the discovery range for the second Docker network and verified that the Minion could communicate with devices on that network.

The discovered Net-SNMP device netsnmp_2_1 was identified with IP address 172.20.2.101.

I checked its SNMP interfaces and confirmed that the system detected:

lo – Loopback interface.

eth0 – Ethernet interface.

Result: OpenNMS successfully discovered and monitored devices across the two Docker networks. ICMP and SNMP monitoring were verified.

Exercise 7.2 – Ansible Semaphore

For this exercise, I deployed Ansible Semaphore using Docker Compose.

The environment contained:

Semaphore web interface.

PostgreSQL database.

AlmaLinux target server.

Ubuntu target server.

I used the following command to build and start the environment:

docker compose up -d --build

Initially, Semaphore experienced a startup problem because the shell scripts had Windows line endings (CRLF) instead of Linux line endings (LF).

I corrected the line endings of the scripts:

with-secrets.sh

generate-ansible-user-ssh.sh

After correcting the scripts, Semaphore started successfully.

I accessed the Semaphore dashboard through:

http://localhost:3000

GitHub repository integration

I created a new Semaphore project and connected my GitHub repository.

Repository:

https://github.com/Sashis07/COM511_Network_Systems_Automation.git

Branch:

main

I also created an Ansible inventory named:

COM511 Linux Servers

The inventory contained the following target machines:

[web]
ubuntu ansible_host=172.20.0.28 ansible_user=ansible
alma ansible_host=172.20.0.26 ansible_user=ansible

[web:vars]
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

SSH key configuration

I checked the generated SSH keys inside the Semaphore container.

The files were:

id_rsa
id_rsa.pub

I encountered a permission problem because the Semaphore user could not initially read the private SSH key.

I corrected the permissions and copied the SSH keys into the Ansible user's SSH directory.

I used Ansible ping to test connectivity:

docker compose exec semaphore ansible all -i "172.20.0.28,172.20.0.26," -m ping -u ansible --private-key /home/ansible/.ssh/id_rsa

Both machines returned successful results:

172.20.0.28 | SUCCESS
ping: pong

172.20.0.26 | SUCCESS
ping: pong

This confirmed that Semaphore could communicate with both Linux servers through SSH.

Apache installation using Ansible

I created an Ansible Playbook task template in Semaphore called:

Install Apache - Project B

The playbook used was:

ansible/project-ansibleB/install_apache_with_pass.yml

The playbook targeted the web inventory group and used the install-apache2 role.

The role contained operating-system-specific tasks:

Ubuntu used APT to install Apache2.

AlmaLinux used YUM to install HTTPD.

The playbook also enabled and started the Apache services using systemd.

I initially encountered errors involving SSH private key configuration and the playbook file path. I investigated the errors, corrected the SSH configuration and selected the correct playbook path.

The Ansible task eventually completed successfully.

The task results showed:

alma:
ok=4
changed=2
unreachable=0
failed=0

ubuntu:
ok=4
changed=2
unreachable=0
failed=0

Website verification

I tested both Apache web servers through my browser.

Ubuntu:

http://localhost:8085

The Ubuntu Apache2 Default Page loaded successfully.

AlmaLinux:

http://localhost:8084

The AlmaLinux Web Server Test Page loaded successfully.

Result: Ansible Semaphore successfully installed and started Apache on both Linux servers. Both websites were accessible through their respective ports.


## Summary of learning
During Session 7, I developed a better understanding of network monitoring, device discovery, SNMP, ICMP and automation using Ansible.

I learned how OpenNMS can monitor devices across multiple networks and collect information about their availability and network interfaces.

I also learned how to deploy Ansible Semaphore, connect a GitHub repository, configure inventories and use SSH keys to authenticate with remote Linux servers.

One of the most important things I learned was how to troubleshoot real technical problems, including Docker network conflicts, Linux file permissions, Windows and Linux line endings, SSH authentication and incorrect Ansible playbook paths.

By the end of the session, I successfully deployed OpenNMS and Ansible Semaphore. I also automated Apache installation on Ubuntu and AlmaLinux and verified that both web servers were working.

This session improved my understanding of network monitoring and infrastructure automation. These skills are useful for managing multiple servers, monitoring network environments and automating repetitive administration tasks.