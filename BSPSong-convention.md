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
