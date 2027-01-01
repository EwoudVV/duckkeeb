# Progress of designing the keyboard

*Format:*\
**Devlog number**, description\
*Date, hours spent*

---
---

**Devlog 01:** schematic work\
*Dec 31, 2.5 hours*

I set up the repo according to the uplink guides, with the journal, readme and bom, along with the kicad files:<img width="248" height="344" alt="image" src="https://github.com/user-attachments/assets/0f3cc2fa-17eb-4ef3-ac4c-900073ce9621" />\
I then got to work on the schematic. I first put in the pi pico symbol that the guide provided. However, because I am not doing a traditional keyboard with physical components for the switches or stabilizers, i did not add those symbols. Instead, i used a generic test point symbol, those will be the capacative touch pad on the pcb itself. Its not a component, but just a circle of copper on the pcb, which is why its so simple with only one pin. When it is touched, the capacitance of it changes, which is how the mcu will tell that it is pressed. I added 66 of these symbols, as I will have 66 "keys". Normally, a 65% keyboard (which is my favorite layout), has 67 keys, but keyboards with encoders remove the top right navigation key, which is why there are 66. Here they are, placed in rows of 6 and columns of 11:
<img width="540" height="974" alt="image" src="https://github.com/user-attachments/assets/655e25f5-0a4c-4b44-a9b7-5e64b1200324" />\
I thought the next step would be to assemble the regular diode matrix with the keys, but there was one problem: how would i do it if there is only one connection per key? so I did some research.\
Normally, keyboards use a matrix of diodes, but that is not possible when using touch pads, as they electrically work differently. Switches close a circuit, but touch pads change the capacitance, so a regular diode matrix would not work here. But i thought, how would I connect 66 individual keys to one pico?, because thats the problem that the diode matrix solves. It turns out that I just had to use an intermediary controller. I chose the MPR121 chip, it is a 12 channel controller, meaning I could connect up to 12 keys to one controller, and then just use the i2c protocol to the pico, which was much more feasable. 66 isnt divisible by 12 though, but you dont have to use all 12. so I did 6 of those controllers, with 11 connections each.
Here it is, wired up: <img width="612" height="1002" alt="image" src="https://github.com/user-attachments/assets/87a9fc59-9f64-48c8-a278-bb335bc5b3c0" />\
The next problem was that i had 6 chips, and they all had to go onto an i2c bus. I couldnt just put each controller chip onto its own i2c bus, as the pico only has 2. As it turns out however, you can put multiple "devices" onto one i2c bus, as long as each one has a different address, then the microcontroller can address each one by that identifier. An address looks like 0xFF. I looked at the controller chip's datasheet, and there is a pin where you can select the address of each chip! This pin is ADDR, and you tie this pin to GND, 3V3, SDA0, or SDA1. you can select out of 4 different addresses. This was perfect, because with 2 busses, and a possible 4 addresses per chip, i could have up to 8 devices, and I only have 6. so it would work out. Here are the ADDR pin ties:\
<img width="115" height="931" alt="image" src="https://github.com/user-attachments/assets/acae4d20-15fb-47ad-9b5b-061bf906b50f" />\
I then did some wiring on the pico (but not finished it yet). I first set the no connect flags, aka pins to not connect. I put these on VSYS and VBUS, since the keyboard would be powered via the USB port and not a battery or power port or anything. I also set 3V3_EN, RUN, and ADC_VREF because these are unneeded, and grounding 3V3_EN shuts off the 3v3 supply. I also connected AGND, to, well, GND. Here are the no connect flags:
<img width="1000" height="619" alt="image" src="https://github.com/user-attachments/assets/1b8c505d-cbb9-46ad-9ad9-9e8d79ae0861" />\
I then added 4.7k resistor pull ups to the i2c pins as it is necessary to do so, as well as a 10k pull up to the IRQ pin. These are pins GPIO 4-8 on the pico. Here that is:
<img width="952" height="581" alt="image" src="https://github.com/user-attachments/assets/29eb62e3-d2dd-4092-a206-bd9210d12782" />\


I spent 10 minutes on the kicad and repo setup, 20 minutes on part research, 90 minutes on schematic work, and 30 minutes writing up this devlog.

---
