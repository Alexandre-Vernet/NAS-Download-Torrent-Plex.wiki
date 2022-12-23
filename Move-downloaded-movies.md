You can run the shell script `/volume1/home/Alex/move-downloaded-movies.sh` that will move all the movies from `/volume1/Download/Transmission/complete/` to `/volume1/home/Alex/Films`.
The script doesn't copy folders, it copy only files.

To execute this script, run the command 
```shell
sh /volume1/home/Alex/move-downloaded-movies.sh
```

This script is running every 10 minutes (see [Cron page](https://github.com/Alexandre-Vernet/NAS/wiki/Cron)).