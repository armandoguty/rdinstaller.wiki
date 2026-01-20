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
sudo cp -r /opt/rustdesk-api-server /opt/rustdesk-api-server-BK
cd /opt/rustdesk-api-server
sudo git pull https://github.com/armandoguty/rustdesk-api-server.git
```
Restart your server