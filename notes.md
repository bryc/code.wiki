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

I was also thinking of reducing TL from 6 bits to 5.. but i'll leave it for now.

These reductions allow for the re-inclusion of `ALG` and 2 bits each for the `WS`.

