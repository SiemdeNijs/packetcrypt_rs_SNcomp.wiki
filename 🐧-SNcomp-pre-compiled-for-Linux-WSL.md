### How to download SNcomp and mine PKT on Linux or WSL


To download the packetcrypt_rs_SNcomp executable for Linux, head over to [the releases](https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases). 

_Alternatively, use wget, curl or a like if familiar with it_.
````
wget -O ~/packetcrypt https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases/download/release/packetcrypt_x8664_linux && chmod +x ~/packetcrypt
````

Once downloaded it's advised to rename it to "packetcrypt", and place it in a easy to reach location. 

***

### First give the miner executable permissions with the following command:

```
chmod +x /path/to/file/packetcrypt
```

_Example: "chmod +x /root/home/packetcrypt"._ 

_Side note: some people may need to use "**sudo** chmod +x ..."._



### Open a terminal and you can start mining with the following command:

```
/root/home/packetcrypt ann -p pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com
```

> "/root/home/packetcrypt" : replace this to the path where you've placed the miner.

_Example: "/root/home/packetcrypt"._

> "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj" : replace this with your own PKT address.

_Example: "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj"._

> "http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com" : replace this with your preferred pool order.

_Example: [Refer to the active pool link directory, and configure as wished based on difficulty, etc.]()_


***

**Optional: limit the threads used by the miner:**

> "/root/home/packetcrypt ann -t 8".... and continue command, as in the example above.

_Example: In this example this would limit the workload to "8" threads._ 