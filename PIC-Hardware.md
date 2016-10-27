**TODO: formatting and images got lost in the Google Code porting process**

```
PIC10F222 layout:

               12F222
              /---u---\
            N/C -| |- GP3/!MCLR/Vpp 
            Vdd -| |- Vss 
GP2/T0CKI/Fosc4 -| |- N/C 
GP1/AN1/ICSPCLK -| |- GP0/AN0/ICSPDAT
              \-------/

GP0 -> Trainer switch, red cable 
GP1 -> Throttle potentiometer wiper, orange cable 
Vdd -> 3.3V, taken for example from the Throttle pot red wire. 
Vss -> 0.0V, GND, taken from almost anywhere there is a black cable going. 
```

Initial hardware installation pictures, click for more images:

http://imageshack.us/photo/my-images/818/wp0001322.jpg/' title='ImageShack - Image And Video Hosting'>http://img818.imageshack.us/img818/4934/wp0001322.jpg' border='0' />

PIC is placed inside a socket for easy removal and reprogramming. Everything is fixed with hot glue, but the thick cabling should make things pretty stable. The wires are a bit on the long side, but I did not know how the placement will be.