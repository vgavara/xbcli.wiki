# Overview
_xbcli devices_ is a command set for managing XBee device profiles.

A device profile is a set of properties that describe the device and define how to access it. Some of these properties are:

* The device hardware type.
* The serial port that connects the _xbcli_ host and the XBee device and its features (baudrate, parity, data bits and stop bits).


# xbcli devices commands

## xbcli devices add
Adds a device profile.

The profile is stored in a file called `xbcli-profiles` in the local directory or in the directory set by the env. var `$XBCLI_PROFILES_DIR` if defined.

### Usage
```
xbcli devices add [-i, --id=PROFILE_ID]
	[-h, --hardware=HARDWARE_TYPE] 
	[-s, --serial=SERIAL_PORT] 
	[-b, --baudrate=BAUD_RATE] [-p, --parity=PARITY] [-d, --data-bits=DATA_BITS] [-o, --stop-bits=STOP_BITS]
```

### Command arguments
#### -i, --id
Unique profile id.

#### -h, --hardware
Device hardware type. Must be one of these values:
* `s1`: XBee Series 1(PRO)
* `s2`: XBee Series 2(PRO)
* `s2b`: XBee Series 2B(PRO)
* `s2c`: XBee Series 2C(PRO)
* `s3` (default): XBee Series 3(PRO)

#### -s, --serial

#### -b, --baudrate

#### -p, --parity

#### -d, --data-bits

#### -o, --stop-bits


### Example

## xbcli devices remove
## xbcli devices list
