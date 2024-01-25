## System power states
* [System Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-power-states)

### Device power states
* [Device Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-power-states)
* [Device Low-Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)

All PnP compatible devices have a power state D0-D3:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/148298d5-9a44-4df9-868d-c03d3bb0140f)  

### Power state mapping
Device drivers are responsible for mapping system power states S0-S5 to device power states.

Example power state mapping for a GPU:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/86260364-7279-4e21-bf61-d2606973a316)
