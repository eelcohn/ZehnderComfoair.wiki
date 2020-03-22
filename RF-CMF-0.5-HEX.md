#### Zehnder ComfoAir RF-CMF-0.5HEX receiver
The main ventilation unit has a seperate RF receiver which has a [PIC16F870](https://www.microchip.com/wwwproducts/en/PIC16F870) microcontroller and a [nRF905](https://infocenter.nordicsemi.com/topic/struct_nrf9/struct/nrf905.html) RF transceiver. The board has a [6-pin Molex picoblade](https://www.molex.com/molex/products/part-detail/pcb_headers/0533980671) connector, which carries the [ICSP](https://en.wikipedia.org/wiki/In-system_programming) signals from the PIC microcontroller. I've tried downloading code from the PIC using a TL866A programmer, but the PIC seems to be protected. The files are located [here](https://github.com/eelcohn/ZehnderComfoair/blob/master/units/rf-cmf-0.5-hex/).
There also seems to be an 11-pin expansion port on the side.

![Zenhder ZRF remote controller - receiver layout](https://github.com/eelcohn/ZehnderComfoair/blob/master/images/RF-CMF-0.5HEX.png)
