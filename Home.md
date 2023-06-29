# NetIM-Meross Power Consumption Importer
Alluvio NetIM Script to import Power Consumption data from Meross Devices into NetIM to support sustainability initiatives.

## Overview
To plan and support sustainability initiatives, it is necessary to determine the exact power consumption and compare it with other system. This NetIM script queries the Meross IOT API, to request the actual power consumption measured by the [Meross MSS310 Smart Wifi Plug](https://shop.meross.com/products/meross-smart-wifi-plug-with-energy-monitor-mss310-eu-version) from a device (such as Desktop PC, Laptop, Server or Network Router). The received data is processed and transmitted for NetIM.

## Requirements
### Alluvio NetIM
Alluvio NetIM helps companies proactively discover, collect & monitor infrastructure and analyze performance. You need an existing installation of [NetIM](https://www.riverbed.com/products/alluvio-netim/).
- Alluvio NetIM 2.7.0 or higher

### Meross Smart Wifi Plug
- MSS310 (with Energy Monitor)
- Meross Cloud Account

### Server for periodic execution of the script
Basically, you can take any system that can run Python scripts. In the wiki, we use an Ubuntu server.
- [Ubuntu Server 22.04 LTS](https://ubuntu.com/download/server)

## Comment / Limitation
The Meross plugs and the underlying API are designed for consumers. When planning your project, this should be considered, as it is still unknown, e.g. how many sockets can be used in a Meross account. We therefore recommend using power metering only on a limited scale.