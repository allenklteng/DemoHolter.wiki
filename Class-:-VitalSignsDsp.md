Used to hook the DSP APIs in SDK.

It has three handlers to make the DSP work normally.

1. **captureBleDataThreadHandler**, where **captureBleDataThreadRunnable** is running on
2. **waitDspExecuteCompleteHandler**, where **waitDspExecuteCompleteRunnable** is running on

### captureBleDataThreadRunnable

It is used to fetch ECG data from the BLE. 

It will dividing raw data and send raw data to DSP.

### waitDspExecuteCompleteRunnable

When the **Stop()** function is called, DSP will need some time to stop execute. This Runnable will keep running until DSP complete it's job.

## Public Constructor

### public VitalSignsDsp(Context context)

**Parameters**
* context

  The context in which the DSP module should run. 
  This value must never be _null_.

**Example**

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_main);

      mActivity = this;
      settingDefaultConfig();
      FabStart = (FloatingActionButton)findViewById(R.id.fab);
      FabStart.setOnClickListener(onClickListenerFab);
      chartBlock = (LinearLayout) findViewById(R.id.chart_block);
      chart1Layout = (FrameLayout) findViewById(R.id.chart1);
      chart2Layout = (FrameLayout) findViewById(R.id.chart2);
      chart3Layout = (FrameLayout) findViewById(R.id.chart3);
      heartRateText = (TextView) findViewById(R.id.heart_rate_value);
      chartLayoutArray = new FrameLayout[]{chart1Layout, chart2Layout, chart3Layout};
      chartData = new float[GlobalData.DEFAULT_CHART_COUNT][];
      xWindowRange = new float[GlobalData.DEFAULT_CHART_COUNT];
      getChartLayoutSize();
      chartTitle = getResources().getStringArray(R.array.chart_title_array);
      chartManagement = new ChartManagement(getApplicationContext(), getSupportFragmentManager(), 
                                  GlobalData.DEFAULT_CHART_COUNT * CHART_DATA_RANGE_COUNT);
      chartDefaultSetting();

      if(GlobalData.requestPermissionForAndroidM(this))
      {
        initBle();
        Log.d(LOG_TAG, "scanBle @ onCreate()");

        VSDsp = new VitalSignsDsp(MainActivity.this);
      }
    }

## Methods

### boolean Start(float highPassFilterCutOffFreq,float lowPassFilterCutOffFreq,boolean bNotch50Hz,boolean bNotch60Hz,int [] nGains,int [] nVrefs,String strMacAddr)

Start the DSP for measurement.

In this function, it will do following things.
1. Check the JNI is available. The JNI might be not available if the SDK authorization failed.
2. Clear data thread.
3. Start **captureBleDataThreadHandler**.
4. Send BLE STARTcommand to device.

**Parameters**
* highPassFilterCutOffFreq

  High pass filter's cut off frequency.

* lowPassFilterCutOffFreq

  Low pass filter's cut off frequency.

* bNotch50Hz

  boolean value for 50Hz notch filter.

* bNotch60Hz

  boolean value for 60Hz notch filter.

* nGains

  ECG data gains for DSP.

* nVrefs

  ECG data voltage reference for DSP.

* strMacAddr

  BLE address for DSP.

**Example**

    if(!VSDsp.Start(3f,100f,true,true,gainArray, vrefArray, GlobalData.BleControl.getAddress()))
    {
      Log.d(LOG_TAG, "VSDsp.Start() == false");

      GlobalData.showToast(mActivity, "Blood pressure measurement -> FAILED", Toast.LENGTH_SHORT);
      return ;
    }

### void Stop()

Stop the DSP measurement routine.

In this function, following things have been done,
1. Stop the **captureBleDataThreadHandler**, which is used to capture BLE data
2. Send BLE STOP command to device.
3. Stop the DSP operation

**Example**

    private void stopRecord()
    {
      /// [AT-PM] : No need to stop if not in recording ; 07/20/2017
      if(!GlobalData.Recording)
      {
        return;
      }
      /// [AT-PM] : Stop the measurement ; 10/24/2016
      if(VSDsp == null)
      {
        return;
      }
      VSDsp.Stop();

      GlobalData.Recording = false;

      if(drawChartThread != null) {
        drawChartThreadHandler.removeCallbacks(drawChartRunnable);
        drawChartThread.interrupt();
        drawChartThread.quit();
        drawChartThread = null;
        drawChartThreadHandler = null;
      }
      if(getHeartRateHandler != null) {
        getHeartRateHandler.removeCallbacksAndMessages(null);
      }

      chartManagement.stopToDrawChart(drawChartAccumulateTime);

      runOnUiThread(new Runnable()
      {
        @Override
        public void run()
        {
          FabStart.setImageDrawable(ContextCompat.getDrawable(getApplicationContext(), android.R.drawable.ic_media_play));
        }
      });
    }


