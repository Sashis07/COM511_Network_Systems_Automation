[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 4 - PEX Boot and Network Installation

## Topics covered
In this session, I learned about PXE (Preboot Execution Environment) and how computers can boot and install an operating system through a network connection instead of using physical installation media.

The main topics covered were:

PXE Boot: Starting a computer through a network connection.

DHCP: Automatically assigning IP addresses to network clients.

TFTP: Providing boot files to PXE clients.

NFS: Sharing Ubuntu installation files across the network.

HTTP and NGINX: Providing installation files through a web server.

Vagrant and VirtualBox: Creating and managing virtual machines.

Ansible: Using automation to manage and configure remote Linux machines.

Apache: Installing and managing a web server using an Ansible playbook.

## Personal Notes and research following this session
During this session, I researched how PXE boot works and how different network services work together to install an operating system.

I learned that PXE uses DHCP to provide the client with network information and identify the boot server. TFTP then provides the required boot files so the client can start the installation process.

I also learned about NFS and how it allows a client to access installation files stored on another machine.

The following resources are useful for understanding the technologies covered:

PXE Boot – https://en.wikipedia.org/wiki/Preboot_Execution_Environment

Ubuntu Server documentation – https://documentation.ubuntu.com/server/

NFS documentation – https://ubuntu.com/server/docs/how-to/networking/install-nfs/

Ansible documentation – https://docs.ansible.com/

Apache documentation – https://httpd.apache.org/docs/

I also researched Ansible and learned that it uses SSH to connect to remote Linux machines and execute tasks automatically. This is useful in network engineering because administrators can configure multiple machines without manually performing every task.



## Exercises and results
Exercise 4.1 – PXE Boot

First, I started the PXE server using Vagrant. The server was configured with Ubuntu Server and the required network services.

I checked that the following services were running:

DHCP server (isc-dhcp-server)

TFTP server (tftpd-hpa)

NFS server (nfs-kernel-server)

NGINX web server (nginx)

I used the following command:

sudo systemctl is-active isc-dhcp-server tftpd-hpa nfs-kernel-server nginx

All four services returned active.

I then checked the server's network interfaces and confirmed that the PXE network address was 192.168.0.254.

I inspected the DHCP configuration and found that the server was configured to allocate addresses from 192.168.0.10 to 192.168.0.20.

Next, I checked the PXE boot files and configuration:

ls /srv/tftp

cat /srv/tftp/pxelinux.cfg/default

The boot menu provided options to install Ubuntu using HTTP or NFS, as well as Local Boot.

NFS testing

I tested the NFS share by creating a mount directory and mounting the Ubuntu installation files.

sudo mkdir -p /mnt/nfs/shared1
sudo mount 192.168.0.254:/srv/nfs/pxe/ubuntu/iso /mnt/nfs/shared1
ls /mnt/nfs/shared1/

The Ubuntu installation files were displayed successfully.

After testing, I unmounted the directory:

sudo umount /mnt/nfs/shared1

This confirmed that the NFS share was accessible.

Ubuntu installation

I started the PXE client and selected the NFS installation option from the PXE boot menu.

After installing Ubuntu Server, I restarted the client and selected Local Boot to start Ubuntu from its virtual hard disk.

The client successfully obtained the internal network IP address 192.168.0.10.

Exercise 4.2 – Ansible automation

For this exercise, I worked with Ansible on the PXE server to connect to the Ubuntu client.

I tested the connection using:

ansible -i inventory.ini ubuntu_clients -m ping

The result was successful:

ubuntu24pxe1 | SUCCESS
"ping": "pong"

This confirmed that Ansible could communicate with the Ubuntu client through SSH.

I then created an Ansible playbook called install-apache.yml. The playbook was designed to:

Update the Ubuntu package cache.

Install the Apache2 package.

Start and enable the Apache2 service.

I ran the playbook:

ansible-playbook -i inventory.ini install-apache.yml

However, the playbook failed during the package cache update because the Ubuntu client could not reach the internet.

I investigated the issue by checking the client's network interfaces and routing table:

ip -br addr
ip route

The client had the address 192.168.0.10/24, but its routing table did not contain a working default gateway. I also tested connectivity using:

ping -c 4 8.8.8.8

The client returned Destination Host Unreachable.

This helped me identify a networking issue that needed to be resolved before the Apache installation could be completed.

## Summary of learning
Through Session 4, I developed a better understanding of network-based operating system installation and automation.

I learned how DHCP, TFTP, NFS and HTTP work together to support PXE booting. I also gained practical experience creating virtual machines using Vagrant and VirtualBox, checking network configurations and testing NFS file sharing.

I learned how Ansible uses SSH to communicate with remote machines and how playbooks can automate software installation and service management.

One important lesson was understanding how network connectivity affects automation. Although the Ansible connection to the Ubuntu client was successful, the Apache installation playbook could not complete because the client had no working internet connection or default gateway.

Overall, this session improved my understanding of PXE booting, Linux networking, virtualisation and configuration management. I also developed troubleshooting skills by checking service status, network interfaces, routing tables and VirtualBox logs.

My next step is to resolve the Ubuntu client's network connectivity and successfully run the Apache installation playbook.