[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 3 – DHCP and DNS using Ansible

## Topics covered
In this session, I learned about DHCP and DNS and how they work in a network. I also learned how to configure these services using Ansible and dnsmasq.

The main topics covered were:

DHCP (Dynamic Host Configuration Protocol): DHCP automatically provides IP addresses and other network settings to client machines.

DNS (Domain Name System): DNS translates domain names into IP addresses so computers can communicate with each other.

dnsmasq: A lightweight service that can provide DHCP and DNS services.

Ansible: A configuration management tool that helps automate the installation and configuration of network services.

tcpdump: A network packet analyser used to capture and inspect network traffic.

nslookup: A command-line tool used to test DNS name resolution.

DHCP leases: Information about the IP addresses assigned to client machines.



## Personal Notes and research following this session
During this practical, I worked with three Ubuntu virtual machines using Vagrant and VirtualBox.

The machines were:

Virtual machine

IP address

Purpose

ansible_controller

192.168.100.254

DHCP and DNS server

ubuntu_1

192.168.100.10

Client machine 1

ubuntu_2

192.168.100.20

Client machine 2

I learned that the Ansible controller was used to manage the other virtual machines. The two Ubuntu client machines received their network configuration from the dnsmasq server.

I also learned about the DHCP process, which is known as DORA:

Discover: The client sends a request to find a DHCP server.

Offer: The DHCP server offers an IP address.

Request: The client requests the offered IP address.

Acknowledgement: The DHCP server confirms the IP address assignment.

Another important thing I learned was that DNS can use a domain name such as ubuntu-1.lab.example.com instead of requiring users to remember an IP address.


## Exercises and results
Exercise 3.1 – DHCP Configuration using dnsmasq

First, I entered the Example 3-1 directory and started working with the Vagrant virtual machines.

I connected to the Ubuntu client machines using Vagrant SSH.

I checked the network interfaces using:

ip -4 addr show eth1

The results showed:

ubuntu_1: 192.168.100.10

ubuntu_2: 192.168.100.20

I also checked the routing table using:

ip route

This helped me understand which network interfaces and gateways were being used by the virtual machines.

Testing network connectivity

I used the ping command from ubuntu_2 to test communication with the DHCP server and ubuntu_1.

ping -c 4 192.168.100.254
ping -c 4 192.168.100.10

Both tests were successful, with four packets received and 0% packet loss.

Checking DHCP leases

I connected to the Ansible controller and checked the DHCP lease information:

sudo cat /var/lib/misc/dnsmasq.leases

The output showed that dnsmasq had assigned these addresses:

ubuntu_1: 192.168.100.10

ubuntu_2: 192.168.100.20

This confirmed that both client machines had DHCP lease information on the server.

Capturing DHCP packets using tcpdump

I used tcpdump to monitor DHCP traffic on the controller:

sudo tcpdump -i eth1 -n -e 'port 67 or port 68'

I also used a more detailed command:

sudo tcpdump -i eth1 -n -e -vvv 'udp port 67 or udp port 68'

The packet output showed DHCP requests from both Ubuntu clients and replies from the DHCP server.

I could identify the client IP addresses, MAC addresses, hostnames and DHCP options in the captured packets.

This helped me understand how DHCP communication takes place between a client and a server.

Exercise 3.2 – DNS Configuration and Testing

After configuring the DHCP service, I moved on to DNS testing.

I used the following command to check the DNS information:

cat /etc/resolv.conf

I also checked the DNS configuration using:

resolvectl status

I learned that the DNS server for the internal network was:

192.168.100.254

The DNS domain was:

lab.example.com

Testing DNS using nslookup

On ubuntu_2, I tested the DNS record for ubuntu_1:

nslookup ubuntu-1.lab.example.com 192.168.100.254

The result successfully returned:

192.168.100.10

I also tested ubuntu_2:

nslookup ubuntu-2.lab.example.com 192.168.100.254

The result successfully returned:

192.168.100.20

I repeated the tests from ubuntu_1 and received the correct IP addresses for both machines.

I also tested external DNS resolution:

nslookup google.com

The command returned several IP addresses for Google. This showed that external DNS name resolution was also working.

Exercise 3.3 – Ansible Playbook for DNS Configuration

I used Ansible to automate the DNS configuration on both Ubuntu client machines.

I first ran the playbook:

ansible-playbook -i inventory/dev/hosts.ini setup-guest-dns.yml

Initially, the playbook failed because of an SSH host key checking issue. Ansible could not continue using the SSH password while host key checking was enabled.

I checked the problem and ran the playbook again after addressing the SSH connection issue.

The second run completed successfully.

The output showed:

ubuntu_1: ok=2, changed=1, failed=0

ubuntu_2: ok=2, changed=1, failed=0

This confirmed that the DNS configuration tasks were successfully applied to both client machines.

I then checked DNS resolution again using nslookup and confirmed that both internal domain names returned the correct IP addresses.



## Summary of learning
In this session, I improved my understanding of how DHCP and DNS work together in a network.

I learned that DHCP automatically assigns IP addresses and network settings to client machines. I also learned that dnsmasq can provide DHCP and DNS services.

I gained practical experience using Ansible to configure DNS settings on multiple Ubuntu virtual machines. I also used tcpdump to capture DHCP packets and understand the communication between clients and the server.

One problem I experienced was an SSH host key checking error when running the Ansible playbook. I worked through the issue and successfully ran the playbook again.

I also learned how to use commands such as ip route, ping, tcpdump, nslookup, resolvectl and cat to check network configuration and troubleshoot problems.

Overall, this practical helped me understand how network services can be configured and automated using Linux, Ansible and dnsmasq. It also improved my confidence in troubleshooting network connectivity and DNS problems.In this session, I improved my understanding of how DHCP and DNS work together in a network.
I learned that DHCP automatically assigns IP addresses and network settings to client machines. I also learned that dnsmasq can provide DHCP and DNS services.

I gained practical experience using Ansible to configure DNS settings on multiple Ubuntu virtual machines. I also used tcpdump to capture DHCP packets and understand the communication between clients and the server.

One problem I experienced was an SSH host key checking error when running the Ansible playbook. I worked through the issue and successfully ran the playbook again.
In this session, I improved my understanding of how DHCP and DNS work together in a network.

I learned that DHCP automatically assigns IP addresses and network settings to client machines. I also learned that dnsmasq can provide DHCP and DNS services.

I gained practical experience using Ansible to configure DNS settings on multiple Ubuntu virtual machines. I also used tcpdump to capture DHCP packets and understand the communication between clients and the server.

One problem I experienced was an SSH host key checking error when running the Ansible playbook. I worked through the issue and successfully ran the playbook again.

I also learned how to use commands such as ip route, ping, tcpdump, nslookup, resolvectl and cat to check network configuration and troubleshoot problems.

Overall, this practical helped me understand how network services can be configured and automated using Linux, Ansible and dnsmasq. It also improved my confidence in troubleshooting network connectivity and DNS problems.
I also learned how to use commands such as ip route, ping, tcpdump, nslookup, resolvectl and cat to check network configuration and troubleshoot problems.

Overall, this practical helped me understand how network services can be configured and automated using Linux, Ansible and dnsmasq. It also improved my confidence in troubleshooting network connectivity and DNS problems.