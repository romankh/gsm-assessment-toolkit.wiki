# Scanning

The command `scan_rtlsdr` allows scanning for base stations using a RTL-SDR compatible hardware. It is planned to add support for UHD-devices in the near future, which will result in a re-design of the scan-command.

## config 
The configuration for the RTL-SDR device is taken per default from section `rtl_sdr` per default. See the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command on how to set configure those values. You can override the values by providing the parameters `-p` (ppm), `-s` (sample rate) and `-g` (gain).

## performing scans

The following example shows how to scan the P-GSM band for base stations:

```
gat > scan_rtlsdr -b P-GSM --speed 2
ARFCN:   70, Freq:  949.0M, CID: 12345, LAC: 12121, MCC: 123, MNC:   1, Pwr: -38
```
The parameter `--speed` determines how long the scanner listens for system information. When reception is bad, slower scans may result in more detailed system information.

If you scan bands with a bigger range like for example DCS1800, you will be asked to raise the kernel parameter shmmni to at least 32000:

`sudo sysctl kernel.shmmni=32000`