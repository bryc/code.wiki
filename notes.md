```js
var w0=new Float32Array([0, 1, 3/6, 1/6, 3/6, 0]),
    w1=new Float32Array([0, 1, 0, 0, 1, 0, 1/3, 1/3, 1]),
    w2=new Float32Array([0, 1/3, 1/6, 1/6, 1/3]);
var A=[w0.slice().fill(0), w0],B=[w1.slice().fill(0), w1],C=[w2.slice().fill(0), w2];
```

- The arguments for the periodic wave should be (cosine, sine) with cosine all zeroes.
- New values for the float arrays. Now constrained based on `0, 1/3, 2/3, 1` and `0, 1/6, 3/6, 1`. One bit switches between them, and another bit swaps 2/3 and 3/6. So 6 bits adjust the float levels to maximize the potential waveforms.
- I also decided on a limit of 8 values, so each Fourier series takes only 2 bytes. There is room for a ninth, however (nine seems popular in some Fourier visualizers), I will decide on that later.

In total, 3 custom Fourier waveforms can be defined in 8 bytes. So if required, this could be doubled to 6 custom waveforms in a 16 byte strip.