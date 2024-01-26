## System power states
Windows power states:
* Working (**S0**)
* Sleep (**S1-S3** or **S0-low-power**)
* Hibernate (**S4**)
* Off (**S5**)

The computer _never_ transitions directly between states S1 and S4 since they require code execution that is not possible when the CPU is turned off (Windows Internals 7th ed. part 1, p.592). All transitions therefore goes through S0.

Doc:
* Driver: [System Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-power-states)
* Win32: [System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)

### Modern standby (S0 low-power)
* HW: [What is Modern Standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby)
* [Prepare software for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)
* [Prepare hardware for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-hardware-for-modern-standby)
* [Modern Standby States](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-states)

## Device power states
* [Device Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-power-states)
* [Device Low-Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)

All PnP compatible devices have a power state D0-D3:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/148298d5-9a44-4df9-868d-c03d3bb0140f)  

## Power state mapping
Device drivers are responsible for mapping system power states S0-S5 to device power states.

Example power state mapping for a monitor:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/7fb28cba-4833-4efa-b47c-e34f2dc26f8e)

.. and a webcam:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/610b94e3-edba-425b-a197-d7b65291f092)
