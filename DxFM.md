### Credits & thanks
* Inspirated by [MicroDexed](https://codeberg.org/dcoredump/MicroDexed) and the [dexed project](https://github.com/asb2m10/dexed)
* The makers of the sound engine [music-synthesizer-for-android](https://code.google.com/p/music-synthesizer-for-android)

### COPYING
 * [Apache License 2.0](https://github.com/eh2k/squares-and-circles/blob/main/lib/msfa/LICENSE-APACHE2.txt)

### OP-Engine
 * This is the original 24-bit music-synthesizer-for-android implementation.

#### PATCHES
 * Use [![WebFlasher](https://img.shields.io/badge/Firmware-WebFlasher-blue)](https://eh2k.github.io/□●/flash/?firmware)  for loading custom DxFM patches.
 * https://yamahablackboxes.com/collection/yamaha-dx7-synthesizer/patches/
<!---

### Midi control & [Sysex](https://github.com/eh2k/squares-and-circles/blob/main/lib/msfa/doc/sysex-format.txt)
  * Send full 32 voice DX7 sysex  `amidi -p hw:1 -s ROM1A.SYX`
      * DXFM-Patch is permanently stored in flash separated from the general patch data (Consider the limited number of write operations ~100K)
  * Send single voice sysex -- https://synthmata.com/volca-fm/
      * Voice is temporary overwritten, will be permanently stored as DXFM-Patch [triggered by general patch saving - pressing both encoders]

-->
