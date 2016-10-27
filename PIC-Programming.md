**TODO: the formatting needs to be updated since it was lost in the Google Code porting process**

The PIC can be programmed using a dedicated programmer (including the PicKit), or a simple ICSP cable can be made with only three resistors.

http://web.archive.org/web/20110808084041/http://dsaprojects.110mb.com/electronics/pic/pic_min_sys.html (G. ICSP Cable)

Also: http://www.picbasic.co.uk/forum/showthread.php?t=703

```
RS232 PORT ICSP HEADER

TXD (3) ------[4.7k]-------VPP 
GND (5) -------------------VSS 
DTR (4) ------[4.7k]-------DATA 
CTS (8) -------------------DATA 
RTS (7) ------[4.7k]-------CLK
```

Probably the above won't work with cheap USB->RS232 converters since computers these days miss the serial port.

Best option would be to go for a PicKit which would allow you debugging, serial communication, oscillator calibration and much more.

The chip is programmed with the .hex file available from the Downloads section. For PIC10F222 you can check out the data sheet or follow this diagram:
```
12F222   /-u-\ 
        -|1 8|- !MCLR 
    Vdd -|2 7|- Vss 
    GP2 -|3 6|- 
ICSPCLK -|4 5|- ICSPDAT
         \---/
```
Looking at the **DIP-8** chip from above, the small notch is placed at the upper side or if a small embedded circle is there then that specifies the #1 pin. Pins are counted in a counterclockwise direction, starting from the upper left corner.

Pin 5 or ICSPDAT is the ICSP DATA connection, #4 ICSPCLK is the ICSP Clock connection, #2 Vdd is the supply voltage (or Vcc, V+), #7 Vss is the ground connection (GND).