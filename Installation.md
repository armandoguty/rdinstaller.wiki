### Requirements
- A clean installation of Linux we suggest Debian 12 or Ubuntu 22.04.
- A public IP address.
- Open TCP ports 80 (HTTP) and 443 (HTTPS) for external access for the API, open ports 21115-21117 TCP and 21116 UDP for the signal servers and relay servers.
- A Fully Qualified Domain Name (FQDN) pointing to your public IP, e.g., InfiniteRemote.example.com.

## Installation Process
The installation process involves downloading and running the installation script, which automates the setup of the InfiniteRemote service.

Login as Root: Ensure you are logged in as the root user or a user with sufficient privileges to install software and modify system settings.

### Create User

```
useradd -m -G sudo -s /bin/bash infinite
passwd infinite
su - infinite
```

### Download the Installation Script:

```
wget https://raw.githubusercontent.com/armandoguty/rdinstaller/main/install.sh
```
### Run the Installation Script:

```
chmod +x install.sh
./install.sh
```
Follow the on-screen instructions to complete the installation. The script will guide you through the configuration process, including setting up required software, firewalls, and system services.
