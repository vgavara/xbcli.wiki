# Overview
_xbcli devices_ is a command set for managing XBee device profiles.

A device profile is a set of properties that describe the device and define how to access it. Some of these properties are:

* The device hardware type.
* The device data protocol.
* The serial port that connects the _xbcli_ host and the XBee device and its features (baudrate, parity and stop bits).


# xbcli devices commands

## xbcli devices add
Adds a device profile.

The profile is stored in a file called `xbcli-profiles` in the local directory or in the directory set by the env. var `$XBCLI_PROFILES_DIR` if defined.

### Usage
```
xbcli devices add (-i |--id=)PROFILE_ID
	(-s |--serial-port=)SERIAL_PORT
	[(-d |--description=)PROFILE_DESCRIPTION]
	[(-h |--hardware=)HARDWARE_TYPE]
	[(-p |--protocol=)PROTOCOL]
	[(-b |--baudrate=)BAUD_RATE] [(-a |--parity=)PARITY] [(-o |--stop-bits)=STOP_BITS]
```

### Command arguments
#### -i, --id
Unique profile id. Required.

#### -s, --serial
Serial port identifier that connects the _xcli_ host with the XBee device. Required.

#### -d, --description
Profile verbose description. Optional.

#### -h, --hardware
Device hardware type, being `HARDWARE_TYPE` one of these values:

* `x1`: XBee Series 1(PRO)
* `x2`: XBee Series 2(PRO)
* `x2b`: XBee Series 2B(PRO)
* `x2c`: XBee Series 2C(PRO)
* `x3`: XBee Series 3(PRO)

Optional, default value `x3`.

#### -p, --protocol
Data protocol supported by the device, being `PROTOCOL` one of these values:

* `dot4`: Device supports 802.15.4 protocol (not available for Series 2/2B and their PRO variants)
* `zigbee`: Device supports Zigbee protocol (not available for Series 1 and its PRO variant)

Optional, default value `zigbee` (`dot4` if `HARDWARE_TYPE`=`x1`).

#### -b, --baudrate
XBee device serial port baudrate, being `BAUD_RATE` one of these values:

* `1200`
* `2400`
* `4800`
* `9600`
* `19200`
* `38400`
* `57600`
* `115200`
* `230400` (available on Series 2C and 3 and their PRO variants)
* `460800` (available on Series 2C Zigbee and Series 3 and their PRO variant)
* `921600` (available on Series 2C Zigbee and Series 3 and their PRO variant)

Optional, default value `9600`.

#### -a, --parity
XBee device serial port baudrate, being `PARITY` one of these values:

* `none`: No parity
* `even`: Even parity
* `odd`: Odd parity
* `mark`: Mark parity (not available on Series 3 and its PRO variant)

Optional, default value `n`.

#### -o, --stop-bits
XBee device serial port baudrate, being `STOP_BITS` one of these values:

* `1`: 1 stop bit
* `2`: 2 stop bits

Optional, default value `1`. Not available on Series 1 and 2C 802.15.4 (and their PRO variants).

### Examples

The next command creates a profile identified as `xbee3ZB` for a XBee Seroes 3 ZigBee device connected to the serial port `/dev/ttyS0` with a speed of 9600 bauds, 8 data bits, 1 stop bit and no parity. Note that most of the above options are set by the default values of the missing arguments, as hardware type, data protocol, baud rate, stop bits and parity.

```bash
xbcli devices add -i xbee3ZB -s /dev/ttyS0
```

The next command creates a profile identified as `xbee1` for a XBee Series 1 device connected to the serial port `COM1` with a speed of 115200 bauds, 8 data bits, 1 stop bit and no parity. Note that long parameter names are used in this example.

```bash
xbcli devices add --id=xbee1 --description="My beloved old legacy module" --serial-port=COM1 --hardware=x1 --baudrate=115200
```

## xbcli devices remove
Removes an existing device profile.

The profile must be stored in a file called `xbcli-profiles` in the local directory or in the directory set by the env. var `$XBCLI_PROFILES_DIR` if defined.


### Usage
```
xbcli devices remove (-i |--id=)PROFILE_ID
```

### Command arguments
#### -i, --id
Unique profile id. Required.

### Example

The next command removes the profile identified as `xbee3ZB`.

```bash
xbcli devices remove -i xbee3ZB
```

## xbcli devices list
Prints in the standard output a list of the existing device profiles stored in a file called `xbcli-profiles` in the local directory or in the directory set by the env. var `$XBCLI_PROFILES_DIR` if defined.


### Usage
```
xbcli devices list [(-f |--format=)LIST_FORMAT]
```

### Command arguments
#### -f, --format
Format used for printing the list, being `LIST_FORMAT` one of these values:
* `human`: List printed in human-readable format
* `json`: List printed in JSON format

Optional, default value `human`.

### Example

The next command lists the existing profiles in JSON format:

```bash
xbcli devices list --format=json
```