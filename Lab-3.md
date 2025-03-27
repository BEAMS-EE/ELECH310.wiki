# PWM

## How to parameterize the PWM signal ?

The PWM signal is a periodic digital signal. It is defined by 2 main parameters : 
- The duration at high state $T_{on}$. This value can be set using the register *CMP*.
- The period of the PWM $T$. This value can be set using the register *period*

The ratio $\tau=\frac{T_{on}}{T}$ is also defined as the **duty cycle**.\
Both *CMP* and *period* registers are **dimensionless**. They set corresponding durations as number of clock ticks driving the PWM. It is therefore necessary to connect a *clock* component to the PWM component in the *TopDesign* (if not done by default). It is the same principle as  
[Timer](./Lab-2.md#Timer).

## Servomotor is not moving with using given PWM signal

They might be 2 reasons for this :
- Each duty cycle value corresponds to a given servo motor position. It is thus necessary to change the value of $T_{on}$ (thus *CMP*) while code is running in order to see the servo moving.
- Servos expect specific parameters for the PWM signal. Please check the *datasheet* of the given servos.

# UART

## I get weird characters on Termite when using the UART...
... like this :\
<img src = "images/Lab3_Termite_output.jpeg" alt = "images/Lab3_Termite_output.jpeg" width = "500">\
This could be due to multiple errors : 
- Missing USB-UART converter drivers : you need to download and install the drivers for the *LC234X*. Otherwise, it will not be recognized by your computer. When it's properly detected, your should see a serial port on a given COM.\
<img src = "images/Lab3_UART_device_manager.jpeg" alt = "images/Lab3_UART_device_manager.jpeg" width = "300">\
The assigned COM here is COM4, but could be different from yours. It's easy to check: it should disappear/reappear when you unplug/replug the $\mu$-USB.
- Wrong COM or baudrate in Termite settings : check all parameters have been properly set in Termite settings. The COM should be the same as in device manager, i.e., COM10 should be changed to COM7 in our case.\
<img src = "images/Lab3_Termite_settings.jpeg" alt = "images/Lab3_Termite_settings.jpeg" width = "500">\
- Wrong TX/RX connection : make sure the converter's TX line is connected to the PSoC's RX line (and vice versa). Must be consistent with the pin on the *TopDesign* as well.\
<img src = "images/Lab3_UART_cross_link.jpeg" alt = "images/Lab3_UART_cross_link.jpeg" width = "600">

## My micro-USB cable is not working

You might have brought a $\mu$-USB that is for **charge only** and does not allow data transfer. How to know it ? Well, not that easy...\
<img src = "images/Lab3_cable_cartoon.png" alt = "images/Lab3_cable_cartoon.png.jpeg" width = "400">\

A post from [Stack Exchange](https://superuser.com/questions/1269449/identifying-data-transfer-micro-usb-cables-vs-charge-only-micro-usb-cables) however indicates that cables allowing data transfer have 2 physical characteristics :
- Longer edge pins
- Extra grooves above all pins.

It is illustrated with a photo in the link above. The best way to know is still to test it before the lab !