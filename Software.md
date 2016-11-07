The Teensy bat detector software will be explained here.

###How to setup the software
TBD

###How does the software work?
The MIC delivers the audio to the MIC input of the audio shield. The codec SGTL5000 digitizes the audio with a user-settable sample rate and gives the samples through the I2S lines to the Teensy 3.6 microprocessor. The software running on the Teensy 3.6 uses several software libraries, including the audio library by Paul Stoffregen. The latter implements multiple predefined audio objects that can be used and set by the user. This is a semi-graphical representation of the audio chain flow inside the software (the names of the objects correspond to those on the software):

MIC ----------------- i2s_in -------- mix1 --------- i2s_out

      |         |                       |

 FFT1024_1   recorder                player


  
 



