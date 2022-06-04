VDMS added the feature of backing up the DB folder using the following options.

**These instructions assume you already install tar 1.28 and bsdtar for copying sparse folders.**

`sudo apt-get install bsdtar`

## Backup DB 
### Setting the Backing up options in the configuration file in VDMS (config-vdms.json) 
1. there is a variable called **autoreplicate_interval** specify the time intervale the application wants to back the DB folder up
2. There is a variable in the configuration file called **Unit** to specify the unit of the interval, it could be one of the following options (h (hour), m: minute, s: seconds). We are planning to add the date option to trigger the back_up at the specified date.
3. There is a flag called "backup_flag" in the config file to set the auto-replication thread and by default it is false, it could be changed in the configuration file

`
Example: 
autoreplicate_interval: 3
unit: "h" `
in this example, the backup will be triggered every three hours of the vdms-server life.
The default location of the backup DB is the db path that was specified in the vdms_config.json file. However,  this can be changed using **the backup_path variable** in the config_file

### Naming the backup DB:
Currently, the code produces the following output
1- .tar.gz file that represents the actual DB folder after compression
2- .json file that saves the configuration of the DB at the moment of backing it up
3- the name of the .tar.gz will be the day:date:time of the back_up to show the version/history of the backup
 `WedMay1816:37:122022.tar.gz` means that the backup happened on Wed May 18 at 16:37:22 
This name will be used by the configuration file in order to help restore it when needed

## Restoring the backup DB

In order to restore a version named "WedMay1816:37:122022.tar.gz"  for example apply the following steps:
1.  When vdms is being launched using the **-restore flag ** accompanied with the name of the db.tar.gz in our case it will be WedMay1816:37:122022.tar.gz  

1.  ./vdms -restore path/SatMar1216_.tar.gz  will retrieve the configuration file of that backup and will extract all the data inside the tar.gz folder then it will mount it to VDMS


