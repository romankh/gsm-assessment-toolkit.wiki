# Capturing transmissions

The command `capture_rtlsdr` enables capturing transmissions using a RTL-SDR compatible hardware. It is planned to add support for UHD-devices in the near future, which will result in a re-design of the capture-command.

## config

The configuration for the RTL-SDR device is taken per default from section `rtl_sdr` per default. See the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command on how to set configure those values. You can override the values by providing the parameters `-p` (ppm), `-s` (sample rate) and `-g` (gain).

## capturing parameters

The capture can be configured using the following parameters:

* `-b`: set the GSM band to use, e.g. P-GSM for the 900MHz range
* `-a`: the channel / ARFCN of the base station. Alternatively you can set the frequency param
* `-f`: the frequency of the base station. Alternatively you can set the ARFCN param.
* `--length`: Limit the capture to the specified length in seconds. By default, there is no limit.
* `--gsmtap`: this parameter sends captured and decoded GSM messages to GSMTap, which can be inspected using Wireshark. Use command `wireshark` to start Wireshark with pre-configured filter settings.
* `--print-bursts`: Prints the processed bursts in the console.

For persisting the captured data, you have two options, which both take a destination file as argument:
* `--cfile`: Raw signal data, not decoded.
* `--bursts`: GSM bursts. This is the preferrable option, where the signal data is pre-processed into GSM bursts.

You can use both options together.

## Example

`gat > capture_rtlsdr -b P-GSM -a 23 --bursts /tmp/23.bursts --length 120 --print-bursts --gsmtap`
