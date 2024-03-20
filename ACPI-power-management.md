[ACPI Specification 6.5](https://uefi.org/specs/ACPI/6.5/)


## System power states
ACPI compliant operating systems like Windows implement system power states S0-S5:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/b41144f3-ddbe-496f-8cb8-0f6696021f6d)

Notes:
* The wakeup latency should be <2 seconds from S1, and increasingly more for S2-S4.
* The computer _never_ transitions directly between states S1 and S4 since they require code execution that is not possible when the CPU is turned off (Windows Internals 7th ed. part 1, p.592). All transitions therefore goes through S0.
* This figure does not cover device-specific power management, such as dimming the display or stopping the HDD after X minutes of inactivity.

Docs:
* Driver: [System Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-power-states)
* Win32: [System power states](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)
* [System Sleeping States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-sleeping-states) - mentions system wakeup latency requirements

#### Modern standby (S0 low-power)
Modern standby was introduced in Win10 to reduce wakeup latencies. Not sure how exactly it related to ACPI modes.

Docs:
* HW: [What is Modern Standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby)
* [Prepare software for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)
* [Prepare hardware for modern standby](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-hardware-for-modern-standby)
* [Modern Standby States](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-states)

## Device power states
PnP compatible devices have power states D0-D3:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/148298d5-9a44-4df9-868d-c03d3bb0140f)  

HW vendors expose which of the D0-D3 states are supported for a given device, as well as the respective wakeup latencies.

Docs:
* [Device Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-power-states)
* [Device Low-Power States](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)
* [ACPI Device Class Specifications](https://uefi.org/specs/ACPI/6.5/Apx_A_Device_Class_Specifications.html) - mentions HW wakeup latency requirements

## Power state mapping
**Device drivers** are responsible for mapping _system_ power states S0-S5 to associated _device_ power states.

#### Example power state mappings
For a webcam:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/610b94e3-edba-425b-a197-d7b65291f092)

For a network card:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/4da0b88e-8b6a-4694-84c1-18897f25d804)

For a sound card:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/18454bd8-a139-49f3-96ee-7d3562fc51f0)

For a monitor:  
![image](https://github.com/forderud/BatterySimulator/assets/2671400/7fb28cba-4833-4efa-b47c-e34f2dc26f8e)
