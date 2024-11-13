# OSINT LIAR Linux Installation
Download the latest Debian package from the Google Drive https://drive.google.com/drive/folders/1U4EdhaZFFBcUdFiOmCwQUQsR3gOG3GwB

To install the package run 

`sudo dpkg -i Lia.Cli.1.X.X.X.linux-x64.deb`

To start the OSINT LIAR Server run

`Lia.Cli -u` 
this will start the application under your user. 

### Runtime Issues
You may need to install the .net framework on your Linux machine in order for OSINT LIAR to run. There looks like this
```
You must install or update .NET to run this application.

App: /usr/share/Lia.Cli/Lia.Cli
Architecture: x64
Framework: 'Microsoft.NETCore.App', version '8.0.0' (x64)
.NET location: /usr/share/dotnet
```

For Ubuntu <= 20 use the command
```bash
sudo apt-get update && sudo apt-get install -y dotnet-sdk-8.0
```