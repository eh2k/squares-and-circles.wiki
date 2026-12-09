### Firmware
  * Install the S&C loader with the [web app](https://eh2k.github.io/□●/flash/?target=OC_T40#loader), then the firmware and the apps from its Module page.

### Build-guide
  * http://ornament-and-cri.me/ 
  * https://github.com/jakplugg/uO_c

### Teensy 4.0 - required drop-in replacement for the Teensy 3.2
  * CPU speed at 600MHz (~100mA power draw on +12V bus, measured at 500MHz with an earlier firmware)
  * DAC operation at 48kHz per channel
  * ADC 12-bit (10bit + noise)

> [!WARNING]
> If the [POGO Pin](https://www.modwiggler.com/forum/viewtopic.php?p=2867702#p2867702) is soldered - cover the bottom of the teensy with insulating tape - all other pins are compatible with T4 to T3 (see pjrc). Be careful with connecting USB and power at the same time - if you have VIN/VUSB connected.

### Optional DAC-voltage-range-mod (-5V..+5V Range)
  * O_C DAC was initially designed for CV-control within range from -3.75V to +6.25V. 
  * The range is not ideal for audio A/C signals in the Eurorack. However, it is easily possible to lower the range to -5V..+5V.
    * 
  * In the same way as raising the level ([see description](https://ornament-and-cri.me/hardware-basics/)), you can bring the V_bias (default 1.25V) to ~1.0V by modifying the voltage divider. Instead of the two 47K resistors, the ratio should be about 47K / 31.2K - one possibility would be to [solder a 100K resistor in parallel to the lower 47K resistor (uO_C:R14).](http://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWEBmATNA7AhAOBjVIAWfbEInEJfKgUwFowwAoAJXFUqdRADYjwYHpHDkRYaKiQSpUKNATMAhiCm8OlImg0guPRjzDx44WELABOZFuRwcnPKcjmSGChZwY8W8McjMAJx1uVUguITlUIgs4ZgB3UPCeNUFhQNUEdRForLkjY2YAYwz1bS0ebRF0Swtauvq6nAYmKkwcSAQLBCIMfmQcVyQYOBYElJCU-ih4kr4BFIppsczyShTKmfKUHi2p-wTdgS2hSn3yC3UTqgtDTmmg47ucnSrCGfXklZEz56vn7-eKzARAEYEuIPuIHo2mBAmhhhuch68HS8JAFyhMIh2QwKIA5piEfptIRTtN2GiMfQphjvmJVAo5N8FOkweAIWzLMJfAUEpzEWiuUtwOC4ViBP4APZyParXgYXzyeCWBDIIRDVRyZDMaUtWVESC1UJK+AWXqZWQQUEQZDgDVgJDaoA) 

![image](https://github.com/eh2k/squares-and-circles/assets/11786292/3b8b8928-cd2a-4fb9-9e91-a5921cd9640d)



#### **⦾ Midi-Expander**
   
   Trigger-port TR1 is also suitable for Midi-In (MIDI-Control `USB+T1` on the [CLOCK+TIMING+MIDI settings](https://github.com/eh2k/squares-and-circles#clocktimingmidi-settings)).
   Although the connection does not comply with the [MIDI standard](https://minimidi.world/?fbclid=IwAR31TqOyRkvdwaLYCxoU2a89hcy2PF3hltCtRKD7IzD5HbZqzn3m9NmiZzc#types) - for me this solution is more practical than the alternative via USB.
   <img src="https://github.com/eh2k/squares-and-circles/blob/main/doc/midi2ts.png" width=80% />
