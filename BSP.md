# BSP (bryc synth player, working title)

BSP is intended to be an in-browser synth/sequencer. The sound should be generated in real-time - no MP3s, no samples. 

Ideally it should be just as capable as farb-rausch V2 synth, which is a multi-timbrial synth used in demoscene. It should be cable of reading MIDI data which contains notes, tempo, and automation (pitch bend, modulation, breath, CCs, etc.) and reproduce a highly expressive song that can be sequenced in a DAW. I also want to create an in-browser tracker/sequencer with uncompromising automation abilities. All of this should be generated in real-time, with no buffer under-runs, or 'precomputing'. It should load very fast and be capable of playing songs instantaneously. 

To accomplish this, I will use the native Web Audio API, using the available oscillators and filters. I will explore what can be done with periodic waves, Noise, LFOs, EGs, OSCs, PWM, and filters, and go from there. Possibly add velocity sensitivity, arpeggios, portamento, FM, ring modulation and any essentials that can be done.

# Structure of the synth and sequencer

Here I will document how the components are routed, as well as explain certain techniques.




# Pattern analysis


## old

```
[[
,,,,,,       // 6
,,,,,,       // 6
,,,,,,,,,,,, // 12
,,,,,,       // 6
,,,,,,       // 6
,,,,,,,,,,,, // 12
]]           // 48 = total
```

One channel. First song has an odd pattern `6-6-12-6-6-12`. For best readability it should be **6 commas per line**.

Also, the final comma is always the end of the line, a line should never end with actual data.

# poly
```
[
[
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
], // 4 * 8 = 32
[
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
], // 4 * 8 = 32
[
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
], // 4 * 8 = 32
[
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
    ,,,, // 4
], // 4 * 8 = 32
]
```
4 steps per line, consistently. 4 channels, all with a total of 32 steps. **Based on this, Each channel should have the same length for proper playback.**

## mono

```
[[
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
,,,,,, // 6
]]  // 6 * 32 = 192 steps
```

So again, 6 steps per line, and 32 lines. In the above situations, each line represents a "**beat**" in FL Studio. 
Storing an entire "**bar**" on one line would be too much since it means like 16-24 array indexes per line. Easier to manage by splitting them into individual **beats** instead. If required we can mark each bar with comments.

For the next songs we don't need to be so thorough.

- **swell**: 6 channels (32 steps each), 4 steps per beat
