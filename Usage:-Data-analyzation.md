# Analyzing captured data

Beside the capability to analyze captured GSM messages in Wireshark using GSMTAP, GAT provides the command `analyze`. This command analyzes and lists the Immediate Assignments and Cipher Mode Commands on the specified timeslot of a control channel.

## Usage

The command can be configured using the following parameters:

* `-t`: The timeslot to analyze.
* `--bursts`: The burst file holding the captured data.
* `-m`: The mode / configuration of the timeslot. Either BCCH_SDCCH4 for combined or SDCCH8 for non-combined channels.
* `--gprs-assignments`: Whether to show GPRS Immediate Assignments or not.

## Example
```
gat > analyze -t 0 -m BCCH_SDCCH4 --bursts /tmp/test.bursts
IAs:
FNR  TYPE  TIMESLOT  SUBCHANNEL HOPPING
862212 SDCCH/8 1 1 N

gat > analyze -t 1 -m SDCCH8 --bursts /tmp/test.bursts
CMCs:
Framenumber: 862312   A5/1
```