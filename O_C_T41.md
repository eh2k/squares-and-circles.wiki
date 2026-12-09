## Hardware
- https://github.com/PaulStoffregen/O_C_T41 (rev3: 10 HP, or 14 HP with the 2 HP expanders)

## Status
🚧 Work in progress: the O_C T4.1 is not part of the release yet (the web app has no loader for it).

Works:
 - [x] 8 CV inputs `1`-`8` (16-bit ADC, 48 kHz); `1`-`4` are also the trigger inputs
 - [x] 8 outputs `A`-`H` (DAC8568, 48 kHz) for audio and CV, stereo pairs `A+E`, `B+F`, `C+G`, `D+H`
 - [x] Audio in `L`/`R` (AUX input of FX engines); audio out plays the stereo sum of all tracks
 - [x] MIDI in and out (TRS jacks of the expanders). MIDI in and the MIDI of USB devices are merged into one MIDI
       stream. The out jack sends what MIDI engines send to `MIDI`, it is no MIDI thru
 - [x] USB host (also behind a USB 2.0 hub):
   - [x] MIDI devices
   - [x] USB sound cards and headsets: they play the stereo sum, their microphone or line input is the AUX input `HOST`
   - [x] USB sticks
 - [x] SD card and USB stick: files for apps (e.g. recordings, WAV files)
 - [x] PSRAM (optional): buffer for recordings to SD/USB and for firmware updates
 - [x] Patches: in the flash, as on the other modules

Open:
 - [ ] I2C port (QWIIC): extended display / UI
 - [ ] Loading apps from the SD card

## Controls
 - X, Y: the [LEFT] and [RIGHT] buttons of the O_C
 - A: engine page, B: I/O page
 - Lightning button: menu; hold: silent mode
