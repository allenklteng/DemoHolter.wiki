# SDK - Dsp Class

It provides the blood pressure calculation in SDK.

In order to provide accurate blood pressure calculation, the basic user information has to be set into DSP via **SetUserInfo()**, **SetMeasInfo()**, and **SetInitValue()** APIs, and just call **Start()** to start the DSP.

When the measurement is done, just call **Stop()** to stop the DSP.

During the measurement, the measured ADC codes from BLE device is set into **Execute()**, and the DSP will do calculation immediately. The bio-signal information, such as blood pressure and heart rate, can be read via series of APIs like **GetSbp()**, **GetDbp()**, and **GetHeartRate()** after executing **UpdateView()** with a specified time window. Or, you can just implement the **OnSendBPInfoEvent** interface to receive the bio-signal information every second.

It is suggested to start DSP before sending START command to BLE device, and stop DSP after sending STOP command to BLE device.
