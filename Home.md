# Welcome to the pithy wiki!

Pithy is RPI software that is designed to control a heat-only thermostat.

## Structure

There are three main agents that need to run:

* ```thermod.py``` -- this is the daemon that constantly runs (with or without a UI that is attached to the webserver) that controls the actual relays of the HVAC unit.  It is driven by status information that is stored in a file, which is written to by "websvrd.py".  The internal status of the relays


