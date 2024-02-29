## On _target_ machine
```
bcdedit /debug on
bcdedit /dbgsettings serial debugport:1
```
Then reboot.

## On _host_ machine
```
Set-VMComport -VMName <VMName> -Number 1 -Path \\.\pipe\VMKernelDbg
Get-VMComport -VMName <VMName>
```

Connect with WinDbg using COM named pipe `\\.\pipe\VMKernelDbg`

Break the debugger and type in the following to enable debug messages: `ed nt!Kd_IHVDRIVER_Mask 0xff`