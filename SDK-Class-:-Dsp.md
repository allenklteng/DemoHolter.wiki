# SDK - Dsp Class

It provides the ECG measurement in SDK.

In order to provide distinct ECG measurement, the basic user information has to be set into DSP via **SetLowPassFilter()**, **SetHighPassFilter()**, **SetNotch50HzFilter()**, and **SetNotch50HzFilter()** APIs, and just call Start() to start the DSP.

When the measurement is done, just call **Stop()** to stop the DSP.

During the measurement, the measured ADC codes from BLE device is set into Execute(), and the DSP will do measurement immediately. The bio-signal information, such as limb leads and heart rate, can be read via series of APIs like **GetLead1Y()**, and **GetHeartRateAvg()**.

It is suggested to start DSP before sending START command to BLE device, and stop DSP after sending STOP command to BLE device.

## Public Constructor

### public Dsp(Activity activity, String strDeveloper)

Create a Dsp object for bio-signal information calculation.

**Parameters**
* activity

  The activity in which the DSP module should run. 
  This value must never be _null_.

* strDeveloper

  The develop key from the [VitalSigns Developer](http://www.vsigntek.com/developer/) website.

**Example**

    DSP = new Dsp((Activity)context, context.getString(R.string.package_identity));

## Methods

### int Execute(float fRawLead1, float fRawLead2)

Execute the DSP to calculate bio-signal.

**Parameters**
* fRawLead1

  Lead 1 raw code array

* fRawLead2

  Lead 2 raw code array

**Return Value**
The return value is DSP's accumulate time .

**Example**

    int size = bleIntDataQueue.size();
    if (size >= iDevPttCH) {
      size = size - (size % iDevPttCH);
      while (iDataIdx < size) {
        for (int iChannelIdx = 0; iChannelIdx < iDevPttCH; iChannelIdx++) {
          tempData = bleIntDataQueue.poll();
          rawDataArrayList.get(iChannelIdx).add(tempData);
          /// [AT-PM] : Prepare raw code for DSP ; 09/29/2016
          if (iChannelIdx == 0) {
            fRawLead1 = (float) tempData;
          }
          if (iChannelIdx == 1) {
            fRawLead2 = (float) tempData;
          }
        }

        /// [AT-PM] : Execute DSP ; 09/29/2016
        dspEndTimeMSec = DSP.Execute(fRawLead1, fRawLead2) * 1000;
        iDataIdx = iDataIdx + iDevPttCH;
      }
    }

### float GetHeartRateAvg()

Get heart rate's average data unit in bpm.

**Return Value**

Return heart rate average value.

**Example**

    public float GetHeartRateAvg(){
      return DSP.GetHeartRateAvg();
    }

### float GetLead1Y(int nIdx) 

Get lead 1's ECG data.

**Parameters**
* nIdx

  The index number of the lead 1.

**Return Value**

Return lead 1's ECG data.

**Example**

    float [] floats = new float[dspDataOutDataCnt];
    int nIdx;

    if(dspDataOutDataCnt == 0)
    {
      return (null);
    }

    nIdx = 0;
    while(nIdx < floats.length)
    {
      floats[nIdx] = DSP.GetLead1Y(nIdx);
      nIdx ++;
    }

### float GetLead2Y(int nIdx) 

Get lead 2's ECG data.

**Parameters**
* nIdx

  The index number of the lead 2.

**Return Value**

Return lead 2's ECG data.

**Example**

    float [] floats = new float[dspDataOutDataCnt];
    int nIdx;

    if(dspDataOutDataCnt == 0)
    {
      return (null);
    }

    nIdx = 0;
    while(nIdx < floats.length)
    {
      floats[nIdx] = DSP.GetLead2Y(nIdx);
      nIdx ++;
    }

### float GetLead3Y(int nIdx) 

Get lead 3's ECG data.

**Parameters**
* nIdx

  The index number of the lead 3.

**Return Value**

Return lead 3's ECG data.

**Example**

    float [] floats = new float[dspDataOutDataCnt];
    int nIdx;

    if(dspDataOutDataCnt == 0)
    {
      return (null);
    }

    nIdx = 0;
    while(nIdx < floats.length)
    {
      floats[nIdx] = DSP.GetLead3Y(nIdx);
      nIdx ++;
    }

### float GetOutputRate()

Get sample rate value.

**Return Value**

Return sample rate value.

**Example**

    public int GetOutputRate(){
      return DSP.GetOutputRate();
    }

### boolean IsJniAvailable()

Check the DSP is initialized successfully or not. 
Generally speaking, the major reason of DSP initialization fail might be your developer key is not valid.

**Return Value**
"true" if DSP is initialized successfully, or "false".

**Example**


    /// [AT-PM] : Check DSP is available ; 10/25/2016
    if(!DSP.IsJniAvailable())
    {
      Log.d(LOG_TAG, "DSP.IsJniAvailable() == false");
      return (false);
    }

### public int ReadData(float fStartTime, float fEndTime, LEAD_TYPE nChart1LeadType, LEAD_TYPE nChart2LeadType, LEAD_TYPE nChart3LeadType, LINE_TYPE nChart1LineType, LINE_TYPE nChart2LineType, LINE_TYPE nChart3LineType)

Read lead type and line type before starting get data.

**Parameters**
* fStartTime

  Start time of the window, unit in ms.

* fEndTime

  End time of the window, unit in ms.

* nChart1LeadType

  Chart 1 lead type, normally input Constant.LEAD_TYPE.LEAD_1.

* nChart2LeadType

  Chart 2 lead type, normally input Constant.LEAD_TYPE.LEAD_2.

* nChart3LeadType

  Chart 3 lead type, normally input Constant.LEAD_TYPE.LEAD_3.

* nChart1LineType

  Chart 1 line type, can choose Constant.LINE_TYPE.RAW or Constant.LINE_TYPE.FILTER.

* nChart2LineType

  Chart 2 line type, can choose Constant.LINE_TYPE.RAW or Constant.LINE_TYPE.FILTER.

* nChart3LineType

  Chart 3 line type, can choose Constant.LINE_TYPE.RAW or Constant.LINE_TYPE.FILTER.

**Return Value**

Return the total data count.

**Example**

    dspDataOutDataCnt = DSP.ReadData(fStartTime,
                                     fEndTime,
                                     nChart1LeadType,
                                     nChart2LeadType,
                                     nChart3LeadType,
                                     nChart1LineType,
                                     nChart2LineType,
                                     nChart3LineType);

### void SetHighPassFilter(boolean bEnable, float fFreqCutoff)

Set high pass filter's information.

**Parameters**
* bEnable

  "true" to operate high pass filter, or "false".

* fFreqCutoff

  High pass filter's cut off frequency.

**Example**

    if(highPassFilterCutOffFreq != 0) {
      DSP.SetHighPassFilter(true, highPassFilterCutOffFreq);
    } else{
      DSP.SetHighPassFilter(false, highPassFilterCutOffFreq);
    }

### void SetLowPassFilter(boolean bEnable, float fFreqCutoff)

Set low pass filter's information.

**Parameters**
* bEnable

  "true" to operate low pass filter, or "false".

* fFreqCutoff

  Low pass filter's cut off frequency.

**Example**

    if(lowPassFilterCutOffFreq != 0) {
      DSP.SetLowPassFilter(true, lowPassFilterCutOffFreq);
    } else{
      DSP.SetLowPassFilter(false, lowPassFilterCutOffFreq);
    }

### void SetNotch50HzFilter(boolean bEnable)

Set 50Hz notch filter's information.

**Parameters**
* bEnable

  "true" to operate 50Hz notch filter, or "false".

**Example**

    DSP.SetNotch50HzFilter(bNotch50Hz);

### void SetNotch60HzFilter(boolean bEnable)

Set 60Hz notch filter's information.

**Parameters**
* bEnable

  "true" to operate 60Hz notch filter, or "false".

**Example**

    DSP.SetNotch60HzFilter(bNotch60Hz);

### void Start(int nSampleRate, short sResolution, int[] gains, int[] vrefs, String macAddress)

Start the DSP for ECG measurement.

**Parameters**
* nSampleRate

  Sample rate of the device. Unit in Hz.

* sResolution

  BLE resolution.

* gains

  ECG data gains for DSP.

* vrefs

  ECG data voltage reference for DSP.

* macAddress

  BLE address for DSP.

**Example**

    DSP.Start(iSamplePerSec, sResolution, nGains, nVrefs, strMacAddr);

### void Stop()

Stop the DSP operation.

**Example**

    /// [AT-PM] : Stop DSP ; 10/25/2016
    DSP.Stop();
