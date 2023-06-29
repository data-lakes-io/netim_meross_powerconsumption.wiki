# Introduction
The script must be periodic executed to request power consumption data from the Meross API and to import the data into Alluvio NetIM. In general, you just need to make sure that the script is started once every x minutes. 
This can easily be done via a cron job on a Linux system. However, to get better control over the planning and to review the logs, we're using [Cronicle](https://github.com/jhuckaby/Cronicle) on an Ubuntu system. This wiki will help you to set up this environment.




