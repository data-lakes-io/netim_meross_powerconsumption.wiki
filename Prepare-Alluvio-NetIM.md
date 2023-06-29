# User Defined Metrics
## Configuration
NetIM requires the MIB to recognize the imported data. Please define a new User Defined Metrics:

Choose Action
* Login into NetIM with administrative rights
* Open CONFIGURE > All Settings
* Select **User Defined Metrics** in the Monitor section
* Select **Add user-defined metric class** and press Next

Select Metrics
* Upload the [MIB file](https://github.com/data-lakes-io/netim_meross_powerconsumption/blob/main/NetIM_MIB/POWER_METRIC.MIB) from this project
* Select Power_Metric.mib in left panel
* Select all metrics in the right panel (MetricPowerW, MetricVoltage, MectricCurrent)
* Press Next

Edit Metric Class
* Enter "Alluvio NetIM Power Consumption Metric" as Name
* Enter "Alluvio NetIM Power Consumption Metric" as Description
* Press Next

Configure Metrics
* For MetricPowerW, change the Display Name to "Power" and enter Watt as Units and select Alertable
* For MetricVoltage, change the Display Name to "Voltage" and enter Volt as Units and select Alertable
* For MetricCurrent, change the Display Name to "Current" and enter Amp as Units and select Alertable

Summary
* Review the configuration and close the wizard with Finish

## Comment
The default Metric Class Name (Alluvio NetIM Power Consumption Metric) is used to identify the metric class in the script. When you modify the name, please modify the metricsName setting in the config.py as well.

# Devices
Please ensure that your NetIM Device list includes the device how you would like to monitor. The Device Name must fit to the Device Name in Meross. (The NetIM Device Name is case-insensitive, but the Meross Device Name must be configured in UPPER letters!