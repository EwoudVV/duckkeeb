# Progress of designing the keyboard

*Format:*\
**Devlog number**, description\
*Date, hours spent*

---

**Devlog 01:** schematic work\
*Dec 31, 2.5 hours*

I set up the repo according to the uplink guides, with the journal, readme and bom, along with the kicad files:

<img width="248" height="344" alt="image" src="https://github.com/user-attachments/assets/0f3cc2fa-17eb-4ef3-ac4c-900073ce9621" />

I then got to work on the schematic. I first put in the pi pico symbol that the guide provided. However, because I am not doing a traditional keyboard with physical components for the switches or stabilizers, i did not add those symbols. Instead, i used a generic test point symbol, those will be the capacitive touch pad on the pcb itself. Its not a component, but just a circle of copper on the pcb, which is why its so simple with only one pin. When it is touched, the capacitance of it changes, which is how the mcu will tell that it is pressed. I added 66 of these symbols, as I will have 66 "keys". Normally, a 65% keyboard (which is my favorite layout), has 67 keys, but keyboards with encoders remove the top right navigation key, which is why there are 66. Here they are, placed in 6 rows of 11:

<img width="540" height="974" alt="image" src="https://github.com/user-attachments/assets/655e25f5-0a4c-4b44-a9b7-5e64b1200324" />

I thought the next step would be to assemble the regular diode matrix with the keys, but there was one problem: how would i do it if there is only one connection per key? so I did some research.

Normally, keyboards use a matrix of diodes, but that is not possible when using touch pads, as they electrically work differently. Switches close a circuit, but touch pads change the capacitance, so a regular diode matrix would not work here. But i thought, how would I connect 66 individual keys to one pico?, because thats the problem that the diode matrix solves. It turns out that I just had to use an intermediary controller. I chose the MPR121 chip, it is a 12 channel controller, meaning I could connect up to 12 keys to one controller, and then just use the i2c protocol to the pico, which was much more feasible. 66 isnt divisible by 12 though, but you dont have to use all 12. so I did 6 of those controllers, with 11 connections each.

Here it is, wired up:

<img width="612" height="1002" alt="image" src="https://github.com/user-attachments/assets/87a9fc59-9f64-48c8-a278-bb335bc5b3c0" />

The next problem was that i had 6 chips, and they all had to go onto an i2c bus. I couldnt just put each controller chip onto its own i2c bus, as the pico only has 2. As it turns out however, you can put multiple "devices" onto one i2c bus, as long as each one has a different address, then the microcontroller can address each one by that identifier. An address looks like 0x5A. I looked at the controller chip's datasheet, and there is a pin where you can select the address of each chip! This pin is ADDR, and you tie this pin to GND, 3V3, SDA, or SCL. you can select out of 4 different addresses. This was perfect, because with 2 busses, and a possible 4 addresses per chip, i could have up to 8 devices, and I only have 6. so it would work out. Here are the ADDR pin ties:

<img width="115" height="931" alt="image" src="https://github.com/user-attachments/assets/acae4d20-15fb-47ad-9b5b-061bf906b50f" />

I then did some wiring on the pico (but not finished it yet). I first set the no connect flags, aka pins to not connect. I put these on VSYS and VBUS, since the keyboard would be powered via the USB port and not a battery or power port or anything. I also set 3V3_EN, RUN, and ADC_VREF because these are unneeded, and grounding 3V3_EN shuts off the 3v3 supply. I also connected AGND, to, well, GND. Here are the no connect flags:

<img width="1000" height="619" alt="image" src="https://github.com/user-attachments/assets/1b8c505d-cbb9-46ad-9ad9-9e8d79ae0861" />

I then added 4.7k resistor pull ups to the i2c pins as it is necessary to do so, as well as a 10k pull up to the IRQ pin. These are pins GPIO 4-8 on the pico. Here that is:

<img width="952" height="581" alt="image" src="https://github.com/user-attachments/assets/29eb62e3-d2dd-4092-a206-bd9210d12782" />

I spent 10 minutes on the kicad and repo setup, 20 minutes on part research, 90 minutes on schematic work, and 30 minutes writing up this devlog.

---

**Devlog 02:** finishing the schematics\
*Jan 1, 1 hour*

I finished all the remaining things i had to do for the schematic design. I did small stuff like connect i2c and irq pins. i also found out that at first i had just done notes instead of net labels, so i fixed that. i also set the last two addresses on u3 and u6, sda0 and sda1 on the ADDR pins. I then wired up the rest of the pins on the controller ics, each chip got 3v3, 2 0.1uF caps for voltage stabilization, and a 75k resistor on REXT, totalling 12 capacitors and 6 resistors. I also connected the power pins to the pico. I also added an encoder, which will serve as a volume knob, because i love having that on a keyboard. This is why there are only 66 keys, instead of the regular 67 keys on a 65% keyboard. The encoder connects to gpio13 and 14, and the built in switch (for muting) connects to 15. I then set no connect flags for all of the remaining unused pins everywhere. Lastly, i ran erc, which only showed one error which was ignorable, the pico's gnd and agnd pins were both connected to gnd, which is fine, but kicad was treating it as two different power outputs. Here are some images, firstly the finished controller ic connections:

<img width="520" height="446" alt="image" src="https://github.com/user-attachments/assets/8a756049-516f-430a-9aa6-73b05b960c9d" />

then, the encoder, i2c, and pico, where you can see the no connect flags, net labels, and encoder connections:

<img width="903" height="770" alt="image" src="https://github.com/user-attachments/assets/b063413b-91fe-42f4-814b-c34e64e046fb" />

I also encountered some problems and design decisions along the way. at first, i thought the encoder needed all 3 pins to gpio, but the middle pin is actually a common pin, which should be connected to ground. I also moved the encoder, it strted on gpio16-19, but i moved it to 13-15, because the pico is going on the back, which mirrors its pins, so those end up closer to the encoder in the top right.

Some design decisions, and what i think im going to do for the keyboard: i want this to be thin, thats the whole point of using the capacative touchpads. So, the only thing that will be on the front of the pcb is the pads, which arent physical components, just copper of the pcb. Everything else will be on the back of the pcb. Which is great, because then i dont have to worry about double sided assembly. All of the components i will be using are surface mount, which is good for two reasons: thinness, and so that no pins poke through the board into the touch pads. However, a requirement is to use a pico module, not any sort of embedded microcontrollers. Which i dislike as a rule, but whatever. I actually found a way to not have to through hole solder the pico module, because, you see how the pads of the pico module itself extend to the end of the board?:

<img width="1280" height="1280" alt="image" src="https://github.com/user-attachments/assets/e3d8c9c5-878b-407c-91b4-70497a29fabb" />

i learned this today actually, the purpose of that is so that you can SMD solder the pico module flat onto a pcb, without having pins between it. Now, there will be no through hole components!

40 minutes spent designing, 10 minutes spent researching, 10 minutes spent writing the devlog

---
