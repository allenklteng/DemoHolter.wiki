# VitalSignsBle class

Used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

## Interfaces

In DemoCardio project, it has one interface, called BleEvent, which has two functions to be implemented, onDisconnect() and onConnect().

**Example**

    private VitalSignsBle.BleEvent mBleEvent = new VitalSignsBle.BleEvent()
    {
      @Override
      public void onDisconnect()
      {
        Log.d(LOG_TAG, "onDisconnect()");
        stop();

        GlobalData.BleControl.disconnect();
      }

      @Override
      public void onConnect()
      {
        Log.d(LOG_TAG, "onConnect()");
      }
    };
