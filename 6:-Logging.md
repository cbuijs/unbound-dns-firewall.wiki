To set, see "`debug`" option in the python module.

There are three levels:

* 0 - Standard logging, only logs when something hits the lists.
* 1 - Includes level 0 plus processing info.
* 2 - Noisy, includes level 1 plus all matching info.

Logging is done to the info channel, either to tty or syslog (follows configuration of unbound). Note that anything to do with the runtime of the python module itself is logged to tty. For debugging run unbound with th "no daemon" command-line parameter "`-d`".

This section needs to be extended with examples and what they mean.