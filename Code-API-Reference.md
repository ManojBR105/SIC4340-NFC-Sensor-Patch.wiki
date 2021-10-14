# SIC4340 Code API Reference

There are two classes **SIC4340Manager** and **SIC4340Config** that are used to interact with the SIC4340 through NFC.

# SIC4340Manager

This class deals with the interactions such as sending and receiving commands and data.

## Class Data Members
|Type|Name|Purpose|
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

