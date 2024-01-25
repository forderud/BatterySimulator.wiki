## System power states
Windows power states:
* Working (S0)
* Sleep (S1-S3 or S0-low-power)
* Hibernate (S4)
* Off (S5)

Doc:
* Driver: [System Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-power-states)
* Win32: [System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)

### Modern standby (S0 low-power)
* HW: [What is Modern Standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby)
* [Prepare software for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)
* [Prepare hardware for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-hardware-for-modern-standby)
* [Modern Standby States](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-states)

### Device power states
* [Device Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-power-states)
* [Device Low-Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)

All PnP compatible devices have a power state D0-D3:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/148298d5-9a44-4df9-868d-c03d3bb0140f)  

### Power state mapping
Device drivers are responsible for mapping system power states S0-S5 to device power states.

Example power state mapping for a GPU:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/86260364-7279-4e21-bf61-d2606973a316)

.. and a monitor:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/e007b05c-848a-4b48-9fa7-514006ea1615)

.. and a webcam:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/cb794789-56ee-4b1a-aa2c-f2ed20a11fbe)
