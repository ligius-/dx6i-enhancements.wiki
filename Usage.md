Upon power-on the microcontroller waits for 1 second and then reads the throttle value. If throttle is at middle position then it switches to the Collective Pitch mode. If throttle is at the lowest position it switches to the Fixed Pitch/Airplane mode. In CP mode, moving the stick away from the middle position starts the timer, moving it back to the middle pauses it. In FP Mode, moving the stick up starts the timer, moving it back to 0% pauses the timer.

Timer reset is performed normally through a long-hold on the trainer switch.

The remote must be set up to use the trainer switch as a timer switch, this is done through the remote's menu. Other switches can probably be used as well, but this has not been tested.

There seems to be a bug in the DX6i firmware that causes the timer to miss about one second per minute while counting down. Please check this with a normal timer before committing to the remote's timer.