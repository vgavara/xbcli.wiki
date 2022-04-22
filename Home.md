# xbcli overview
_xbcli_ is a command line tool for managing Digi Xbee 2.4Gh RF modules, specifically:
* Xbee Series [1(PRO)](https://hub.digi.com/support/products/digi-xbee/digi-xbee-s1/) supporting the 802.15.4 protocol.
* Xbee Series [2B(PRO)](https://hub.digi.com/support/products/digi-xbee/zigbee-modules-s2b/) supporting the ZigBee protocol.
* Xbee Series [2C(PRO)](https://hub.digi.com/support/products/digi-xbee/digi-xbee-s2c/) supporting both 802.15.4 and ZigBee protocols.
* Xbee Series [3(PRO)](https://hub.digi.com/support/products/digi-xbee/digi-xbee3/) supporting both 802.15.4 and ZigBee protocols.

_xbcli_ is based on the [XBee.NET](https://github.com/VGavara/xbee-dot-net) library, being compatible with all the .NET implementations compatible with .NET Standard 2.0 (.NET and .NET Core 2.0 to 6.0 and .NET Framework 4.6.1 on, among others).

# Features
_xbcli_ is a set of tools in the form of console program. These tools, or feature sets, are hierachically organized and available as program commands:
* _[xbcli modules](https://github.com/VGavara/xbcli/wiki/xbcli-modules)_ groups the commands for managing XBee module profiles. A module profile is a set of properties needed for interacting with the module, as the serial port that connects the _xbcli_ host with the device, the module hardware type, ...

The next diagram shows all the available commands:

![](https://cloud.smartdraw.com/cloudstorage/9BE6B8EFF0471E4F6B7D783A1FCA7EDB9E2/preview2.png)