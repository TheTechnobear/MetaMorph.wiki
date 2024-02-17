## Polyphony
this is a very important topic for cpu load.
you can use Split and Switch to reduce polyphony and so reduce cpu load.


in VCV Rack a module that is using 16 note polyphony, could be using 16x (or even more) cpu load than when using 1 voice.

so imagine a subtractive voice 

VCO -> VCF -> VCA -> Delay 

using 16 voices, means its like having 16 of each of these modules.
and these are present for every split and even a switch that is inactive ! 

so reduce the poly count to what you need.
also consider moving FX to be a send effect and/or convert to mono (via SUM module) 

your CPU will thank you ! 

(this is particularly important for patches which have multiple synth voices etc)