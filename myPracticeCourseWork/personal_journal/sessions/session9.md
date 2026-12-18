[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 9

## Topics covered
In Session 9, I learned about Virtual Private Networks (VPNs), network security and the use of OPNsense to manage secure network connections.

The main topics covered were:

Virtual Private Networks (VPNs): How VPNs create secure, encrypted connections over public networks.

Site-to-site VPN: Connecting two separate private networks securely, such as a head office and a branch office.

Road Warrior VPN: Allowing individual users to connect remotely to an organisation's private network.

SSH tunnelling: Using SSH to create a secure tunnel for network traffic.

OPNsense: An open-source firewall and routing platform that supports VPNs, firewall rules, DNS and DHCP.

OpenVPN: A VPN technology used to create encrypted remote-access connections.

Digital certificates: Using certificates to authenticate VPN servers and clients.

Network security: Understanding how VPNs protect data and provide secure remote access.


## Personal Notes and research following this session
During this session, I researched how VPNs are used in organisations to protect network communications and allow employees to access internal resources remotely.

I learned that there are two main VPN types:

Road Warrior VPN: A remote user connects to an organisation's private network from another location.

Site-to-site VPN: Two separate networks connect securely over the internet.

I also researched OPNsense and OpenVPN. OPNsense can be used as a firewall and router, while OpenVPN provides encrypted VPN connections. Digital certificates help verify the identity of the VPN server and client.

Research links:

OPNsense official website: https://opnsense.org/

OPNsense documentation: https://docs.opnsense.org/

OpenVPN official website: https://openvpn.net/

OpenVPN Connect: https://openvpn.net/client/


## Exercises and results
Exercise 9.1 – OPNsense and OpenVPN

I used Vagrant and VirtualBox to create and run an OPNsense virtual machine.

I completed the following activities:

Started the OPNsense virtual machine using vagrant up.

Accessed the OPNsense web interface through https://192.168.56.56/.

Completed the initial setup wizard.

Configured and checked the WAN and LAN interfaces.

Tested network connectivity using ping.

Tested DNS resolution using drill google.com.

Created a Certificate Authority called COM511-VPN-CA.

Created a server certificate called COM511-OpenVPN-Server.

Created a VPN user called vpnuser1.

Created a client certificate called COM511-VPN-Client1.

Configured an OpenVPN Road Warrior server.

Exported the client configuration and attempted to import it into OpenVPN Connect.

Network configuration

Component

Result

WAN IP address

10.0.2.15

LAN IP address

192.168.56.56

Default gateway

10.0.2.2

VPN type

OpenVPN

Protocol

UDP

VPN port

1194

Tunnel network

10.8.0.0/24

Local network

192.168.56.0/24

Results

The OPNsense virtual machine started successfully, and I was able to access its web interface.

The WAN and LAN interfaces were active. I successfully tested internet connectivity using ping and confirmed that DNS resolution was working using drill google.com.

I created the Certificate Authority, server certificate, VPN user and client certificate. I also configured the OpenVPN Road Warrior server and downloaded the client configuration ZIP file.

I imported the OpenVPN profile into OpenVPN Connect. However, I encountered a certificate import problem showing the message "No suitable certificates found." I did not successfully establish and verify the VPN connection, so this part remains incomplete.



## Summary of learning
Through Session 9, I improved my understanding of VPN technology and how it is used to provide secure network communication.

I learned the difference between Road Warrior and site-to-site VPNs and understood how remote users can securely access an organisation's private network.

The practical exercise helped me understand how to deploy OPNsense using VirtualBox and Vagrant, configure WAN and LAN interfaces, test connectivity, create digital certificates and configure an OpenVPN server.

I also learned that certificates and authentication are important parts of establishing a secure VPN connection. The certificate import problem helped me understand that configuring a VPN server is not enough; the client must also have the correct certificate and authentication details.

Overall, this session improved my knowledge of network security, firewall configuration, VPN technology and remote network access. I still need further practice with client certificate importing and successfully establishing an OpenVPN connection.