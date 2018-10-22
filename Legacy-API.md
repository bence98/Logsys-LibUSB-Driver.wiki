# Legacy driver API
This document summarizes the API of the `legacy` driver
## `logsys-common.h`
### TO_WORD
This macro creates a 16-bit word from the high and low bytes. This is because LibUSB does the host-endian -> little endian (USB endian) conversion of outgoing traffic for us, but not the other way around.
### LogsysStatus
This struct holds the response of `logsys_tx_get_status()`. See also: `logsys-status.h`
### LogsysClkStatus
This struct holds the response of `logsys_tx_clk_status()`. See also: `logsys-status.h`
### LogsysPwrLimit
This enumeration represents the over-current detector's mode on the VCC pin
### LogsysFunction
The response of `logsys_tx_get_active_func()`.
`JTAG_RW`: JTAG Write & Echo mode: data from the FPGA board's TAP controller is sent back via USB
`JTAG_CHK`: JTAG Write & Compare mode: the computer sends the expected response to the dev cable, and the cable responds whether it matched or not. See `logsys_jtag_check_error()`

## `logsys-usb.h`
### logsys_hotplug_enable()
`evt_type`: the type of event to listen for (connect, disconnect etc.)
`callback`: a function pointer
`hndl`: a handle. Make sure you pass it to `libusb_hotplug_deregister_callback()` on exit!
You will need to call `libusb_handle_events_completed()` in the main thread
### logsys_clk_start
### logsys_clk_stop
Starts/stops the clock connected to the FPGA's CLK input.
### logsys_tx_set_reset
### logsys_tx_get_reset
Sets/gets the RST pin's value
