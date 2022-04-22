### How to: log miner output to a file, for Linux, WSL or Android

**Log all output to a file, while still censoring output in console to only show rates**
````
2>&1 |&tee -a /var/log/pkt.log | grep --color=never -o "annmine.rs.*Ke.*"
````

**Simply log all output to a file**
````
2>&1 |&tee -a /var/log/pkt.log"
````

You should edit `/var/log/pkt.log` to the destination where you want to log, it will append to the file instead of overwriting it each time.

> ℹ️ Append this to the end of your mining command, or systemd service (Linux). Alternatively, edit your 'one-click' script to include this at the end.