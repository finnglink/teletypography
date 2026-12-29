# temporal wanderers
*A set of four triggers, wandering around one another – or walking in lockstep*

## Contents
- [The idea](#the-idea)
- [Patch setup](#patch-setup)
- [Teletype scripts](#teletype-scripts)
- [Code walkthrough](#code-walkthrough)
- [Experiments](#experiments)
- [Outro](#outro)

## The idea

<img src="temporal-wanderers-thumbnail.jpg" width="400">

[Watch and listen on Instagram](https://www.instagram.com/reel/DhEF-dsIsGd/?cnvx=MW1qMnYxMnMwZTV0Nw==)

I had this idea for a while, to create some individually randomly offset triggers. I wasn't quite sure how it would behave, because I never really questioned 
how the 'DEL x:...' OPs work. If you look at the [manual](https://monome.org/docs/teletype/manual/#delay) tho, it's explained there: 
> Delay the command following the colon by `x` ms by placing it into a buffer.

Now the only thing was to figure out if each `I` gets passed on to the delay stack, or if they all would just trigger the last output – apparently it gets
passed on just fine, allowing this whole idea to work :D Small amounts of randomness in the trigger timing gives some humanization to a static groove, larger
offsets get chaotic pretty fast. 

## Patch setup
For this patch I'm using my [Crawler](https://modulargrid.net/e/other-unknown-glnnk-crawler) to control two parameters in the script. 
The code works plug-and-play with any other 16n-based faderbank (16n, F8R, Sweet Sixteen, probably Faderpunk as well). Alternatively, edit the `INIT` script and replace `L 1 6: FB.S I 0 100`
with `IN.SCALE 0 100` and `PARAM.SCALE 0 100` (two lines), and then edit `M` to replace `FB 5` and `FB 6` with `IN` and `PRM`, then you can use the PARAM knob and the CV input instead. 
This script generates four trigger outputs, both on crow and on the Teletype outputs, so just plug in whatever you have and connect it to synth voice triggers,
drums or modulation envelopes. 

## Teletype scripts
```
I:
L 1 6: FB.S I 0 100
M 500
```

```
M:
PROB FB 5: $S 3
BRK
L 1 4: $S 4
DEL RND * 6 FB 6: $S 5
CROW.PULSE I 99 V 5 1; TR.P I
```
To install this script onto your Teletype, download the [tt##.txt](tt%23%23.txt) file, change `##` to a free scene number of your choice, put it on a flash drive and load
it onto your Teletype. More on that [here](https://monome.org/docs/teletype/manual/#usb-backup).

## Code walkthrough
First, the INIT script:\
`L 1 6: FB.S I 0 100` creates a loop where `I` goes from 1 to 6, and sets the fader scaling for the 6 [Crawler](https://modulargrid.net/e/other-unknown-glnnk-crawler) faders from 0 to 100.\
`M 500` sets the tempo to one `M` tick every 500ms, aka. 2 ticks per second or 120BPM.

Now, the METRONOME script:\
`PROB FB 5: $S 3` uses the 0-100 scaled fader value to set an event probability. `$S 3` calls line three in this same script.\
`BRK` breaks the script here, everything after gets called from other lines. Without this `BRK`, all lines would always execute.\
`L 1 4: $S 4` is once again a loop, where `I` goes from 1 through 4, and executes this script's line 4, passing `I` on.\
`DEL RND * 6 FB 6: $S 5` creates a random delay between 0 and 600ms (Fader 6 (0-100)*6). Then line 5 is executed, still passing `I` on.\
`CROW.PULSE I 99 V 5 1; TR.P I` now creates a trigger on output `I` on both crow and Teletype, each output individually delayed by the line before.

## Experiments
Here are some ideas on how to modify this patch:
- As described in the [Patch setup](#patch-setup), replace one (or both, using crow) of the fader reads with a CV input, and use external modulation.
- Change `L 1 4:` in M to `L 2 4:`, and `PROB FB 5: $S 3` to `PROB FB 5: $S 3; TR.P 1`. Now the first trigger out is not delayed, anchoring the groove.
- Experiment with the relation between `M` and the maximum `DEL RND` value. What happens when the maximum delay is way longer than the timing of the M pulses?
- Instead of synth / drum triggers, patch triggers 2-4 into envelopes (or use `CROW.AR I RISE_MS FALL_MS V MAX_VOLTAGE`) and use them to modulate the voice triggered by output 1.
- Change `CROW.PULSE I 99 V 5 1; TR.P I` to `CROW.PULSE 1 99 V 5 1; TR.P 1`. Now you have randomized bursts on trigger output 1.
- Move everything inside `M` into SCRIPT 1, change `PROB FB5:` to `PROB 100:` to bypass the event probability and patch any trigger (from a sequencer for example) into the first trigger input.

And a little challenge:
How can you modify this script so the triggers still drift, but stay quantized to a faster clock division, to create rhythmical bursts?

## Outro
It was quite fun to do this little write-up of my patch, especially the [Experiments](#experiments) sparked some new ideas for me. 
I'd love to hear what you're thinking of this patch and what you do with it if you're replicating it. You can join my [Discord Server](https://glnnk.art/discord) for support or tag / message me on [Instagram](https://instagram.com/glnnk.art). I'll append all links to your jams here.
You can [Buy me a coffee](https://www.paypal.com/paypalme/finnkullrich) if you've found my work helpful :)
