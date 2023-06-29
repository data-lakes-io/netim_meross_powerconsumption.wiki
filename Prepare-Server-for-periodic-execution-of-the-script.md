# Introduction
The script must be periodic executed to request power consumption data from the Meross API and to import the data into Alluvio NetIM. In general, you just need to make sure that the script is started once every x minutes. 
This can easily be done via a cron job on a Linux system. However, to get better control over the planning and to review the logs, we're using [Cronicle](https://github.com/jhuckaby/Cronicle) on an Ubuntu system. This wiki will help you to set up this environment.

# Prepare Ubuntu Server
Please install the following packages on your Ubuntu system:  
`sudo apt install nodejs python3-pip python3-venv nano`
  
  

# Install Cronicle
## Execute Cronicle Installation script
`sudo curl -s https://raw.githubusercontent.com/jhuckaby/Cronicle/master/bin/install.js | node`

## Setup Cronicle
`sudo /opt/cronicle/bin/control.sh setup`

## Start Cronicle
`/opt/cronicle/bin/control.sh start`  

Give it a minute to decide to become primary, then send your browser to the server on the correct port:    

`http://YOUR_SERVER_HOSTNAME:3012/`
  
  
  

# Install NetIM Meross Power Consumption Script
## Clone the Git Repository to your server:
`cd /opt`  


`sudo git clone https://github.com/data-lakes-io/netim_meross_powerconsumption.git`

## Create Virtual Env
`cd /opt/netim_meross_powerconsumption/code`  

`sudo python3 -m venv venv`  


## Active Virtual Env and install dependencies
`sudo source venv/bin/activate`  

`sudo pip install requests`  

`sudo pip install meross_iot`  

`deactivate`  


## Create Config file
Create a config.py file with your credentials and NetIM URLs:  

`cd /opt/netim_meross_powerconsumption/code`  

`sudo nano config.py`  


### Content of config.py:   
```
#!/usr/bin/env python  
  
netim = {  
    "coreApiBaseUrl": "https://192.168.5.97:8543",  
    "apiUser": "<username>",  
    "apiPassword": "<password>",  
    "validateSslCertificate": "False",  
    "metricsName":"Alluvio NetIM Power Consumption Metric"  
}  

meross = {  
    "apiEmail":"<email>",  
    "apiPassword":"<password>"  
}
``` 
  
### Required Changes on config.py
Please modify the following parameters:  

**netim**  
| Settings | Usage  |
| -------- | ------ |
| coreApiBaseUrl | The Url of your Alluvio NetIM Core Server |
| apiUser | NetIM User with permissions to use the API |
| apiPassword | NetIM User Password |

**meross**  
| Settings | Usage  |
| -------- | ------ |
| apiEmail | Email of your Meross Cloud Account |
| apiPassword | Meross Cloud Account Password |
  
  
## Test Script
Please execute the following commands to test your script:  
```
cd /opt/netim_meross_powerconsumption/code 

source venv/bin/activate 

python3 /opt/netim_meross_powerconsumption/code/main.py   

deactivate   
``` 
  
  
## Create Cronicle Scheduler Task
* Login into your Cronicle UI (http://YOUR_SERVER_HOSTNAME:3012/) with admin/admin
* Selected **Schedule**
* Press **Add Event...**
* Enter an **Event Name** (such as Instant Power Consumption Meross)
* Check the checkbox at **Event Enabled**
* Select General **Category**
* At **Plugin* select **Shell Script** an enter the following Script Sources

```
#!/bin/bash  

cd /opt/netim_meross_powerconsumption/code  

source venv/bin/activate  

python3 /opt/netim_meross_powerconsumption/code/main.py  

deactivate
```

  
* Select **Add Date/Time Stamps to Log** in the Plugin Parameters
* At **Timing** select Hourly and all Minutes (:00,:05,:10,:15,:20,:25,:30,:35,:40,:45,:50,:55). The event will run text should be displayed as **Every 5 minutes**  
* Save the Event














