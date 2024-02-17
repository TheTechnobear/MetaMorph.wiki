## Avoiding clicks

a simple voice patch will do something like:

Key -> (key) Scaler Key (v/oct) -> (v/oct) Oscillator -> VCA 

Z -> VCA -> Output

this is fine for testing, but you may notice that you get some clicks when you initially press a key - it really spoils the sound.

reason: on the Eigenharp Z is very sensitive and will jump from 0 virtually instantaneously, and some audio discontinuities, if you drive a VCA directly.
solution: use a slew limiter (vcv : PROCESS module does the trick) to slightly smooth the values.
even a tiny slew, like 1-2ms will make a huge difference, and still feel responsive.

btw: this same slew is also a really nice way to get more 'pad' like sounds, without requiring an envelope.


its possible to get similar artefacts from modulate with x/y but its not as common -but can be worth trying, if you feel like the sound has some aliasing etc.
(besides, adding slews can actually be a nice sound design tool anyway)