Welcome to the karman-avionics wiki!

Here you'll find info about the project and resources on embedded programming.

[FAQ](FAQ)

For the general Project Karman wiki, see [TODO](http://www.google.com)

##Important concepts

### How do I use the chip select pin for my peripheral?
See section 13 of the [manual](http://www.atmel.com/Images/Atmel-8331-8-and-16-bit-AVR-Microcontroller-XMEGA-AU_Manual.pdf).

Each port has a set of eight pins in it. You'll know which pin is your device's chip select pin. For example, if your pin is pin 4 on port C, then you need to do two things to control it as a chip select. First, you need to set bit 4 of the data direction register for port C to 1. Each bit of the register corresponds to one pin on the port. To set (assert) pin 4 of port C to output, you would use the following code:
```c
PORTC.DIRSET = PIN4_bm;
```
This writes (1 << 4) to a special register that sets pin 4 of port c to be an output.

To assert/deassert your pin, you would use code formed like the following:
```c
PORTC.OUTSET = PIN4_bm;

PORTC.OUTCLR = PIN4_bm;
```

There are other registers defined for each port (and each pin!). One that should probably be done for every output pin is to set it to pull-up mode. This is done as follows:
```c
PORTC.PIN4CTRL &= 0;
PORTC.PIN4CTRL |= PORT_OPC_PULLUP_gc;
```
The code above does two things. One, it clears the control register. Pin Control registers are described on page 152 of the [manual](http://www.atmel.com/Images/Atmel-8331-8-and-16-bit-AVR-Microcontroller-XMEGA-AU_Manual.pdf). Then we set the pin to use a pullup by using the "group mask" for OutPut Control Pullup. If we wanted, we could also set the pin to limit its slew rate, invert the input/output (i.e writing 1 actually deasserts the pin. Oh god), and change its input sense configuration. Since we're using it as an output, we don't really care about the input sensing. It's not high frequency, so we don't care about slew rate, and we want to assert the pin when we write 1 to it so we want all the other bits of the control register to be 0. 

The proper syntax to set multiple bits/group masks for a register would be something like:
```c
PORTC.PIN4CTRL |= (PORT_OPC_PULLUP_gc | PORT_ISC_RISING_gc | PORT_MASK_FOO_bm);
```

The special DIRSET, OUTSET, and OUTCLEAR, and a few other registers are designed to be used with a bit mask. It is possible to set multiple bits at once, and to write multiple bits at once. You can even toggle every pin on the port! Just use the PORTn.DIR and PORTn.OUT registers. These control the entire port. Be careful! If someone else is trying to use the same port for their peripheral, you modifying the entire port could cause huge problems. It's way safer to just use the special registers.

In order to read the value currently at a pin you've set as an input, just read the PORTn.IN register as below:
```c
uint8_t fooPortInput = PORTE.IN;

if ((fooPortInput & MY_COOL_BITMASK) == MY_COOL_BITMASK)
{
   /* Do stuff that requires your bits to be set */
}
```
Note that reading the PORTn.IN register gives you the value of every pin on the port, not just one. 

See [this blogpost](http://leoninstruments.blogspot.com/2014/05/xmega-tutorial-ports-04.html) for some additional info.
Also see [this pdf](http://www.atmel.com/images/doc8050.pdf) for an AVR application note.
