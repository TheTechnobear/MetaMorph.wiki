I try to be consistent in my labelling of jacks and parameters, and the way things works.

this topic covers this common ground.


## Common Labelling

Key : represents row,column - not a usable voltage must be connected to another KEY
KG : represents keygroup SIZE- not a usable voltage must be connected to another KG
LED : used to trasmit LED information, not a usable voltage must be connected to another LIGHT

X : represents vertical action of a key, often used for key pitch bend, -5v to 5v
Y : represents horizontal/yaw of a key, often used for timbre, -5v to 5v
Z : represents the pressure on a key, 0v to 10v

## KEY, KG, LED

you must connect KEY, KG and LED (optional) to other Meta Morph modules of the same name - these are NOT general purpose voltages.
e.g. Key is NOT v/oct. to get a v/oct you must use SCALER, which translates KEY to v/oct.
