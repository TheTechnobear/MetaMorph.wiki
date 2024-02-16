# Octave : octave switch for your harp

note: Alpha release : so functionlity can change, and you may have to update your patch

## Developer: TheTechnobear
I develop these plugins for free, please consider supporting my efforts with a donation.
https://ko-fi.com/thetechnobear


## Menu Items
None

### Parameters
|Name | Values|Desc|
|---|---|---|
|Offset | +/- 8v| fixed offset|

## Inputs
|Name | Values|Desc|
|---|---|---|
|In | -10v/10| optional input|
|Dec| 0/10v| trig, decrease octave, up to 4v|
|Inc| 0/10v| trig, increase octave, down to -4v|

### Outputs
|Out | +/- 4v| octave|



## General Usage 
The primary use for this module is to allow an eigenharp to have octave switching with up/down on two different keys.

the output volatage is the input + offset, then the offset set by inc/dec, and shown on leds.


## Tips
you do not have to connect IN , and it will default to 0v.

