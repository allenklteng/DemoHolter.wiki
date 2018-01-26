# VitalSignsBle class

Used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

## Interfaces

In DemoCardio project, it has one interface, called BleEvent, which has two functions to be implemented, onDisconnect() and onConnect().