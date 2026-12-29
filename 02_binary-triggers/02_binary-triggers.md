# binary triggers
*A bunch of ones and zeroes turning into a steady groove – or constantly evolving*

## Contents
- [The idea](#the-idea)
- [Patch setup](#patch-setup)
- [Teletype scripts](#teletype-scripts)
- [Code walkthrough](#code-walkthrough)
- [Experiments](#experiments)
- [Outro](#outro)

## The idea

<img src="binary-triggers-thumbnail.jpg" width="400">

[Watch and listen on Instagram](https://www.instagram.com/p/DhiuDxUItOs/)

I was recently jamming with [B00GA](https://www.audiothing.net/instruments/b00ga/) on my iPad, a little virtual test-equipment setup by Hainbach and Audio Thing.
I really liked the ability to take an existing trigger sequence, and just "flip it" (aka. turning all active steps off and vice versa). I also had this 
idea in the back of my head for some time, to create a trigger sequencer where you input your sequence as a binary number. 

<img src="b00ga.png" width="800">

So over the holidays I sat down, trying to understand how bit-shifting and rotating works – especially with less than the maximum of 16 bits on Teletype 
(more on that in a little bit), and got to work. 

<img src="math-sketch.jpg" width="600">

## Patch setup
For this patch I'm once again using my [Crawler](https://modulargrid.net/e/other-unknown-glnnk-crawler) to control a few parameters in the script. 
The code works plug-and-play with any other 16n-based faderbank (16n, F8R, Sweet Sixteen, probably Faderpunk as well). Alternatively, edit the `INIT` script, `M` and Script 3 to either
remove the `FB` sections or replace them with the CV input or PARAM knob. 
This script runs two trigger sequencers in parallel and outputs four triggers and pitch CV. TR 1 is the output of the 16-step sequence stored under `Y`, located in Script 2. TR 2 and 3 
are the alternating outputs of the 8-step sequence `X`, running in Script 3. TR 4 outputs a steady clock, useful for clocking other stuff in your system. CV 1 outputs a random pitch CV, 
quantized to the scale defined in `I` using `N.B 0 -5`. Please note that you need to either run Script 1 manually or input `X` and `Y` in the `LIVE` input. 

## Teletype scripts
```
#I
L 1 4: TR.TIME I 50
M 250
FB.S 3 0 1; FB.S 5 0 1
FB.S 4 0 100
FB.S 6 100 500
N.B 0 -5
```

```
#M
TR.P 4; $ 2; $ 3
M FB 6
```

```
#1
X B10110100
Y B1001101101000110
```

```
#2
Y LROT Y 1; TR.P BGET Y 0
```

```
#3
X LSH X 1; A FB 5
IF FB 3: CV 1 N.B RND 5
IF BGET X 8: X - X 255
IF NE BGET X 0 A: TR.P 2
ELSE: TR.P 3
PROB FB 4: X BTOG X 0
```
To install this script onto your Teletype, download the [tt##.txt](tt%23%23.txt) file, change `##` to a free scene number of your choice, put it on a flash drive and load
it onto your Teletype. More on that [here](https://monome.org/docs/teletype/manual/#usb-backup).



## Code walkthrough
**First, the INIT script:**
| Line  | Explanation | 
| ------------- | ------------- |
| `L 1 4: TR.TIME I 50`  | creates a loop where `I` goes from 1 to 4, and sets the trigger time for all four trigger outputs to 50ms. |
| `M 250` | sets the tempo to one `M` tick every 250ms, aka. 4 ticks per second or 240BPM. This is overridden in the `M` script. |
| `FB.S 3 0 1; FB.S 5 0 1` `FB.S 4 0 100` `FB.S 6 100 500` | this block sets the fader scaling for 4 [Crawler](https://modulargrid.net/e/other-unknown-glnnk-crawler) faders: Fader 3 and 5 from 0 to 1, Fader 4 from 0 to 100 and Fader 6 from 100 to 500. |
| `N.B 0 -5` | sets the pitch output scale to Aeolian (natural minor). |

**Next, the METRONOME script:**
| Line  | Explanation | 
| ------------- | ------------- |
| `TR.P 4; $ 2; $ 3` | pulses Trigger 4 for the main clock out and calls Scripts 2 and 3. |
| `M FB 6` | reads Fader 6 and changes the sequence's speed, from 100 to 500ms. |

**Script 1, the sequence definitions:**
| Line  | Explanation | 
| ------------- | ------------- |
| `X B10110100` | sets the 8-step sequence `X` to a basic paradiddle. |
| `Y B1001101101000110` | sets the 16-step sequence `Y` to this random number I typed in :D |

You can either execute this script manually using F1 on your keyboard any time you want to change the sequence, or just use the `LIVE` page text input to re-define them.

**Now, the interesting bits. First Script 2, the rather simple 16-step sequence, which fits on just one line. For the sake of my explanation I'm splitting it up here:**
| Line  | Explanation | 
| ------------- | ------------- |
| `Y LROT Y 1;` | this rotates the whole binary number that is `Y` by one bit to the left. Because Teletype uses 16 bit numbers, this wraps around cleanly. |
| `TR.P BGET Y 0` | this is a rather hacky way to generate a trigger. It gets the rightmost bit's value, and triggers that output. Because `TR.P 0` does nothing, only a bit that's not zero triggers output 1. |

> For example: `B1001101101000110` will turn into `B0011011010001101`, all bits move one to the left, and the leftmost `1` that would fall off wraps around to the right.

**Now the part that the most brain pain went into, Script 3:**
| Line  | Explanation | 
| ------------- | ------------- |
| `X LSH X 1; A FB 5` | instead of rotating, we just shift all the bits one to the left, setting the rightmost to zero. This also sets `A` to either `0` or `1` using Fader 5. |
| `IF FB 3: CV 1 N.B RND 5` | if Fader 3 is up, a new random note from the first 5 scale degrees is output on CV 1. |
| `IF BGET X 8: X - X 255` | now the fun bit: as soon as a `1` gets shifted to bit 9 (Teletype counts from 0, hence the 8 here), we subtract `256` (the value of bit 9) from `X` and add `1` (to put the bit back on the right), resulting in `-255`. This is what does the 8-bit wrapping. |
| `IF NE BGET X 0 A: TR.P 2` | this compares the rightmost bit to the state of Fader 5. If it is down (`A = 0`) and the bit is `1` the `NE` = NOT EQUAL is true and Trigger 2 fires. If the Fader is up, the sequence gets inverted and all `0` bits generate a trigger. |
| `ELSE: TR.P 3` | this pulses Trigger 3, if Trigger 2 hasn't fired. |
| `PROB FB 4: X BTOG X 0` | this was a little last minute addition: Fader 4 (remember, 0-100) sets the probability that the rightmost bit changes state. At max, it always changes and we get a double-length sequence, where at first the original plays, followed by an inverted copy. Any fader value in between randomly flips a bit, creating new trigger patterns constantly. |

## Experiments
Here are some ideas on how to modify this patch:
- Decouple the melody generation from the clock / Script 3 by placing `IF FB 3: CV 1 N.B RND 5` into an empty Script and calling that however you feel like. 
- Instead of using `X B10110100` to define a sequence, you can use `X RND 255` to create a random 8-step sequence, or `Y RRND -32768 32767` for a 16-step one.
- If you assign `PROB FB 4: X BTOG X 0` to a CV input (scaled to 0-100), and map the value of `X` to a useful voltage range, you pretty much have a makeshift turing machine. 

And a little challenge:
There is a slight flaw in my logic. What happens when you move the `IF NE BGET X 0 A: TR.P 2` line (plus the `ELSE` one) before `X LSH X 1` and how would you fix that?

## Outro
This one was a bit tough at first, binary, reverse binary and all the shifting and converting to decimal is quite something. But it's fun and I sure learned something new :D
I'd love to hear what you're thinking of this patch and what you do with it if you're replicating it. You can join my [Discord Server](https://glnnk.art/discord) for support or tag / message me on [Instagram](https://instagram.com/glnnk.art). I'll append all links to your jams here.
You can [Buy me a coffee](https://www.paypal.com/paypalme/finnkullrich) if you've found my work helpful :)
