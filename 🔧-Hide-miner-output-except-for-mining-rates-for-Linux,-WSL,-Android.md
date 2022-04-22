### How to: Hide miner output except for mining rates for Linux, WSL, Android

**Censoring output in terminal to only show rates**
````
2>&1 | grep --color=never -o "annmine.rs.*Ke.*"
````

> ℹ️ Append this to the end of your mining command, or systemd service (Linux). Alternatively, edit your 'one-click' script to include this at the end.