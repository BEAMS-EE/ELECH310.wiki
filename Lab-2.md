# Timer

## I cannot get proper period in my Timer, it is too small.

The default clock of a timer is the `BUS_CLK` of 24MHz, which makes for a
maximum period of 2.731ms, if you want to increase this you can either
* create a counter that increments at every overflow of the timer;
* create a new clock source by going to the `BUS_CLK`, ticking New in Clock
type, there you will be able to select any frequency to the clock, the
maximum period will change accordingly.

## I do not understand the instruction `overflow = 0x80 & Timer_ReadStatusRegister();`.

That is basically the point of the question : 

<img src = "images/Lab2_instruction_polling_explanation.jpeg" alt = "Lab2_instruction_polling_explanation" width = "600">

Therefore, `overflow` will be equal to : 

- `0000 0000`if the timer period has not yet elapsed,
- `1000 0000`if the timer period has elapsed.

Everything it explained in the _datasheet_ of the _timer_ component in the sections _Application Programming Interface_ and _Registers_

## I tried to use the above instruction with an _UDB_ timer but it does not work.

Please have a look to this (from the _datasheet_) : 

<img src = "images/Lab2_FF_vs_UDB.jpeg" alt = "Lab2_FF_vs_UDB" width = "600">

---

# Interrupts

## I tried to implement an interrupt triggered by the timer but it does not work

Here are some source of errors :
- Forget to link the _Interrupt_ to the _Timer_ in the _TopDesign_,
- Forget to check _On TC_ in the _Timer_ (_TopDesign_),
- Forget to enable the _Interrupt_ in the initialization (see `startEx()`),
- Forget to call `Timer_ReadStatusRegister()`at the end of the ISR routine. Needed to reset the timer (the sticky TC bit).