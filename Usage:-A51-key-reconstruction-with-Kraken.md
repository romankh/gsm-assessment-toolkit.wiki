# Reconstruction of A5/1 session keys

The command `a51_kraken` provides capability of fully-automated recovery of A5/1 session keys using Kraken and its rainbow tables. It analyzes the provided capture, guesses a combination of ciphered and plaintext messages, xor's the bursts and feeds it to Kraken.

## Prerequisites
1. A running Kraken with its network interface started
2. The program `find_kc` of Kraken must be available on the path of the computer running gat
3. The program `gsmframecoder` must be available on the path of the computer running gat

## Config

The `a51_kraken` command needs to entries in section `kraken` of the config:
* host: the IP address or hostname on which Kraken is listening
* port: the port on which Kraken is listening
See the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command on how to set configure those values.

## Usage

**Input file**: you can either provide a burst file as input using the `--bursts` parameter, or a cfile formatted file using the `--cfile` parameter. If you use the `--cfile` parameter, you will also have to provide ARFCN or frequency, correction ppm, sample rate and gain. See `a51_kraken -h` for more details.

**Transmission**: You need to specify the transmission for which the key should be recovered. This is done by providing either the frame number of an Immediate Assignment with the `--frame-ia` parameter, or the frame number of a Cipher Mode Command with the `--frame-cmc` parameter. You can use the [analyze](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-Data-analyzation) command to retrieve this information.

**Timeslot**: Using the `-t` parameter you need to specify the timeslot on which the provided Immediate Assignment or Cipher Mode Command can be found.

**Recovery mode**: There are two approaches for getting a pair of ciphered and plaintext messages, one using messages on SDCCH, and one using messages on SACCH. By using the parameter `-m` with arguments `SDCCH`, `SACCH` or  `SDCCH/SACCH` you can control the channel.


