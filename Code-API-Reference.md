# SIC4340 Code API Reference

There are two classes **SIC4340Manager** and **SIC4340Config** that are used to interact with the SIC4340 through NFC.

# SIC4340Manager

This class deals with the interactions such as sending and receiving commands and data.

## Data Members
|Type|Name|Description|
|----|----|--------|
|int|offsetError|used to store ADC offset error| 
|double|gainError|used to store ADC gain error|
|bool|toggle|flag used to start/stop reading from ADC|
|SIC4340Config|myConfig|used to store ADC configuration set by user|
|double|samplingTime|used to store ADC sampling time in seconds for UI and calculation|
|int|sensCurrent|used to store bias current value in uA for calculation|
|double|bufferSize|used to store buffer(x-axis) size of the graph|
|Function|updateGraph|used to store a function that receives the latest ADC value as argument and updates the graph|
|Function|updateState|used to store a function to update the state of the widget that contains this class instance|
|bool|scanned|flag used to check if a NFC tag is scanned or not for updating UI|
|bool|configured|flag used to check if ADC configuration is sent to SIC4340|

## Member Functions
|Return Type|Name|Arguments|Desciption|
|-----------|----|---------|----------|
|Future<void>|scan|none|Call this function to poll a NFC tag. To communicate with an NFC tag it needs to be polled first|
|Future<void>|getError|none|This function reads the gain and offset error of ADC from EEPROM of SIC4340 and stores it for further calculation|
|Future<void>|readADC|none|It keeps sending read ADC command to the SIC4340 and updates the received value by calling updateGraph function until toggle is true|
|Future<void>|setConfig|SIC4340Config config|This function takes a SIC4340Config type argument and sends the commands to SIC4340 according to the configuration|
|void|setParameters|String time, int current|This function takes in two arguments time in string format and current in int format which are updated after sending a new configuration to SIC4340. It updates the samplingTime and sensCurrent from the received arguments.| 
|void|show|var err|This function takes in an error or any error message as an argument and shows it to the user as a toast|




