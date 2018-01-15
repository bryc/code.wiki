Related:
- http://music.arts.uci.edu/dobrian/s16/music147/examples/webaudio/html/vibrato.html
- https://codepen.io/2kool2/pen/xrLeMq
- https://github.com/pendragon-andyh/WebAudio-PulseOscillator
- https://github.com/alemangui/web-audio-resources
- https://jackschaedler.github.io/circles-sines-signals/dft_introduction.html

Periodic waves use Fourier series math:
- http://people.clarkson.edu/~jsvoboda/Syllabi/EE221/Fourier/FourierSeriesTable.pdf
- https://en.wikipedia.org/wiki/Fourier_series

Web Audio oscillators use arrays of -1 to 1 values to represent the periodic waves:
- https://github.com/mohayonao/wave-tables
- https://www.sitepoint.com/using-fourier-transforms-web-audio-api/
- http://akirayoungblood.com/projects/custom-waves/

```js
var Waveforms = [{
    name: "Simple Sinusoid",
    real: new Float32Array([0, 1]),
    imag: new Float32Array([0, 0])
}, {
    name: "Triangle Approximation",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 1, 0, -0.11111, 0, 0.04000, 0, -0.02041, 0, 0.01234])
}, {
    name: "Square Approximation",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 1, 0, 0.3333, 0, 0.2000, 0, 0.1429, 0, 0.1111, 0, 0.0909, 0, 0.0769, 0, 0.0666, 0, 0.0588, 0, 0.0526])
}, {
    name: "Sawtooth Approximation",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 1, -0.5, 0.333, -0.25, 0.2, -0.166, 0.143, -0.125])
}, {
    name: "Rounded Triangle",
    real: new Float32Array([0, 1, 0, 0.15, 0, 0.05]),
    imag: new Float32Array([0, 0, 0, 0, 0, 0])
}, {
    name: "Soft-Clipped Sinusoid",
    real: new Float32Array([0, 1, 0, -0.1]),
    imag: new Float32Array([0, 0, 0, 0])
}, {
    name: "Hard Clipped Triangle",
    real: new Float32Array([0, 1, 0, -0.05, 0, -0.05, 0, -0.05, 0, -0.05]),
    imag: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
}, {
    name: "Bent 1",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 1, 0, 0.64, 0, 0.32, 0, 0.16, 0, 0.08, 0, 0.04, 0, 0.02, 0, 0.01])
}, {
    name: "Guitarish 1",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 1, 0.8, 0, 0, 0, -0.1, -0.1])
}, {
    name: "Points Up",
    real: new Float32Array([0, 0, -0.26]),
    imag: new Float32Array([0, 1, 0])
}, {
    name: "Warped Triangle",
    real: new Float32Array([0, 1, 0, 0.25, 0, 0.1111, 0, 0.0625, 0, 0.04, 0, 0.0277, 0, 0.0204]),
    imag: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
}, {
    name: "Warped Triangle 2",
    real: new Float32Array([0, 1, 0, 0.0625, 0, 0.0123, 0, 0.0039, 0, 0.0016, 0, 0.0008]),
    imag: new Float32Array([0, 1, 0, 0.2500, 0, 0.1111, 0, 0.0625, 0, 0.0400, 0, 0.0277])
}, {
    name: "Broken Backwards Saw",
    real: new Float32Array([0, 0.5, 0, 0.25, 0, 0.125, 0, 0.0625, 0, 0.03125, 0, 0.01563]),
    imag: new Float32Array([0, 1, 0.5, 0.25, 0.125, 0.0625, 0.03125, 0, 0, 0, 0, 0])
}, {
    name: "What I Don't Even",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 0, 1, 0, 0, 0.25, 0, 0, 0.1111, 0, 0, 0.0625, 0, 0, 0.04])
}, {
    name: "Horn",
    real: new Float32Array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]),
    imag: new Float32Array([0, 0.4, 0.4, 1, 1, 1, 0.3, 0.7, 0.6, 0.5, 0.9, 0.8])
},


];
```