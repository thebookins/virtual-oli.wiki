Welcome to the virtual-oli wiki!

# Architecture
There is a cron process on the server that sends a single message every minute of type `update` and with the current time as `args`.

The worker consumes this update message and steps the t1d and the pump.

