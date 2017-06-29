# HLR lookup

The command `hlr` provides the capability of HLR lookups by using the API of a provider. Currently only hlrlookup.com is supported, but the support can be extended easily if necessary. 

## config 
To use this functionality you will need valid credentials for hlrlookup.com, i.e. username and password. You need to set these values using the [config](https://github.com/romankh/gsm-assessment-toolkit/wiki/Usage:-General#config) command.

## hlr balance
Subcommand `hlr balance` allows querying your actual balance at the provider:

```
gat > hlr balance
Current balance is: EUR 0.65
```


## hlr lookup
Subcommand `hlr lookup` performs a lookup at the provider. The following example shows how the result looks like. Please note that some provider may return dummy data, i.e. not the correct IMSI.

```
gat > hlr lookup +41123456789012
HLR lookup result for +41123456789012 (ID: eb75cfc29643):

Valid: Yes
Status: SUBSCRIBERSTATUS_CONNECTED
MCC / MNC: 132 02
IMSI: 1230251333
Network (Country): Nice Provider (Utopia)
Serving MSC / HLR: 411230 / 4112300765412
Is roaming: No
```



