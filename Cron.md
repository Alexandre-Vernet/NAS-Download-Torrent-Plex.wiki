Each 3 minutes, the script [move-downloaded-movies](https://github.com/Alexandre-Vernet/NAS-Download-Torrent-Plex/wiki/Move-downloaded-movies) is executed by a cron, located in `/volume0/usr/builtin/etc/crontabs/root` file.


```shell
*/10 * * * * sh /volume1/home/Alex/move-downloaded-movies.sh
```