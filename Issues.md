# 'Host is down'
Check VPN connection, sometimes, it's disconnect and you need to login again

# Can't add your librairie
You need to go to http://[SERVER URL]:[PORT] instead domain name to configure Plex

# Plex didn't show movies
Check permission
```
sudo chown -R 1000:1000 /etc/Plex/Films
sudo chmod -R 755 /etc/Plex/Films
```

Restart stack & container
