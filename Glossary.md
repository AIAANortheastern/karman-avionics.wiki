#Karman Avionics Glossary

_italicized terms_ in a definition have their own definition.

[[Back to Homepage|home]]

- **bus** : a communication system between devices. Generally consisting of one or more wires that are connected to all the devices.

- **device register** : a hardware construct in the microcontroller that controls aspects of some hardware device. Can be accessed through software, by writing to or reading from its specified address.

- **driver** : a set of software modules that interfaces with hardware (a hardware driver) or with a hardware driver to control or talk to a specific external hardware device

- **embedded system** : a specialized hardware and software system designed with a singular purpose in mind.

- **full-duplex** : communications can happen in both directions simultaneously, i.e. a telephone.

- **half-duplex** : communications can only happen in one direction at once. Users must take turns talking, i.e. a walkie talkie

- **I2C** : Inter-Integrated Circuit. A _half-duplex_ communication protocol with a two wire _bus_. [Use](/Home#what-is-twii2c)

- **ISR** : Interrupt Service Routine. A very small function that gets invoked by the processor when a certain event happens. This can be an internal interrupt (i.e. Timer) or an external interrupt (i.e. _GPIO_ Pin). The purpose of the ISR is to react to the event that the processor decided requires immediate attention, then give control back to what was running before.

- **MCU** : Microcontroller Unit. A small, limited processor designed for use in embedded applications.

- **SPI** : Serial Peripheral Interface. A _full-duplex_ four wire _bus_. [Use](/Home#what-is-spi)

- **TWI** : Twin Wire Interface. Atmel's name for _I2C_.