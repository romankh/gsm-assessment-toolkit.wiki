# Overview
GAT provides a set of system commands that are part of the framework itself. Those commands are documented in the next section. For the sake of extensibility, GAT's architecture is plugin-based, most functionality is implemented in plugins. Those plugins are located in the `plugin` - package of GAT. GAT also looks at `~/.gat/plugins` for custom plugins that are not distributed together with the source code.

## Help

For every command, you can use the help-option to print the command-specific help. 
The following example shows the output for the config command.

```
gat > config -h
usage: config [-h] {save,set,show} ...

Manage configuration.

positional arguments:
  {save,set,show}  commands
    save           Saves the current state of config to user's config file.
    set            Set the value of a config option.
    show           Show current configuration.

optional arguments:
  -h, --help       show this help message and exit
```
## Autocomplete

GAT has an autocomplete feature capable of completing commands and arguments. The completion is triggered with the TAB key.

# System commands of the framework

## help
The command help outputs a list of all available commands:

```
gat > help
The following list gives an overview of the available commands.
For a command specific help type '<command> -h'.

System:
clear: Clear the screen.
config: Manage configuration.
help: Prints an overview of the available commands.
quit: Quit the framework.
session: Manage sessions.

Plugin:
a51_kraken: Reconstruct A51 session key from captured messages using Kraken TMTO.
analyze: Analyze Immediate Assignments and Cipher Mode Commands in a capture.
bursts: Provides functionality for filtering burst files.
capture_rtlsdr: Capture and save GSM transmissions using a RTL-SDR device.
channelinfo: Prints frequency information for an ARFCN.
decode: Decodes GSM messages.
frequencyinfo: Prints information for a frequency.
hlr: Lookup a phone number in HLR using hlr-lookup.com.
scan_rtlsdr: Scan a GSM band using a RTL-SDR device.
sms: Send different types of SMS using GAT-App.
tmsi_capture: TMSI capturing.
tmsi_correlation: Perform TMSI-MSISDN correlation.
wireshark: Launch wireshark and start sniffing.
```

## config
GAT provides a centralized configuration file where settings for plugins, tools and GAT itself are stored. By default this file is located at `~/.gat/gat.conf`. While the file can be edited directly, GAT provides the config commands for managing the configuration.

### config show
Prints the actual configuration settings:
```
gat > config show
[gat]
  historyfile = ~/.gat/history
  filestore = ~/.gat/files
  usersessions = ~/.gat/sessions
  userplugins = ~/.gat/plugins
  ui_class = ui.console.ConsoleUI
  show_intro = False
[gr-gsm]
  apps_path = /usr/local/bin/
[gat-app]
  host = 192.168.100.57
  port = 8008
[hlrlookups.com]
  user = username
  password = password
[uhd]
  sample_rate = 2000000
  host = 192.168.100.51
[rtl_sdr]
  sample_rate = 2000000
  gain = 32
  ppm = -45
```

### config set
Set a value for a section and an option in the config. This settings are not persisted and valid in the actual session only, until you use `config save` to persist the current settings to your config file.

The following example sets the value for option _password_ in section _hlrlookups.com_:
```
config set hlrlookups.com password 1234
```

### config save
Saves the current config settings to the configuration file located at `~/.gat/gat.conf`

## session
The session commands are currently not implemented. Its intended to provide a session management, which allows grouping and managing different assessment sessions.

## clear
Simply clears the screen. You can also use the shortcut <Ctrl> + L

## quit
Quit and exit GAT. 

