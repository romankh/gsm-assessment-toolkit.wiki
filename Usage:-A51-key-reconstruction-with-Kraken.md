# Reconstruction of A5/1 session keys

The command `a51_kraken` provides capability of fully-automated recovery of A5/1 session keys using Kraken and its rainbow tables. It analyzes the provided capture, guesses a combination of encrypted and plain messages, xor's the bursts and feeds it to Kraken.

## prerequisites
1. A running Kraken with its network interface started
2. The program `find_kc` of Kraken must be available on the path of the computer running gat

## config

The `a51_kraken` command needs to entries in section `kraken` of the config:
* host: the IP address or hostname on which Kraken is listening
* port: the port on which Kraken is listening
See the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command on how to set configure those values.