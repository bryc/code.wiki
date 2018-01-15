# Sequencer
The sequencer must allow sequences to be arranged in various ways: looped, transposed, delayed, etc.

A better/more readable interface will also be needed.

```
// channel 0: play seq 0, seq 0, seq 0 +4, seq 0 +6
CH-0: [0, 0] -> [0, 0] -> [0, 4] -> [0, 6]
// channel 1: play seq 1 (has same length as seq0 *4)
CH-1: [1, 0]
// channel 2: silence for x period, then play seq 2
CH-1: [----] [2, 0]
```

A loop point to return to after reaching end of song (optional, allow option for song ending):

```
// channel 0: play seq 0, seq 0, seq 0 +4, seq 0 +6
CH-0: [0, 0] @> [0, 0] -> [0, 4] -> [0, 6]
// channel 1: play seq 1 (has same length as seq0 *4)
CH-1: [1, 0]
// channel 2: silence for x period, then play seq 2
CH-1: [----] @> [2, 0] -> [2, 0] -> [2, 0]
```

# Parameter automation

It is currently possible to set a voice's volume within sequence, however other parameters should be supported as well. 

- Vibrato ON/OFF (and depth, speed control): use an LFO for this.
- Pulse width modulation (LFO and manual control)
- Change instrument waveform setting (Create a periodic waveform editor)
- Noise channel support
- Pitch slide (for percussion)
- Volume slide/ADSR (for percussion)
- Instrument macros (to make fancy drums like AHX etc)

# Synthesis

At some point, implement synthesis techniques like FM and whatever other softsynths use