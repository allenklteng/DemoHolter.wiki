# BleCmdService.OnErrorListener

This callback contains all errors from BLE module in SDK.

## Methods

### void bleConnectionLost(String errorMsg)

It is received if BLE connection is lost unexpectedly.

**Parameters**
* errorMsg

  Error message causes the bleConnectionLost event.

### void bleGattState()

It is received if BLE connection is disconnected from GATT server.

### void bleTransmitTimeout()

It is received if there is no data received in 2 seconds during the measurement.

### void bleAckError(String errorMsg)

It is received if unexpected value is returned from the remote device.
