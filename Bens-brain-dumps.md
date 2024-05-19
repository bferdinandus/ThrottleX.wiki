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

