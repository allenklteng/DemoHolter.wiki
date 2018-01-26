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

### void onDisconnect()

This interface function is called when any disconnecting event is received from SDK, such as
* bleConnectionLost,
* bleGattState,
* bleTransmitTimeout, and
* bleAckError.

The detail information of above event will be discussed in the [Interface:BleCmdService.OnServiceListener](https://github.com/allenklteng/DemoHolter/wiki/Interface-:-BleCmdService.OnServiceListener) page.

### void onConnect()

This interface function is called when bleReadyToGetData event is received from SDK. The detail information about this event will be discussed in the [Interface:BleCmdService.OnServiceListener](https://github.com/allenklteng/DemoHolter/wiki/Interface-:-BleCmdService.OnServiceListener) page.

## Public Constructor

### VitalSignsBle(@NotNull Context context, @NotNull BleEvent event)

Create a VitalSignsBle that acts as a bridge between APP and SDK.

Be notice, the **GlobalData.mBleIntDataQueue** is used as an argument of **mBleService.Initialize**. It means that the **GlobalData.mBleIntDataQueue** is registered as a data queue to receiving the data received from BLE, and the DSP or other process can get the data from this queue. Remember, the **GlobalData.mBleIntDataQueue** is a BlockingQueue, which means once the data is "poll out", and it will not existed in the queue any more.

**Parameters**
* context

  The context in which the BLE module should run. 
  This value must never be _null_.

* event

  The callbacks of the VitalSignsBle, which contains the event of **onConnect()** and **onDisconnect()**. 
  This value must never be _null_.

**Example**

    private void initBle()
    {
      GlobalData.BleControl = new VitalSignsBle(MainActivity.this, mBleEvent);
    }
