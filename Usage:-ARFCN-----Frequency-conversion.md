# Conversion between ARFCN and frequencies

Converting an ARFCN to the corresponding frequency and vice versa is a common task. GAT provides two commands for this.

## channelinfo

This command outputs the downlink and uplink frequency for a given ARFCN. If no ARFCN is specified, it outputs the available frequency range for the specified GSM band.

Parameters:

* `-b`: The GSM band of the provided ARFCN


## frequencyinfo

This command outputs the ARFCN for a given downlink frequency.

Parameters:

* `-b`: The GSM band of the provided frequency

## Examples

```
gat > channelinfo -b P-GSM
ARFCN 1-124 (P-GSM): Downlink: 935.2-959.8 MHz, Uplink: 890.2-914.8 MHz

gat > channelinfo -b P-GSM 23
ARFCN 23 (P-GSM): Downlink: 939.6 MHz, Uplink: 894.6 MHz

gat > frequencyinfo -b P-GSM 935.8
Freq 935.8 MHz (Downlink) is ARFCN 4 in band P-GSM
```




