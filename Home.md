# Welcome to the DemoHolter wiki!

There are two major classes for the SDK, **VitalSignsBle** and **VitalSignsDsp**.

## [VitalSignsBle](https://github.com/allenklteng/DemoHolter/wiki/Class-:-VitalSignsBle)

It is used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

It takes over all the BLE connection related operation, and retrieves the data from BLE to **GlobalData.mBleIntDataQueue** for other process to read it.

## [VitalSignsDsp](https://github.com/allenklteng/DemoHolter/wiki/Class-:-VitalSignsDsp)

It is used to hook the DSP APIs in SDK.

It has two handlers to make the DSP work normally.

1. captureBleDataThreadHandler, where captureBleDataThreadRunnable is running on
2. waitDspExecuteCompleteHandler, where waitDspExecuteCompleteRunnable is running on

The data is read from **GlobalData.mBleIntDataQueue**, which is registered in **VitalSignsBle** to receive the data from BLE.

## [SDK Class : Dsp](https://github.com/allenklteng/DemoHolter/wiki/SDK-Class-:-Dsp)

It provides the ECG measurement in SDK.

In order to provide distinct ECG measurement, the basic user information has to be set into DSP via  SetLowPassFilter(), SetHighPassFilter(), SetNotch50HzFilter(), and SetNotch50HzFilter() APIs, and just call Start() to start the DSP.

When the measurement is done, just call Stop() to stop the DSP.

During the measurement, the measured ADC codes from BLE device is set into Execute(), and the DSP will do measurement immediately. The bio-signal information, such as limb leads and heart rate, can be read via series of APIs like GetLead1Y(), and GetHeartRateAvg().

It is suggested to start DSP before sending START command to BLE device, and stop DSP after sending STOP command to BLE device.