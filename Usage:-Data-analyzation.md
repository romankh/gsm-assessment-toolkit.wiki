# Analyzing captured data

Beside the capability to analyze captured GSM messages in Wireshark using GSMTAP, GAT provides the command `analyze`. 
It currently provides three sub commands `cipher`, `immediate` and `tmsi`, which analyze the specified burst file with respect to either Cipher Mode Commands, Immediate Assignments or TMSIs on the given timeslot of a control channel.

## cipher

The command can be configured using the following parameters:

* `-t`: The timeslot to analyze.
* `--bursts`: The burst file holding the captured data.
* `-m`: The mode / configuration of the timeslot. Either BCCH_SDCCH4 for combined or SDCCH8 for non-combined channels.

## immediate

The command can be configured using the following parameters:

* `-t`: The timeslot to analyze.
* `--bursts`: The burst file holding the captured data.
* `-m`: The mode / configuration of the timeslot. Either BCCH_SDCCH4 for combined or SDCCH8 for non-combined channels.
* `--gprs-assignments`: Whether to show GPRS related Immediate Assignments or not. In most cases this can be left to `false` 

## tmsi

The command can be configured using the following parameters:

* `-t`: The timeslot to analyze.
* `--bursts`: The burst file holding the captured data.
* `-m`: The mode / configuration of the timeslot. Either BCCH_SDCCH4 for combined or SDCCH8 for non-combined channels.
* `-o`: An output file to which the extracted TMSIs are written.
* `-v`: Verbose mode. If set, all captured TMSIs are written to console. Be aware that a capture file can contain thousands of TMSIs.

The output file resulting from execution contains the TMSI (in some cases the IMSI if it was used in the paging request) and the number of paging requests in which the TMSI was used, separated by a colon.
