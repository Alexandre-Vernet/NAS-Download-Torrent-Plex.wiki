# Connect to the server
To connect to the NAS server, you can run the command
```shell
ssh Alex@192.168.1.142 -p 13
```

It gonna start an SSH session on the 192.168.1.142 address using the port **13**, with the user **Alex**.

## Connect to the server with an ssh key
You can connect to the server without password if you add an ssh-key to the server using the following commands :

1. Generate an ssh-key on your computer

```sh
ssh-keygen
```

2. Copy your keys to the target server

```sh
ssh-copy-id -p 13 Alex@192.168.1.142
```

3. Connect to the server via the ssh key

```sh
ssh Alex@192.168.1.142 -p 13
```

4. Verify the ssh key
Check to make sure that only the key(s) you wanted were added 

```sh
cat .ssh/authorized_keys
```
