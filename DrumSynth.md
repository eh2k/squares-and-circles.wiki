### In a nutshell:

1. Download and install RC-808 from: http://rc808.xsrv.jp/wp/download/

2. Read the documentation and create your dream drumkit ;-)

3. Zip the project and post it in [issue #130](https://github.com/eh2k/squares-and-circles/issues/130).

The drumkits posted there can be uploaded to your □●-device from the [https://eh2k.github.io/□●/drumsynth/](https://eh2k.github.io/%E2%96%A1%E2%97%8F/drumsynth/) page (work in progress).

Kits flashed before 2026-10 have the old format and stay silent with the current firmware: open the kit on that page
and flash it again. The engine itself: [DRUMKITS/DrumSynth](https://github.com/eh2k/squares-and-circles/blob/main/app/DRUMKITS/DrumSynth/README.md)
(parameters, MIDI keys, mix page, the kits of the release).

-----

The RC-808 drumkits are not ‘sample-based’. This means that each instrument consists up to 8 partials (layers). 
Each partial is basically an oscillator + filter + several envelopes (see the RC-808 documentation).

The drumsynth-engine is basically a recreation of the RC-808 building blocks / concept.
  - It's a lucky coincidence that the RC-808 drumkits are simple xml files that are relatively easy to read.
  - screenshot from the rc-808 reference manual:

<img width="850" height="772" alt="image" src="https://github.com/user-attachments/assets/bd4ef875-a47d-4a89-9348-c4461d6e09ba" />

Acknowledgments & Credits:
 - http://rc808.xsrv.jp/wp/about-us/

