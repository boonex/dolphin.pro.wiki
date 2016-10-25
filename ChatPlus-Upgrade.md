To upgrade your current Chat+ instance follow these steps:

- Stop old version, you can do it by running `example-stop.sh` script, which is modified for your needs

- [Download the latest version](http://ci.boonex.com/chat/latest.php) 

- The following command is recommended to download it with the correct filename: 

  ```wget --content-disposition http://ci.boonex.com/chat/latest.php```

- Unarchive it, `bundle` directory will be created, you can rename it for your convenience

- Change the current directory to `bundle` or renamed directory (if you changed the name)

- Run the commands from `example-init.sh` script, or just run `sh example-init.sh`

- Run new server by renaming & modifying `example-start.sh` script

Upgrade of database should happen automatically and it should retain old chat data.

---

NOTE: when upgrading from 0.35.0 to 0.43.0 make sure to run `sudo n 4.5`