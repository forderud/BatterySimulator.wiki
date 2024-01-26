# Power management fundamentals

## Information sources
Per-battery pack information:
* Battery charge level and other metadata.
* AC vs. DC power status.

These are both provided by the [battery miniclass driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/battery/writing-battery-miniclass-drivers). HW vendors using "standard" battery packs can usually use the in-built ACPI `cmbatt.sys` driver included in Windows. However, HW vendors relying on custom battery pack integration might also need to develop a custom miniclass driver.

Windows [Battery and charging](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/battery-and-charging) documentation.

## Power configuration
Use "Power Options" UI or [Powercfg](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options).

## Device compatibility
All relevant devices need to be plug-n-play compatible and power-management aware. The associated device driver need to provide the following:
* Power state mapping between system power state (S0-S5) and device power state (D0-D3).
* [Save and restore context](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states) state for the HW when transitioning between device power states.

This means that most applications doesn't need to think about power management, since all devices are automatically powered on & off without applications noticing it.