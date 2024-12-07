To share a folder from 2 servers, you need a tunel VPN wich secure your connection and allow an easier way to connect.

# Tailscale
Tailscale can do that. You need to install it on the NAS and on your VPS. Connect to the tailscale website and run the curl command wich add your device to a tunel.
Once done, try to ping your target with the IP given IP by Tailscale.

If it's work, you can go to next step


```
tailscale login
```



```
tailscale status
```