# Process of getting dotnet working

The following sites/video's where used to setup dotnet on RPi
* https://www.youtube.com/watch?v=xdIvpPRLK9g  (https://basementprogrammer.com/iot-for-the-net-developer )
* https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual#scripted-install 
* https://learn.microsoft.com/en-us/dotnet/core/tools/enable-tab-autocomplete

Install dotnet:
```bash
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x ./dotnet-install.sh
./dotnet-install.sh --version latest
```

After ms install script:
```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc 
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc 
source ~/.bashrc
```
# Rider
## Configure remote debugging in Rider
- https://www.jetbrains.com/help/rider/SSH_Remote_Debugging.html#configure-connection-to-remote-machine

We need to figure out how this would work with vsCode or Vistual Studio 2024 Community edition

# Visual Studio 2022 community
## Publish solution to RPi
I have made a Publish profile that publishes the solution to a local folder. (I have taken inspiration from https://gmnenad.com/2020/04/publishing-visual-studio-dotnet-app-to-linux/ and replaces winSCP with commandline scp) Then calls scp to copy the files over to the pi. To be able to do that you have to configure private-public key access to the Pi (I used instructions from this page https://stackoverflow.com/a/47675173 and this page https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)

- on your develop machine generate a new ssh-key and don't enter a passphrase

  `ssh-keygen`
- Then copy the generated public file to the Pi

  `scp ~\.ssh\id_rsa.pub throttle-x.local:~/`
- Then log on to the Pi and execute the following commands (check if the folder ~\.ssh exists, if so skip the first step)
  ```bash
  mkdir .ssh
  cat id_rsa.pub >> .ssh/authorized_keys && rm id_rsa.pub
  ```
Now you should be able to connect ssh from your develop machine to the pi without entering any passphrase/password info\

Then in Visual Studio click the menu Build, then Publish ThrottleX.Core, and click publish. This process will build the project and copy the files to the Pi

## Remote debug over ssh
TODO: figure out how... 

~~Maybe use this extension... https://marketplace.visualstudio.com/items?itemName=SuessLabs.VSLinuxDebugger~~

https://learn.microsoft.com/en-us/dotnet/iot/deployment

https://learn.microsoft.com/en-us/dotnet/iot/debugging?tabs=self-contained&pivots=vscode

https://github.com/Microsoft/MIEngine/wiki/Offroad-Debugging-of-.NET-Core-on-Linux---OSX-from-Visual-Studio

# Run the app
When the project has been published to the Pi log on to the pi and then run
```bash
cd ThrottleX
bash start-throttle-x.sh
```

# Build background worker service (and startup as systemD)

- https://stackoverflow.com/questions/58274763/hosting-web-api-in-net-core-worker-service-cannot-reference-iwebhostenvironme
- https://code-maze.com/aspnetcore-running-applications-as-linux-service/
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-8.0&tabs=visual-studio
- https://www.youtube.com/watch?v=XA_3CZmD9y0

# Create systemd for dotnet app
- https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-8.0&tabs=linux-ubuntu
- https://tecadmin.net/create-systemd-service-for-dotnet-application-on-linux/

# Bonjour service (ook wel zeroconf of mDns)
- https://stackoverflow.com/questions/51287349/advertise-with-servicediscovery-dnssd-discover-with-bonjour
- https://github.com/Microsoft/Windows-appsample-networkhelper/blob/7ac7f7a04cd4143302c9bb86fd482e633e6fd882/NetworkHelper/DnssdManager.cs#L100

# WiThrottle Protocol
- https://www.jmri.org/help/en/package/jmri/jmrit/withrottle/Protocol.shtml

# For the frontend

https://github.com/hydrostack/hydro/ give the feeling of a single page app without the bulkiness of Blazor.

https://www.youtube.com/watch?v=CwZjQJHwHbQ

# Handy?
High performance .Net assembly for dissecting and constructing network packets such as ethernet, ip, tcp, udp etc. https://github.com/dotpcap/packetnet 

# Nice to have
- Have the app published as a self contained package. No need to manage dotnet on the rpi.
- 7 Inch Touchscreen Hdmi-Compatibel Scherm Voor Rpi 4b https://nl.aliexpress.com/item/1005001485174459.html
