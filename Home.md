This project is created to automate torrent download for movies and series and display them in a interface on an NAS server.
It gonna : 
1. Download movies / series via torrent
2. Group downloaded content in a folder named "Films"
3. List all the movies in an interface

On the server, there is a folder named "Films" located in `/volume1/home/Alex/Films`. In this folder, there are a lot of series and movies.

# Plex
The interface **Plex** get all the files in this folders and display them on an interface.
![Screenshot_3](https://user-images.githubusercontent.com/72151831/209315492-d026a83a-21e6-4537-9b07-1d821c351a1e.png)

To do this, you need to install Plex on the NAS's store.
- Follow the steps to install Plex
- Select the folder which contains your movies
- It's done !

You can open the Plex interface and see that Plex is indexing all your movies in the interface. At any changes in the folder, Plex index the new movies / series. When Plex find a movie, he rename it, he add a miniature, tags (action, comedy, drama, etc), synopsis, etc. To simplify, Plex does everything, you just need to download torrent, add them to a folder and Plex does the rest.

## Some Plex feature
- Add movies in the *watch list* tab to watch them later
- Create multiple session like Netflix.
- Resume movies
- List actors and associate movies
- Configure a remote access
- And more
