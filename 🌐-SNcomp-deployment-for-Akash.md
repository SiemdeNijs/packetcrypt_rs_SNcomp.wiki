### How to use SNcomp and mine PKT on Akash

Please refer to the official [Akash docs](https://www.akashlytics.com/deploy) if you're unfamiliar with deploying anything to it. 

You can use the following deployment file to mine PKT with SNcomp on the Akash Network. 

https://github.com/SiemdeNijs/packetcrypt_rs_SNcomp/blob/main/deploy.yml

### Available variables

```
"HTTPS_PROXY=http://username:password@PROXYURLORIP:3128":

"HTTP_PROXY=http://username:password@PROXYURLORIP:3128":

Set both HTTPS/HTTP Proxy variables to use that in the container. Leave empty if not needed.

WALLET_ADDR="pkt1qc4l3wgtkx3t4qez6pun5k73cktcdczkqqutwnj":
Set to your wallet PKT address

POOL1="poolurl" - POOL5="poolurl":
Set to your preferred poolorder. Example: POOL1="http://pool.pkt.world", POOL2=".... etc.

LOGRATES="0":
Leave on "0" to show everything as normal, put on "1" if you'd only like to log rates.

THREADS="8":
Limits the threads, with the "-t" flag of the miner.
```