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

Additional tools:
```bash
apt install git
```

After that:
```bash
git config --global user.name "Ben Ferdinandus"
git config --global user.email "2flyfish@gmail.com"
```

# Create systemd for dotnet app
https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-8.0&tabs=linux-ubuntu
https://tecadmin.net/create-systemd-service-for-dotnet-application-on-linux/

# Bonjour service (ook wel zeroconf of mDns)
https://stackoverflow.com/questions/51287349/advertise-with-servicediscovery-dnssd-discover-with-bonjour

https://github.com/Microsoft/Windows-appsample-networkhelper/blob/7ac7f7a04cd4143302c9bb86fd482e633e6fd882/NetworkHelper/DnssdManager.cs#L100

# Handy?
High performance .Net assembly for dissecting and constructing network packets such as ethernet, ip, tcp, udp etc. https://github.com/dotpcap/packetnet 

