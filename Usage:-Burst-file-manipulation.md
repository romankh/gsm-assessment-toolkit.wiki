# Burst file manipulation

Bursts files often contains bursts other than those you are interested in. This results in longer processing time and often produces useless information that reduces clarity. The command `bursts` is intended to provide functionality editing / manipulating captured burst files to reduce this effects. Currently only filtering is implemented, in the future other features like conversion of cfiles will be implemented.

## filtering 
The subcommand `filter` allows filtering unwanted bursts. The result is a new file without the filtered bursts. Following parameters are supported:

* `-a`: Allow only bursts with a frame number equal or higher than the provided number to pass
* `-b`: Allow only bursts with a frame number equal or smaller than the provided number to pass
* `-t`: Allow only bursts on a specific time slot
* `-s`: Allow only bursts on a specific sub slot. 
* `-d`: Filter dummy bursts out. 

The following example takes the bursts from file `12345.bursts`, and only allows framenumbers greater or equal 1531212 on timeslot 2, and removes the empty dummy bursts. The result is saved into the file `filtered.bursts`

`gat > bursts filter -a 1531212 -t 2 -d 12345.bursts filtered.bursts`



