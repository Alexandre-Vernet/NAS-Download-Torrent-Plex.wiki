Each 10 minutes, all files in the `/volume1/Download/Transmission/complete/` are moves in the `/volume1/home/Alex/Films` folder.
This action is executed by the shell script **move-downloaded-movies.sh**, running every 10 minutes in the `/volume0/usr/builtin/etc/crontabs/root` file via the command
```shell
*/10 * * * * sh /volume1/home/Alex/move-downloaded-movies.sh
```