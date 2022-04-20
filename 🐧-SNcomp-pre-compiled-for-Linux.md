### How to download SNcomp and mine PKT on Linux


To download the packetcrypt_rs_SNcomp executable for Linux, head over to [the releases](https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases). _Alternatively, use wget, curl or a like if familiar with it_.

Once downloaded it's advised to rename it to "packetcrypt", and place it in a easy to reach location. 

***

### Before we can use the miner we'll have to give it executable permissions. We'll can do that with the following command:

```
chmod +x /path/to/file/packetcrypt
```

_Example: "chmod +x /root/home/packetcrypt"._ 

_Side note: some people may need to use "**sudo** chmod +x ..."._



### Open a terminal to work in and you can start mining right away with the following command:

```
/root/home/packetcrypt ann -p pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com http://pktco.in
```

> "/root/home/packetcrypt" : replace this to the path where you've placed the miner.

_Example: "/root/home/packetcrypt"._

> "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj" : replace this with your own PKT address.

_Example: "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj"._

> "http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com http://pktco.in" : replace this with your preferred pool order.

_Example: [Refer to the active pool link directory, and configure as wished based on difficulty, etc.]()_


***

**Optional: limit the threads used by the miner:**

> "/root/home/packetcrypt ann -t 8".... and continue command, as in the example above.
_Example: In this example 16 threads will be used. On a processor with 16 available threads, this would limit the workload to x threads._ 