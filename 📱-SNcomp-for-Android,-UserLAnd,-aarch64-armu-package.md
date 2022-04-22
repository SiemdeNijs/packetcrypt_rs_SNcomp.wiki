### How to download SNcomp and mine PKT on Android

Mining PKT on Android is something I've tried to push. In some cases it could be profitable cost wise, but it is not advised right. Mostly, because phones under 100% usage, getting very hot, and that could very well cause dangerous situations. 

One could speculate about prices, or hardware costs. But especially the idea reachability and decentralization pushed me to try and further push PKT mining performance on android phones. Hence, being able to solar charge as well. 

I share these instructions for other enthousiast. Perhaps, soon it'll bear fruit. Here we go.

### Fist install the UserLAnd app for Android 
[*Click here to go to UserLAnd on the PlayStore*](https://play.google.com/store/apps/details?id=tech.ula)

1. Setup the Debian distro.

> _ℹ️  unsure how to do this, follow their app's walk-through._

2. Look up how to "unrestrict battery usage" & "unrestrict data usage" in your phone settings. 

> _ℹ️  often under settings -> Apps -> UserLAnd, & check if the app has all the correct permissions._

3. Run sudo apt update & sudo apt upgrade upon first usage. 

````
sudo apt update & sudo apt upgrade
````

> _ℹ️  if that fails, try to run the commands without the "sudo" pre-fix_

4. Install needed packages with the following command.

````
sudo apt install wget && sudo apt install tmux && sudo apt install nano
````

5. Once installed, run the command "dpkg --print-architecture".

````
dpkg --print-architecture
````

6A. **If the "dpkg --print-architecture" returns 'arm64', use this command:**

````
wget -O ~/packetcrypt https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases/download/release/packetcrypt_aarch64_linux && chmod +x ~/packetcrypt

````

6B. **If the "dpkg --print-architecture" returns 'armhf', use this command:**

````
wget -O ~/packetcrypt https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases/download/release/packetcrypt_armu_linux && chmod +x ~/packetcrypt

````

7. Now continue to wget a bash script, to run the miner:

````
wget -O ~/minepkt.sh https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases/download/release/mobile.sh && chmod +x ~/minepkt.sh
````

8. Now continue to wget a bash script to run the miner in tmux:

````
wget -O ~/pkttmuxmine.sh https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases/download/release/pkttmuxmine.sh && chmod +x ~/pkttmuxmine.sh

```` 


***

### ⚠️ edit to the config your address, use the following command:

````
nano ~/minepkt.sh
````

> ⚠️ ON PHONES YOU SHOULD ALWAYS USE THE "-t x" option in the file, edit the limited threads to about half of your total. Edit, and try to find the sweet spot per phone. Performance is otherwise impacted greatly.

> ℹ️ To save: Hit CTRL + X To exit, "Y" to save when prompted, hit enter.

### Start mining with the following commands:

> Start the miner: "~/pkttmuxmine.sh".

> Stop the miner: "tmux attach-session -t miner" and hit CTRL + C.

> Show miner session/screen: "tmux attach-session -t miner"


