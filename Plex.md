# What is Plex
Plex is a tool wich can group all your movies and series and display it in a interface type Netflix. You can search a movie, start a new series, resume your episode, add movies to a watch list, list actors and associate movies, etc.

![Screenshot_3](https://user-images.githubusercontent.com/72151831/209315492-d026a83a-21e6-4537-9b07-1d821c351a1e.png)


**Plex** get all the files in the folder `/volume1/home/Alex/Films` and display them on an interface.

# Installation
- Install Plex on a server via docker (you can found a docker-compose file on Docker Hub)
- Run the app and follow the steps to install it
- Create a VPN tunnel to link the NAS and the VPS with a secure connection (I used Tailscale)
- Mount to folder "Films" from NAS to VPS
- Select the folder mounted
- It's done !

You can open the Plex interface and see that Plex is indexing all your movies in the interface. At any changes in the folder, Plex index the new movies / series. When Plex find a movie, he rename it, he add a miniature, tags (action, comedy, drama, etc), synopsis, etc. To simplify, Plex does everything, you just need to download torrent, add it to a folder and Plex does the rest.
