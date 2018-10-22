# Welcome to the Logsys-LibUSB-Driver wiki!
This project aims to create a Linux/cross-platform driver to the [LOGSYS](http://logsys.mit.bme.hu/) development cable.
## Legacy driver
This is a full driver implementation. You can find it on the `legacy` branch.
### Features
* Reading device status
* Setting VCC, RESET, CLK pins
* Hotplugging event registration
### Issues:
* No JTAG configuration support
* No SPI/USART/I2C support
### API
On this [Wiki](https://github.com/bence98/Logsys-LibUSB-Driver/wiki/Legacy-API), or just read the tests' source code and the comments in the headers

## Simple driver
This will be a mere wrapper of LibUSB functionality, to be used by LogsysGUI.
Once started, this will be on `master` (but for now, `master` is also on `legacy`).