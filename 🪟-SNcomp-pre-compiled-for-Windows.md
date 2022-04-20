### How to download SNcomp & start mining on Windows


To download the packetcrypt_rs_SNcomp executable for Windows, head over to [the releases](https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/releases). 

Once downloaded it's advised to rename it to "packetcrypt.exe", and place it in a easy to reach location. 

Open cmd/powershell/Windows terminal and you can start mining right away with the following command:

```
X:\path\to\packetcrypt.exe ann -p pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com http://pktco.in
```

> "X:\path\to\packetcrypt.exe" : replace this to the path where you've placed the executable.

_Example: "C:\Users\Siem\pkt\packetcrypt.exe"._

> "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj" : replace this with your own PKT address.

_Example: "pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj"._

> "http://pool.pkt.world http://pool.pktpool.io http://pool.pkteer.com http://pktco.in" : replace this with your preferred pool order.

_Example: [Refer to the active pool link directory, and configure as wished based on difficulty, etc]()._


***

**Optional: limit the threads used by the miner:**

> "X:\path\to\packetcrypt.exe ann -t 8".... and continue command, as in the example above.
_Example: In this example 16 threads will be used. On a processor with 16 available threads, this would limit the workload to x threads._ 