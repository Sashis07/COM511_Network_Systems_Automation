[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 2

## Topics covered
In this session, I learned about Network Systems Automation and how we can use different tools to manage and configure servers.

The main topics I covered were:
 VirtualBox and Vagrant

I learned how to use VirtualBox to run multiple virtual machines on my computer. I also learned how to use Vagrant to start, stop and manage virtual machines using commands.

2. Linux Servers

I worked with two different Linux operating systems:

Ubuntu 24.04

Rocky Linux 9.6

I learned that different Linux distributions use different package managers. Ubuntu uses APT, while Rocky Linux uses YUM.

3. Apache Web Server

I learned how to install and configure Apache web servers on Linux machines. I also learned how to start the Apache service and enable it to start automatically.

4. SSH (Secure Shell)

I learned how to connect to other virtual machines using SSH. I also learned how SSH public and private keys can be shared between machines to allow passwordless authentication.

5. Ansible Automation

I learned how Ansible can be used to manage multiple servers from one controller machine. I worked with Ansible inventories, playbooks, modules and roles.

6. YAML

I learned that Ansible playbooks are written using YAML files. These files contain instructions which tell Ansible what tasks need to be completed on the servers.


## Personal Notes and research following this session
During this session, I learned that Network Systems Automation can save time because we do not need to configure every server manually.

I did practical work using Vagrant and VirtualBox to understand how virtual machines work and how they communicate with each other.

I learned that Vagrant uses a Vagrantfile to define the virtual machines, their networking and how they should be configured.

I also learned the difference between Ubuntu and Rocky Linux. Both are Linux operating systems, but they use different package managers and service names.

For example:

Ubuntu uses apt to install Apache, and the service name is apache2.

Rocky Linux uses yum to install Apache, and the service name is httpd.

Another thing I learned was SSH authentication. Instead of entering a password every time, SSH public and private keys can be used to connect to other servers.

Ansible was another important topic in this session. I learned that an Ansible controller can manage other machines using an inventory file and playbooks.

Exercise 2-1 – Setting up Ubuntu and Rocky Linux servers

In this exercise, I worked with two virtual machines using Vagrant and VirtualBox.

First, I opened Windows PowerShell and moved into the Example 2-1 folder. I used the following commands to start and check the virtual machines.


## Exercises and results
Commands used in Windows PowerShell:

vagrant up
vagrant status

After starting the machines, I connected to each virtual machine using SSH.

vagrant ssh

I checked the Linux operating system version using:

cat /etc/os-release

I then installed Apache on Ubuntu using:

sudo apt update
sudo apt install apache2 -y

I started and enabled the Apache service:

sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2

For Rocky Linux, I used:

sudo yum install httpd -y

I then started and enabled Apache:

sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd

I also configured the Rocky Linux firewall to allow HTTP traffic:

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services

After installing Apache, I tested the websites using my web browser. I could access the default Apache page and the custom webpage.

Exercise 2-2 – Multiple machines with shared SSH keys

In this exercise, I worked with three virtual machines:

Ansible controller

Ubuntu 1

Rocky 1

I started all three machines using Vagrant.

Commands used in Windows PowerShell:

vagrant up
vagrant status

I checked that all three machines were running.

After that, I connected to the Ansible controller:

vagrant ssh ansible_controller

I switched from the vagrant user to the ansible user:

sudo su ansible

I checked which user I was using:

whoami

The result was ansible.

I then tested the SSH connection to Ubuntu and Rocky Linux:

ssh 192.168.56.20

After connecting to Ubuntu, I returned to the controller:

exit

I connected to Rocky Linux:

ssh 192.168.56.30

Both connections worked without asking me for a password. This showed that the shared SSH keys were working correctly.

Exercise 2-2 – Ansible facts and debugging

After testing SSH, I moved into the Ansible project folder on the controller.

cd /vagrant/ansible/project-ansible2-2

I checked the project files:

ls -la

I opened the inventory file:

cat inventory.ini

The inventory contained three groups of machines:

[controllers]
ansible_controller ansible_host=192.168.56.10

[ubuntu_hosts]
ubuntu_1 ansible_host=192.168.56.20

[rocky_hosts]
rocky_1 ansible_host=192.168.56.30

This helped me understand how Ansible identifies and groups different servers.

I then opened the facts and debug playbook:

cat playbook-facts-anddebug.yml

The playbook contained:

---
- name: Example Playbook
  hosts: all
  gather_facts: yes

  tasks:
    - name: Print OS family
      debug:
        msg: "OS Family is {{ ansible_facts['os_family'] }}"

I learned that hosts: all means the playbook runs on all machines in the inventory.

gather_facts: yes collects information about each server, and the debug module displays the operating system family.

I ran the playbook using:

ansible-playbook playbook-facts-anddebug.yml -i inventory.ini

The results showed:

Ansible controller – Debian

Ubuntu 1 – Debian

Rocky 1 – RedHat

This helped me understand how Ansible gathers facts from different machines.

Exercise 2-2 – Installing Apache using Ansible

After that, I used separate Ansible playbooks to install Apache on Ubuntu and Rocky Linux.

First, I checked the Ubuntu playbook:

cat playbook-ubuntu-apache.yml

The main YAML configuration was:

---
- hosts: ubuntu_hosts

  tasks:
    - name: install apache2
      ansible.builtin.apt:
        name: apache2
        update_cache: yes
        state: latest
      become: true

    - name: Start Apache
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
      become: true

I learned that ansible.builtin.apt is used to install Apache on Ubuntu. The become: true command gives Ansible administrator privileges to complete the task.

I ran the Ubuntu playbook:

ansible-playbook playbook-ubuntu-apache.yml -i inventory.ini

After that, I checked the Rocky Linux playbook:

cat playbook-rocky-apache.yml

The playbook used:

---
- hosts: rocky_hosts
  tasks:
    - name: Install Apache
      ansible.builtin.yum:
        name: httpd
        state: present
      become: true

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
      become: true

    - name: Enable HTTP and HTTPS services in firewalld
      ansible.posix.firewalld:
        service: "{{ item }}"
        zone: public
        permanent: true
        immediate: true
        state: enabled
      loop:
        - http
        - https
      become: true

    - name: Copy file from controller to remote host
      ansible.builtin.copy:
        src: ./files/examplewebpage.html
        dest: /var/www/html/examplewebpage.html
      become: true

I learned that Rocky Linux uses the yum module to install Apache. I also learned how Ansible can configure the firewall and copy files between machines.

I ran the Rocky playbook:

ansible-playbook playbook-rocky-apache.yml -i inventory.ini

Both playbooks completed successfully.

Exercise 2-2 – Using Ansible roles

For the final part, I learned about Ansible roles.

I opened the main playbook:

cat playbook-all-apache.yml

The main playbook contained:

---
- name: Install apache on all web servers
  hosts: all
  become: true

  roles:
    - installApache

  tasks:
    - name: Copy file from controller to remote host
      ansible.builtin.copy:
        src: ./files/examplewebpage.html
        dest: /var/www/html/examplewebpage.html

I also looked at the role files:

cat roles/installApache/tasks/main.yml
cat roles/installApache/tasks/Debian.yml
cat roles/installApache/tasks/Rhel.yml

The main.yml file checks the operating system family and selects the correct tasks.

For example, Ubuntu and the controller use Debian.yml, while Rocky Linux uses Rhel.yml.

I then ran the final playbook:

ansible-playbook playbook-all-apache.yml -i inventory.ini

This playbook installed Apache where needed and copied the custom HTML webpage to all three servers.

The playbook completed without any failed or unreachable machines.

Results:

The final output showed:

ansible_controller : ok=6 changed=2 unreachable=0 failed=0
rocky_1            : ok=7 changed=0 unreachable=0 failed=0
ubuntu_1           : ok=6 changed=1 unreachable=0 failed=0

This showed that all three machines were successfully configured.

Testing the websites

After running the final playbook, I opened the websites using my Windows browser.

I tested the controller:

http://192.168.56.10/examplewebpage.html

I tested Ubuntu:

http://192.168.56.20/examplewebpage.html

I tested Rocky Linux:

http://192.168.56.30/examplewebpage.html

All three servers displayed the custom webpage with the Success message.

This confirmed that Ansible had successfully copied the HTML file and that the Apache web servers were working.

## Summary of learning
During Session 2, I learned how to create and manage virtual machines using Vagrant and VirtualBox. I also gained more experience working with Ubuntu and Rocky Linux.

One of the main things I learned was how to install and configure Apache web servers on different Linux operating systems.

I also improved my understanding of SSH and how shared keys can be used to connect to different machines without entering passwords every time.

The most important part for me was learning Ansible. Before this exercise, I did not fully understand how automation works. After completing the practical tasks, I now understand how an Ansible controller can manage multiple servers using inventory files and playbooks.

I also learned about Ansible facts, debugging, modules and roles. I understood that roles make it easier to organise tasks and reuse the same configuration for different operating systems.

I faced some problems during the exercises, especially with SSH authentication and connecting to the correct folders in Linux. I also had an issue with Ubuntu package installation because some packages returned a 404 error. I managed to continue using the Ansible playbook, which updated the package cache before installing Apache.

Overall, this session helped me understand how multiple servers can be configured and managed automatically instead of doing everything manually. I feel more confident using Linux commands, SSH, Vagrant and Ansible after completing these exercises.