### int PrepareJniData(float fStartTime,float fEndTime,Constant.LEAD_TYPE nChart1LeadType,Constant.LEAD_TYPE nChart2LeadType,Constant.LEAD_TYPE nChart3LeadType,Constant.LINE_TYPE nChart1LineType,Constant.LINE_TYPE nChart2LineType,Constant.LINE_TYPE nChart3LineType)

Prepare JNI data before drawing chart.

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

Return the total data count of the ECG waveform.

**Example**

    float startTimeInMilliSecond;
    drawChartAccumulateTime = (float)((System.nanoTime() - startRecordTime) / NANOSECOND_TO_MILLISECOND);
    if(drawChartAccumulateTime > VSDsp.GetAccumulateTimeInMilliSecond()){
      drawChartAccumulateTime = VSDsp.GetAccumulateTimeInMilliSecond();
    }
    /// Get data from queue
    if(drawChartAccumulateTime < xWindowRange[0] * MILLISECOND_TO_SECOND) {
      startTimeInMilliSecond = 0;
    }else{
      startTimeInMilliSecond = drawChartAccumulateTime - xWindowRange[0] * MILLISECOND_TO_SECOND;
    }

    VSDsp.PrepareJniData(startTimeInMilliSecond, drawChartAccumulateTime,
                           Constant.LEAD_TYPE.LEAD_1, Constant.LEAD_TYPE.LEAD_2, Constant.LEAD_TYPE.LEAD_3,
                           Constant.LINE_TYPE.FILTER, Constant.LINE_TYPE.FILTER, Constant.LINE_TYPE.FILTER);

### float [] GetDrawLead1()

Get data from DSP for drawing lead 1.

**Return Value**

Array of the ECG lead 1 waveform.

**Example**

    chartData[0] = VSDsp.GetDrawLead1();
    chartData[1] = VSDsp.GetDrawLead2();
    chartData[2] = VSDsp.GetDrawLead3();

### float [] GetDrawLead2()

Get data from DSP for drawing lead 2.

**Return Value**

Array of the ECG lead 2 waveform.

**Example**

    chartData[0] = VSDsp.GetDrawLead1();
    chartData[1] = VSDsp.GetDrawLead2();
    chartData[2] = VSDsp.GetDrawLead3();

### float [] GetDrawLead3()

Get data from DSP for drawing lead 3.

**Return Value**

Array of the ECG lead 3 waveform.

**Example**

    chartData[0] = VSDsp.GetDrawLead1();
    chartData[1] = VSDsp.GetDrawLead2();
    chartData[2] = VSDsp.GetDrawLead3();

### float GetHeartRateAvg()

Get heart rate's average data from DSP.

**Return Value**

Return heart rate average value.

**Example**

    int nHeartRate;

    nHeartRate      = (int)VSDsp.GetHeartRateAvg();
    if (nHeartRate <= 0) {
      heartRateText.setText("0");
    }
    else {
      heartRateText.setText(String.valueOf(nHeartRate));
    }

### int GetOutputRate()

Get sample rate from DSP for drawing chart.

**Return Value**

Return sample rate value.

**Example**

    /// Start draw chart
    chartManagement.startToDrawChart(VSDsp.GetOutputRate());

### float GetAccumulateTimeInMilliSecond()

Get DSP's accumulate time for drawing chart, unit in ms.

**Return Value**

Return DSP's accumulate time.

**Example**

    float startTimeInMilliSecond;
    drawChartAccumulateTime = (float)((System.nanoTime() - startRecordTime) / NANOSECOND_TO_MILLISECOND);
    if(drawChartAccumulateTime > VSDsp.GetAccumulateTimeInMilliSecond()){
      drawChartAccumulateTime = VSDsp.GetAccumulateTimeInMilliSecond();
    }
    /// Get data from queue
    if(drawChartAccumulateTime < xWindowRange[0] * MILLISECOND_TO_SECOND) {
      startTimeInMilliSecond = 0;
    }else{
      startTimeInMilliSecond = drawChartAccumulateTime - xWindowRange[0] * MILLISECOND_TO_SECOND;
    }

    VSDsp.PrepareJniData(startTimeInMilliSecond, drawChartAccumulateTime,
                           Constant.LEAD_TYPE.LEAD_1, Constant.LEAD_TYPE.LEAD_2, Constant.LEAD_TYPE.LEAD_3,
                           Constant.LINE_TYPE.FILTER, Constant.LINE_TYPE.FILTER, Constant.LINE_TYPE.FILTER);

