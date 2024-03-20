[ACPI Specification 6.5](https://uefi.org/specs/ACPI/6.5/)


## System power states
Windows system power states:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/b41144f3-ddbe-496f-8cb8-0f6696021f6d)

The wakeup latency for S1 is specified to <2 seconds, and increasing for S2-S4.

The computer _never_ transitions directly between states S1 and S4 since they require code execution that is not possible when the CPU is turned off (Windows Internals 7th ed. part 1, p.592). All transitions therefore goes through S0.

Note that this figure does not cover device-specific power management, such as dimming the display or stopping the HDD after X minutes of inactivity.

Doc:
* Driver: [System Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-power-states)
* Win32: [System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)
* [System Sleeping States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-sleeping-states) - mentions system wakeup latency requirements

#### Modern standby (S0 low-power)
Modern standby was introduced in Win10 to reduce wakeup latencies. Not sure how exactly it related to ACPI modes.

* HW: [What is Modern Standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby)
* [Prepare software for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)
* [Prepare hardware for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-hardware-for-modern-standby)
* [Modern Standby States](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-states)

## Device power states
* [Device Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-power-states)
* [Device Low-Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)
* [ACPI Device Class Specifications](https://uefi.org/specs/ACPI/6.5/Apx_A_Device_Class_Specifications.html) - mentions HW wakeup latency requirements

All PnP compatible devices have a power state D0-D3:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/148298d5-9a44-4df9-868d-c03d3bb0140f)  

## Power state mapping
Device drivers are responsible for mapping system power states S0-S5 to device power states.

Example power state mapping for a monitor:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/7fb28cba-4833-4efa-b47c-e34f2dc26f8e)

.. and a webcam:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/610b94e3-edba-425b-a197-d7b65291f092)

..and a network card:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/4da0b88e-8b6a-4694-84c1-18897f25d804)

..and sound card:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/18454bd8-a139-49f3-96ee-7d3562fc51f0)

..and a USB hub:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/0b133632-a5d6-485f-ac7f-bab261862f1e)

..and a USB device:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/099fca1a-d6ba-482e-815e-551208a25a3b)
