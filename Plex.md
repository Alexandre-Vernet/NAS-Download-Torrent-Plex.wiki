# What is Plex
Plex is a tool wich can group all your movies and series and display it in a interface type Netflix. You can search a movie, start a new series, resume your episode, add movies to a watch list, list actors and associate movies, etc.

![Screenshot_3](https://user-images.githubusercontent.com/72151831/209315492-d026a83a-21e6-4537-9b07-1d821c351a1e.png)


# Installation
- Install Plex on the VPS via docker (you can found a docker-compose file on Docker Hub)
- Run the app and follow the steps to install it
- Select the folder mounted from the step [CIFS](https://github.com/Alexandre-Vernet/NAS-Download-Torrent-Plex/wiki/CIFS)


You can open the Plex interface and see that Plex is indexing all your movies in the interface. At any changes in the folder, Plex index the new movies / series. When Plex find a movie, he rename it, he add a miniature, tags (action, comedy, drama, etc), synopsis, etc. To simplify, Plex does everything, you just need to download torrent, add it to a folder and Plex does the rest.
