See https://github.com/forderud/IntelliMouseDriver/wiki/Driver-testing for how to get started

## Enable SimBatt driver logging
Break execution and send the following command to enable display of debug messages: **kd>**
```
ed nt!Kd_IHVDRIVER_Mask 0xff
```


## Unused flag
```
ed nt!Kd_DEFAULT_Mask 0xff
```
