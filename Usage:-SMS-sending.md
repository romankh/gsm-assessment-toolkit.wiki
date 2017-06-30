# Sending SMS messages

Command `sms` allows sending SMS messages via [GAT-App](https://github.com/romankh/gat-app), which is an Android app that was implemented in first place to provide this capability to GAT.

## config
GAT-App provides a network interface, therefore the phone on which the application is running must be reachable at a given IP address and port. The IP address depends on the network, while the port can be set in GAT-App when starting the server mode. 

Both the IP address and the port must be set in the config using the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command:

```
gat > config set gat-app host 192.168.1.234                                                                                                         
gat > config set gat-app port 8008                                                                                                                  
gat > config save
```

## Sending

``` 
gat > sms -t SMS -c "Hello world!" 00381234512345678
```
Parameter `-c` is a text. This is optional for some types messages, e.g. for Type 0 aka Silent SMS
Parameter `-t` is the type of SMS, where you have following options:

* SMS: a regular SMS message
* SMS_Report: a regular SMS message, but with delivery report
* CLASS0: displayed on the Screen immediately, known as Flash SMS
* CLASS0_Report: same as CLASS0, but with delivery report
* TYPE0: a message that will not be indicated to the recipient, also known as Silent SMS
* TYPE0_Report: same as TYPE0, but with delivery report
* MWIA: Message Waiting Indicator Activation, let the recipients phone show an indicator that there is a message waiting
* MWID: Message Waiting Indicator Deactivation, removes the MWI, if any 
* MWID_Report: same as MWID, but with delivery report

Parameter `-w`: how long to wait for response, i.e. the delivery report
