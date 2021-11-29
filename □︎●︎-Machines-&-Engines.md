### GND
#### **---**
 ````
 <Empty> engine - output is GND - no parameters
 ````
#### **Copycat**
 ````
 Copycat engine clones the Engine on channel 0, all parameters are added to the original parameters.
 Copycat was created specially for the polyphonic midi setup.
 
 Parameters:
  - depends on the channel-0 engine.
 ````
### CV
 * **V/OCT**
 ````
 V/OCT-Engine sets the the output voltage, according the Octave and Note paramters. 
 The CV-input voltage is added to the output. 
 
 Function: Octave-Shifting or/and Midi-to-CV
 
 Parameters:
  - Octage: 1V per Octave
  - Note: 1/12V per Note
 ````

 * **LFO**
 ````
 LFO-Engine generates Sine, Triangle, Square, Steps, Noise LFOs.
 
 Parameters:
  - Freq.
  - Shape
  - Param
  - Phase
 ````
 * **Envelope**
 ````
 LFO-Engine genereates ADSR Envelope.
 
 Paramters:
  - Attack
  - Decay
  - Sustain
  - Release
 ````

### Drums
 * **Analog-BD**
 ````
 The best virtual analog basedrum of the world ;-)
 
 Parameters:
  - Pitch
  - Drive
  - Tone
  - Decay
 ````
* **Analog SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
* **Analog HH**
````
Parameters:
 - Pitch
 - Noise
 - Tone
 - Decay
````
* **Analog HH2**
````
Parameters:
 - Pitch
 - Noise
 - Tone
 - Decay
````
* **909ish-BD**
````
Parameters:
 - Pitch
 - Punch
 - Tone
 - Decay
````
* **909ish-SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
* **909-CH-OH**
````
Parameters:
 - 
 - CH-Lev
 - CH-Dec
 - OH-Dec
````
* **909-OH**
````
Parameters:
 - Fine
 - Coarse
 - Start
 - End
````
* **909-Ride**
````
Parameters:
 - Fine
 - Coarse
 - Start
 - End
````
* **808ish-BD**
````
Parameters:
 - Pitch
 - Punch
 - Tone
 - Decay
````
* **808ish-SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
* **808ish-CH-OH**
````
Parameters:
 - 
 - CH-Lev
 - CH-Dec
 - OH-Dec
````
* **808ish-HiHat**
````
Parameters:
 - Decay
````
* **FM-Drum**
````
Parameters:
 - Freq.
 - Noise
 - FM
 - Decay
````
### M-OSC
* **Waveforms**
````
Parameters:
 - Freq.
 - Waveform [CSAW, ...]
 - Timbre
 - Color
 - Decay
 - Attack
````
* **Virt.Analog**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **Waveshaping**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **FM**
````
Parameters:
 - Freq
 - Ratio
 - Mod.
 - Feedb.
 - DecLPG
 - Color
````
* **Grain**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **Additive**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **Wavetable**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **Chord**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **VowelAndSpeech**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
* **Swarm**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - Decay
 - AuxMix
````
* **Noise**
````
Parameters:
 - Cutoff
 - LP/HP
 - Clock
 - Q
 - Decay
 - AuxMix
````
* **Particle**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - Decay
 - AuxMix
````
* **String**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Decay
````
* **Modal**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Decay
````
### Stereo-FX
 * Reverb
 ````
 Parameters:
 - D/W
 - Reverb
 - Damp
 - Gain
 ````
* **Resonator**
````
Parameters:
 - Model
 - Struc.
 - Brighn.
 - Damping
 - Pos
````
* **Gated-Reverb**
````
Parameters:
 - D/W
 - PreD
 - G-Time
 - Damp
````
* **Reverb-HP-LP**
````
Parameters:
 - D/W
 - Reverb
 - HP
 - LP
````
 * Delay
 ````
 Parameters:
 - BPM/div
 - Color
 - Pan
 - Feedb
 ````
 
### DEV (Experimental)
 * **CPU-Monitor**
 ````
 CPU-Monitor shows how many cpu is used for generating a 24-sample-frame. 
 
 Paramters:
   - x nops - controls a nop loop - for artificially slow down the processing
 ````
 * ...
 ````
 ````
