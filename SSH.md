# SSH

## Connect to the server
To connect to the NAS server, you can run the command
```sh
ssh [USER]@[IP]
```

It gonna start an SSH session using the port **13**.

## Connect to the server with an ssh key
You can connect to the server without password if you add an ssh-key to the server using the following commands :

1. Generate an ssh-key on your computer

```sh
ssh-keygen
```

2. Copy your keys to the target server

```sh
ssh-copy-id -p [PORT] [USER]@[IP]
```

3. Connect to the server via SSH

```sh
ssh [USER]@[IP]
```

And see if the server ask you a password. If not, it's working.

4. Optional : Verify the ssh key
Check to make sure that only the key(s) you wanted were added 

```sh
cat .ssh/authorized_keys
```
