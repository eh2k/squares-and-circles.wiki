### GND
#### **---**
 ````
 <Empty> engine - output is GND - no parameters
 ````
<!-- #### **Copycat**
 ````
 Copycat engine clones the Engine on channel 0, all parameters are added to the original parameters.
 Copycat was created specially for the polyphonic midi setup.
 
 Parameters:
  - depends on the channel-0 engine.
 ````
-->
### CV
#### **V/OCT**
 ````
 V/OCT-Engine sets the the output voltage, according the Octave and Note paramters. 
 The CV-input voltage is added to the output. 
 
 Function: Octave-Shifting or/and Midi-to-CV
 
 Parameters:
  - Octage: 1V per Octave
  - Note: 1/12V per Note
 ````

#### **LFO**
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
#### **Analog-BD**
 ````
 The best virtual analog base drum of the world ;-)
 
 Parameters:
  - Pitch
  - Drive
  - Tone
  - Decay
 ````
#### **Analog SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
#### **Analog HH**
````
Parameters:
 - Pitch
 - Noise
 - Tone
 - Decay
````
#### **Analog HH2**
````
Parameters:
 - Pitch
 - Noise
 - Tone
 - Decay
````
#### **909ish-BD**
````
Parameters:
 - Pitch
 - Punch
 - Tone
 - Decay
````
#### **909ish-SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
#### **909-CH-OH**
````
Parameters:
 - 
 - CH-Lev
 - CH-Dec
 - OH-Dec
````
#### **909-OH**
````
Parameters:
 - Fine
 - Coarse
 - Start
 - End
````
#### **909-Ride**
````
Parameters:
 - Fine
 - Coarse
 - Start
 - End
````
#### **808ish-BD**
````
Parameters:
 - Pitch
 - Punch
 - Tone
 - Decay
````
#### **808ish-SD**
````
Parameters:
 - Pitch
 - Snappy
 - Tone
 - Decay
````
#### **808ish-CH-OH**
````
Parameters:
 - 
 - CH-Lev
 - CH-Dec
 - OH-Dec
````
#### **808ish-HiHat**
````
Parameters:
 - Decay
````
#### **TR707-Drum**

> 8Bit-Samples from TR707 ROM [details](https://github.com/eh2k/squares-and-circles/blob/main/src/tr707/Notes.txt)

````
Parameters:
 - Freq
 - Sample [ BD01, BD02, SD01, SD02, CP, ... ]
 - Start
 - End
````
#### **TR707-CH-OH**
````
TR707 Hihats - TR - Closed-Highat, CV - Open-Highhat

Parameters:
 - 
 - CH-Lev
 - CH-Dec
 - OH-Dec
````
#### **FM-Drum**
````
Parameters:
 - Freq.
 - Noise
 - FM
 - Decay
````
#### **Djembe**
> FAUST generated Djembe-Model [More Info](https://faustlibraries.grame.fr/libs/physmodels/#pmdjembe)
````
Parameters:
 - Freq
 - ...
````
#### **Clap [Stereo]**
> my desperate attempt to create a clap engine
````
Parameters:
 - Pitch
 - Decay
 - Crispy
 - Diffuse
````
### M-OSC
#### **Waveforms**
````
Parameters:
 - Freq.
 - Waveform [CSAW, ...]
 - Timbre
 - Color
 - Decay
 - Attack
````
#### **Virt.Analog**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
#### **Waveshaping**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
#### **FM**
````
Parameters:
 - Freq
 - Ratio
 - Mod.
 - Feedb.
 - DecLPG
 - Color
````
#### **Grain**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
#### **Additive**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
#### **Wavetable**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````
#### **Chord**
````
Parameters:
 - Freq
 - Harm
 - Timbre
 - Morph
 - DecLPG
 - Color
````

#### **Resonator [Stereo]**
````
Parameters:
 - Model
 - Struc.
 - Brighn.
 - Damping
 - Pos
````

### FX
#### **Reverb [Stereo]**
 ````
 Parameters:
 - D/W
 - Reverb
 - Damp
 - Gain
 ````

#### **Rev-Dattorro [Stereo]**
> FAUST generated Reverb [More Info](https://faustlibraries.grame.fr/libs/reverbs/#redattorro_rev)
````
Parameters:
 - D/W
 - ...
````
#### **Delay [Stereo]**
> Delay (with MIDI Clock support)
````
Parameters:
 - Time (ms or x/32 Midi-Clock)
 - Color
 - Pan
 - Feedback
````
#### **Gated-Reverb [Stereo]**
> Gated-Reverb from the OEM1.zip (http://www.spinsemi.com/programs.php)
#### **Reverb+HP+LP [Stereo]**
> Algorithm from http://www.spinsemi.com/programs.php#:~:text=Dave%20Spinkler-,dance_ir_h_l.spn,-Reverb%2BFlange%2BLP
### SPEECH
#### LPC
#### SAM