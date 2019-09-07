Just some random thoughts about my fantasy tracker.
# Synth notes

I came up with a versatile waveform generator format that only requires 1 byte per waveform. 2 bits select the wave mode, and 6 bits control the self-modulation or 'color' of the tone. This should allow for a lot of tone variations, and can add expression when modified in real-time.

| W | Description    | Color value |
| - | -------------- | ----------- |
| 0 | Pulse          | Controls PWM
| 1 | Tri-Saw        | Modulates between a triangle
| 2 | Sine+Harmonics | Modulates a sine through a harmonic series
| 3 | Noise          | * Not sure. Maybe swap between noise and a ['random' wavetable](https://clyp.it/ij3qmr2y)?

* 3 ways to modulate noise : bit-reduce, mix with tone, lowpass/highpass filter. This sort of modulation is usually covered by the input frequency though. Maybe support an oscillator 'mixing mode'. [Here](https://clyp.it/1tfqofzk) shows a noise-based rhythm made on a soundchip designed in 1978, it has to at least match these capabilities. Perhaps we can free up the 4th waveform slot for something more useful, and have the noise generator work by being 'mixed' in with the tone.



* Noise on vintage hardware typically has 3 parameters: volume, panning (sometimes), and frequency/playback rate. The playback rate is the most perceptually striking

The beauty of this is that it can be implemented as a track effect, bypassing the need for an instrument table (but even then, the instrument table could be quite small). 

Things I'd like to add

- Filter
- FM.. self-feedback? 


## Quick Update

The above waveform generator is probably not all that practical. I decided on something more practical:

Essentially, you take two oscillators which can be sine, square, triangle or sawtooth. It can also be a periodic fourier waveform. Then you combine the two, with the second one inverting the first, with a variable delay. This creates a "pulse-width" effect. Depending on the combination of waveforms, different tones can be produced. Detuning the second oscillator can produce an interesting phase effect.

I also have defined a secondary mode for the fourier waveforms, which generate randomized, incremental harmonics, which can be pretty useful.

# FM notes


```js
var w0=new Float32Array([0, 1, 3/6, 1/6, 3/6, 0]),
    w1=new Float32Array([0, 1, 0, 0, 1, 0, 1/3, 1/3, 1]),
    w2=new Float32Array([0, 1/3, 1/6, 1/6, 1/3]);
var A=[w0.slice().fill(0), w0],B=[w1.slice().fill(0), w1],C=[w2.slice().fill(0), w2];
```

- The arguments for the periodic wave should be (cosine, sine) with cosine all zeroes.
- New values for the float arrays. Now constrained based on `0, 1/3, 2/3, 1` and `0, 1/6, 3/6, 1`. One bit switches between them, and another bit swaps 2/3 and 3/6. So 6 bits adjust the float levels to maximize the potential waveforms.
- I also decided on a limit of 8 values, so each Fourier series takes only 2 bytes. There is room for a ninth, however (nine seems popular in some Fourier visualizers), I will decide on that later.

In total, 3 custom Fourier waveforms can be defined in 8 bytes. So if required, this could be doubled to 6 custom waveforms in a 16 byte strip (which is likely if I can't do the sine morphing idea).

# Instrument data

I was originally thinking of making a 4-op FM synth. But I think there is serious untapped potential left in 2-op.

Inspired by OPLL, a stripped down variant of OPL2, I created my own fantasy parameter list where each instrument is 6 bytes. Despite being 2 bytes less than OPLL, it actually has more potential. But it comes at a cost, things had to be removed.

1. `EGT` bit is removed. It's ultimately useless when a sequencer can just send a 'note off' command. It was probably intended for drums to be used a 'step sequencer'-like rhythm section where 'note off' isn't a concept.
2. `KSL` is removed (2 bits). This is also pretty useless, all it does is decrease the volume of high notes by the specified degree.
3. `KSR` bit is removed. This is a tough one, but I can't seem to find a use case. It speeds up envelopes at higher pitches. I think this was intended to simulate natural instruments and percussion. But I want to simulate synthesized instruments. :)
4. `AM` bit is removed. This controlled a tremolo effect via amplitude modulation. The LFO in OPL is not great, so it's probably best done in software.
5. `VB` bit is removed. This controlled a vibrato effect via pitch modulation. Same issue as `AM`. It's better done in software. Come to think of it, since I'm writing this synth from scratch, I may end up readding these back to the instrument settings.. but it will be a sequencer-controlled setting to give expression to the music.
6. `SL` is reduced from 4 bits to 3 bits. Don't know if this was a bad idea, but it saves 2 bits. I kind of figured that 8 sustain levels would be enough rather than 16. I can just pick the most useful of the 16 as the 8 values.
7. `RR` is reduced from 4 bits to 3 bits, saving 2 bits again. RR is not a super crucial part of the envelope, so 8 values is probably fine? I'll have to see.
8. Reduction of `TL` from 6 bits to 5. Had to be done. I don't think it should be an issue, but something to keep an eye on.

These reductions allow for the re-inclusion of `ALG` and 2 bits each for the `WS`.

One of the reasons the creators of OPLL removed `ALG` was because of the removal of the carrier's `TL` parameter. In FM mode, the modulator's TL does not control the patch's volume. Instead, there is a special area which controls the volume of the instrument. By reintroducing `ALG` and using the additive algorithm, the modulator's TL is now its own volume. We can link this TL value to the carrier's TL, and so both operator's volume are controlled by the same parameter, but this produces 2 problems.

1. Low `TL` values mean low volume. The additive mode is useful because `FB` still works, and is affected by `TL`. The solution would be to reintroduce a secondary `TL` parameter, like in OPL2. But this would take up 6 bits.
2. Linking both operator's volume to the same value means less editing potential. When unlinked, one has finer control of the overall patch feel.

****

Ideally I'd like to use the full 8 bytes. One immediate improvement I can think of is the inclusion of a secondary feedbcak loop for the carrier. The self-modulation can actually sound quite nice, and interacts with the TL values nicely.

Adding a second 5-bit `TL` and a second `FB` requires a full byte. So 9 bits left only.

Here are some potential improvements.

1. Increase resolution of Decay Rate by 1 bit. 32 steps instead of 16 - more in line wit OPM/DX21.
2. Increase resolution of Feedback by 1 bit. 16 steps instead of 8 (8 is pretty small, but even the DX7 used this).
3. Implement `SR` would be useful. Would require 8 or 10 bits... but can we simulate it with a `SUS` bit, from MA-3 series?
4. Implement `DT2` to compliment `MUL`. Would require 6 bits. Otherwise, use MA7's `MUL` list maybe? or a better list.
5. Implement `DT`, detune feature. Would require 8 bits too.
6. Fixed Frequency mode, or other features from DX11 (pitch envelope etc)?
7. Ring modulation.
8. Increase number of operator waveforms from 4 to 8.
9. Panning (note that this could simply be a track effect.)

# Track effects

OPL has a vibrato and tremolo switch built into the instrument. I consider these non-essential, because ideally you would switch them on and off during a performance. Such a value could simply be an 'initial value' defined elsewhere, we could merely hard-code the default value to being off, and allow it to be enabled not as an instrument parameter but a track effect. The same could be said for panning. Stereo effects can be interesting but they are part of a performance, not an instrument. Envelopes are also traditionally static, although there are definitely situations where attack/decay time would change during a performance. If required, ADSR parameters could be modified at a per-note basis.

The most interesting aspect of OPLL to modulate is the Feedback and Modulator's Total Level. These can probably also be modified at a per-tick basis since they are not time-based values. 

For LFO based effects, I want one LFO per instrument (channel?), none of that global LFO garbage. OPL's hardware LFO is very limited and can be simply replaced with a software LFO like some DOS trackers do.  I will have to see where to put the LFO speed/depth values. Seems ProTracker's two nibbles pretty much cover the LFO speed/depth.

