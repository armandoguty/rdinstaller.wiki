## Upgrade Process
The upgrade process involves downloading and running the upgrade script, which automates the upgrade of the RustDesk services.

Login as Root: Ensure you are logged in as the root user or a user with sufficient privileges to install software and modify system settings.

### Download the Upgrade Script:

```
wget https://raw.githubusercontent.com/armandoguty/rdinstaller/main/update-rustdesk.sh
```
### Run the Upgrade Script:

```
sudo chmod +x update-rustdesk.sh
sudo ./update-rustdesk.sh
```
Follow the on-screen instructions to complete the Upgrade.

### Update the API Server
```
(Backup your API Folder)
sudo cp -r /opt/rustdesk-api-server /opt/rustdesk-api-server-BK
(move to your API folder and Git Pull)
cd /opt/rustdesk-api-server
sudo git pull https://github.com/armandoguty/rustdesk-api-server.git

Restart your server
```