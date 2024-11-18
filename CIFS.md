# Mount the folder

Since your servers are connected, we can mount the "Films" folder from the NAS to the VPS. It's like a windows shortcut : you can read and write files from the VPS. (You may need to share your folder on the NAS (On Asustor, you can connect to your NAS, open a folder an go to "shared link", then, add the folder you want to share)

Get the IP from the NAS 
```
tailescale status
```

Run the command from the VPS
```
 sudo mount -t cifs //[VPN NAS IP]/[SOURCE PATH] [DESTINATION PATH] -o username=[USERNAME],vers=3.0
```

Now, you should be able to see all the movies present on the NAS.