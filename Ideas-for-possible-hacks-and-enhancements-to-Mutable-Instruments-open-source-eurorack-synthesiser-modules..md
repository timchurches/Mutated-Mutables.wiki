Note: the moral rights of the persons named below are asserted over the ideas recorded here - please respect this by clearly and prominently attributing any use of the ideas recorded here to the person who is responsible for them.

## Braids/Bees-in-the-Trees

Ideas for version 4, perhaps?

* _Some of the parameters in Bees-in-the-Trees have ranges of 0 to 250, and some 0 to 127. I did have some vague plans to rationalise that and make them all 0 to 127, or all 0 to 250, at least in the user interface. However, some use steps of 5, others use steps of 1, in order to provide very fine resolution. Those steps may need to be tweaked to minimise the need for encoder twisting, while retaining adequately fine control over critical parameters (pitch modulation and LFO rates in particular)._ No, shelved, not needed, have standardised on 0 to 127 for most things.

* _FMCV external control over just the decay part of envelopes._ Done in v3.5!

* _It would be great to add a constrain-to-scales scales capability, similar to the one in Yarns or in the Shruthi and Ambika, to the pitch quantisation facility. However, such a feature requires various look-up tables, and there is just not enough flash storage space remaining - the firmware is almost at maximum size as it is._ Done in v3.7!

* _Alternatively, it might be possible to add a simple step sequencer to Braids, like the ones in the Anushri and in Yarns. However, there may not be enough room, and I am very reluctant to remove any more features or oscillator models from Bees-in-the-Trees to  accomodate it. Braids-with-built-in-sequencer might need to be a separate set of modifications resulting in different firmware yet again. NOTE: have already added a meta-sequencer, but a full step sequencer would be nifty, subsuming the meta-sequencer._ Done in v3.3, I think.

* _The meta-sequencer in Bees-in-the-Trees is quite useful, but currently only permits a sequence of 2 parameters: the oscillator model and the step length (in trigger pulses). What if each step in the meta-sequence comprised the entire set of parameters? Then each step would effectually be a "preset" for all Bees-in-Trees settings, and could be used as such, as well as as a step in the meta-sequencer. It would make sense to add pitch to the parameters, turning it into a fully-fledged sequencer. And each set of settings could contain a different sequence, so that effectively sequencers would be chained. All this would require using the entire 1024 byte page set aside for multiple copies of the settings. A downside would be that there would be more writes to the same location, and thus more flash "wear". But this could be counteracted by making saves to flash explicit, rather than automatic whenever you return from the WAVE menu._ Partially implemented - there is now a parameter setting for each meta-sequencer step.

* Add a strummed chord mode for the PLUK model - an internal version of the idea illustrated [here](https://soundcloud.com/bennelong-bicyclist/strumming-braids), which was done by staggering three notes in quick succession in the DAW.

* I am intrigued by comments made by Olivier, somewhere or other, that an STM32F4 chip, as used in Clouds, Elements and Streams, could run at least two instances of a naïve port of the existing integer maths Braids code, and that four or more instances might be possible if the oscillator code were converted to floating point in order to take advantage of the Cortex M4 FPU. A collaborative effort to create such a HyperBraids would be an interesting and fun project. My rudimentary knowledge of electronics and electrical engineering is insufficient to design the hardware required for such a beast, but I could contribute to the overall design and to re-writing the firmware code. One way to really understand how some body of code works – such as Olivier’s code for the various oscillator models in Braids – is to try to re-write it. If anyone is interested in collaborating on such a project – purely on an open-source, non-commercial and relaxed-timeframe basis – please drop me a line. Maybe it could be called Plaît?

***

## Frames

An idea from pwranml on the MI forum - see http://mutable-instruments.net/forum/discussion/6533/frames-seq-switch-as-matrix-sequencer-firmware-suggestion

>I’ve been using frames paired with an a-151 to act as a 4x4 (16 step) matrix sequencer recently. eg: http://instagram.com/p/xfG3zrAHpj/

>This is done by sending the 4 outs from frames into the switch and putting frames in “sequencer mode” with the +10v on. Sending the output of the switch into a quantizer the switch trigger becomes (in rene terms) the x input. I then make 4 different frames and “frame” input becomes the y input.

>I’m planning a performance case where this will be my main sequencer: http://cdn.modulargrid.de/img/racks/modulargrid_143041.jpg

>It seems to me like one of the best options regarding small hp footprint, navigable interface, and functionality. It can obviously turn into a 4x8 matrix (or 4x64 though 256 steps is kinda ridiculous). Also it gets pretty great when sending lfos, egs, random voltages or whatever into one or two of the frame channels then attenuating them differently per step. Especially when using the disting quantizer where the B output becomes a sort of combined x+y gate for eg & vca.

>ANYWAY the only thing I’m not totally hype on yet is the fact that it gets pretty tricky to change the sequence once you’re in sequencer mode. When I hear one note that I’d like to be different, I can see exactly where it is but it’s hard to get to it to change it. I usually exit out of sequencer mode and change it real quick but I often fuck up somehow or another and change a different note in the process.

>I’d love it if whatever frame it was currently at in the sequence correlated to the knobs (obviously only changing when touched though). That way I could just turn the modulation knob down so that it stops changing and then fine tune those four notes.

>Someone also made a sweet video with their version of the patch: https://www.youtube.com/watch?v=yGtCkb_dFIk&x-yt-ts=1422579428&x-yt-cl=85114404

***

An idea from Steven Crichton:

>The other Frames thing I had had in mind now I have one and can play with it was a poor man’s harmonic oscillator.. Like the Verbos one (that I so close to getting) 

>As we know v/oct control is already kinda there and so is an ability to have the separate outs for oscillation. So maybe have the Pots as a harmonic offsets, the main dial a simple wave shaper. The pots could have stepping through the throw to constrain to set intervals. 

>Then as per the verbos sweep an lfo would be able to be used to sweep the levels of the harmonics across the grid. Maybe the 2 buttons could be octave shifts against the root? 

Tim Churches' thoughts on that:

>That's not a bad idea! However, the I/O on Frames is quite limited.  In the current LFO mode, the Frame CV input isn't exactly 1V/oct, so some sort of calibration facility would be needed in software - might be doable. If the LFO mode can then be made to cover more of the audio spectrum, then I'd be very happy with just that - it is actually a very interesting wave shaper oscillator. But it may also be possible to take, say, the extended wavetables from Sheep, and load them into Frames, but have it run four instances of them (like the WTx4 mode in Braids). So the big knob/frame CV would control pitch at 1V/oct, the first three knobs in the top row control wavetable position and wave shaping, and the last knobs controls the chord played as it does in WTx4 mode in Braids. The main difference from WTx4 mode in Braids and from Sheep would be that is that you would have separate outputs for each of the 4 oscillators in the chord. However, it may be that the DAC can't keep up with that, or the CPU can't send data fast enough to the DAC, since Frames wasn't really designed for audio rates. The bandwidth to the DAC would need to be 4 times greater than it is in Braids or Tides. That may be why the existing LFO quadrature mode in Frames is limited to low audio rates. So the first step would be to try to lift its range into the more of the audio spectrum, to check that the hardware can cope.

***
Another idea from Steven Crichton:
> Frames harmoniser mode.

> CV in on the FM is then output across the 4 outputs with 3 shifts controlled by the 4 cv knobs. oct -, 3rd, 4th, 5th, down then the same up. The first the input CV is then a simple attenuator. 
The main big controller sets the root key. Indicated by the colour to the root key.

> Red C Blue D etc.

> This is borrowed mainly in layout from a digitec harmony man pedal i use a lot, just instead of audio processing it’s cv.

> As discussed quickly with BennelongBicyclist previously another idea was a mini Verbos harmonic osc.

> The issues of Frames only having 1 cv in would mean that realistically this would be a 4 partials solution. The first cv controller could be an lfo speed control for the sweep. across the root and the three partials.

***

Another idea from Tim Churches:

>The other idea I had was a Shepard-Risset (barber pole) tone generator. May not be very useful, but could be fun.

>Of course, you can do Shepard tones now with a pair of Frames and four oscillators, if you can get the Frames to sync their LFO mode frequencies exactly. Hmmm, must try that.

***

C14ru5 on the MI Forum asks:
> Looking at Frames, it has four inputs and a mix output… that gives me a thought:

> Would it be possible to use Frames as a vector mixer, where the mixed signal remains more or less at a constant perceived amplitude compared to each individual input signal, and where panning can be done across two axes?

> I guess that with the channel response curves set to exponential and not linear, and with some careful amplitude settings for each input on every keyframe, it should at least be possible to manually approximate a typical vector mixer swirl pattern that we know from synths like the Prophet VS and Wavestation. Correct? But I fear that it could be a bit complicated to set up, and maybe it would be a better idea to save some more cash for a Planar…

BennelongBicyclist muses:
> Do you mean that you have 4 separate signal sources, that notionally lie at the corners of a square. Each signal is fed into a Frames input. As the Frame knob.CV is advanced, the four signals are mixed down to one signal in a manner that simulates what someone following an arbitrary path across that square plane? So the path could be a circle, and advancing the Frames knob would progress the listener around that circle? With three inputs, the path would be a triangle, and with two inputs, just a line, which is just stereo panning. Of course, other more complex paths would be possible. Is that the idea? If so, that could be done in the Frames software. Is it a useful technique? Can you point to any handy examples of what you are thinking of on YouTube or SoundCloud?

***
### ASR

An idea from Tim Churches:

Another idea for Frames, inspired by analogue shift registers like [this](http://www.cgs.synth.net/modules/cgs34_asr.html).

The idea would be that Frames continuously samples the voltage on its Frames CV input (and thus the big knob position), and records a new CV each time the CV on the Frames input changes (with some hysteresis or minimum delta so it doesn't just capture noise or ADC jitter), together with the real time that change occurred. Thus each CV change is captured as a pair of numbers: the CV level value, and the count of internal clock ticks (one per millisecond, I think) since the last CV change (i.e. the duration). Not sure how many CV changes it could store, but let's just say, for the sake of illustration, 512 changes, comprising two 16-bit values, one for CV, one for clock ticks, which in total  would occupy 16k in SRAM, before being written to flash, perhaps. Thus in playback mode, the sequence of CVs, with the correct real-time duration for each CV, is sent to output 1 (by modulating the 5V or 10V fixed reference).  A delayed version of the same timed CV sequence could be sent to outputs 2, 3 and 4, with the delay time set by the knob corresponding to each output. Or the knobs could control the degree to which the sequence playback is sped up or slowed down on each output. Or shifted up or down. By why stop at one CV sequence? You could record four different sequences, and play back each one on each of the four output channels. Of course, a CV sequence doesn't have to be a series of v/octave note CVs played on a keyboard, it could be a series of CV knob twiddles and wiggles, or it could be a trigger or gate pulse train. 

Thus, Frames might be able to be converted into something like [this](http://www.modcan.com/emodules/cvrecord.html), but with 4 instead of 2 channels, but also without the CV control of loop start and end etc. But CV control of playback speed might be possible. I think this would need to be alternative firmware, completely replacing the factory Frames firmware, as Sheep replaces Tides, rather than an extension to existing Frames capabilities. I am sure I have overlooked some vital point that may be a showstopper, though.

Ah, but see also the [Synthesis Technologies E102](https://www.modulargrid.net/e/synthesis-technology-e102-quad-temporal-shifter), and also [this thread on MW](https://www.muffwiggler.com/forum/viewtopic.php?t=72819&start=all&postdays=0&postorder=asc).
***

Another idea from Tim Churches, but not a very good one:

Another idea for Frames: a hyper cubic sequencer. The MakeNoise René sequencer uses X and Y clock inputs or CV inputs to step or sweep across the x-axis and y-axis of a 4 by 4 grid of CVs. But what about a 4 by 4 by 4 by 4 hypercube? If implemented on a Frames, then the four knob parameters (each quantised to 0 to 3) would specify a CV value in the hypercube. Not very useful. But three values would specify a vector of four values in the hypercube, which could then be output on the 4 CV outputs. A set of three internal LFOs (quantised to just 0 to 3, so really just counters) would sweep or loop across each of three dimension of the hypercube. Programming 256 CVs via the Frames knob interface would be very tedious, so they would probably have to be pre-specified. 

OK, that's all very cute, but unlikely to be that useful musically, and it involves some mental gymnastics to visualise vectors in 4 dimensional space. So, no, not a great idea.

***

***

Reality check:

 pichenettespichenettes 8:09PM
Frames’ is not really designed for producing pitch CVs.

 BennelongBicyclistBennelongBicyclist 8:28PM Edit
Aren’t the DACs 12-bit resolution, and there is a linearisation LUT for the VCA? Not fantastic resolution, but possibly good enough?

 pichenettespichenettes 9:01PM
12-bit with an exponential law (which means more like 8 bit in the top of the range).

For pitch control application you want something that will exactly hit 2.00V, not 2.01V… So you’d have to create calibration tables… and then you’ll get bitten by the 2164 temperature dependency.

 BennelongBicyclistBennelongBicyclist 9:37PM Edit
Hmmm, OK, thanks. That advice may have saved a lot of fruitless effort…

Post-postscript: *However*, the CV resolution of Frames outputs is easily good enough to produce musical notes if used with a CV quantiser, or with an oscillator that has built-in quantisation, such as Braids.

***

Time Churches: Study the [MakeNoise RXMX](http://www.makenoisemusic.com/RxMx.html) and try to emulate some capabilities?

Further thoughts on this by Tim Churches: For Frames, implementing a 4 channel version of "this":https://www.youtube.com/watch?v=jXzqw2hNYFA (the MakeNoise RxMx module) (minus the low-pass gates, but perhaps with envelopes) seems like low-hanging fruit. It may be possible to borrow the vactrol code from Streams (which also uses an STM32F1 MPU, like Frames) to implement "pingable" envelopes in Frames, either as part of a MakeNoise RxMx implementation, or separately (or both). 

Frames could provide 4 pingable envelopes, sharing a single trigger or strike input, but each with an adjustable delay. The big knob could vary the shape of the pinged vectorial envelope, as on Streams. 

***

Soundwave106:

From my first glance, the best way to understand the Frames UI is that the UI processing and input / output are separated. The UI (as represented by UI::Poll()) is called by a timer class specifically designed for interrupts.. This is a separate loop from the main loop and can handle LED and reading inputs without impacting the overall system (if you put things on the same loop, what often happens is that the fast processing can't happen because the system is spending all its time doing the relatively slow input reading and LED setting operations!). 

So you really don't have to worry about anything at ui::Poll(). That does read the knobs, but it merely *queues* the knob read events for processing. 

The actual value setting would be done in the main routine, in ui.DoEvents() I believe. This in turn should call OnPotChanged, which *should* call (on UI_MODE_NORMAL which is the normal case): 


if (active_keyframe_ != -1) { 
Keyframe* k = keyframer_->mutable_keyframe(active_keyframe_); 
k->values[e.control_id] = e.data; 
} else { 
keyframer_->set_immediate(e.control_id, e.data); 
} 

for all 4 switch cases. 

The problem I see is that the sequencer_step is snuggly tucked into frames.cc main loop. Now, that variable called active_keyframe_ in ui.cc is *very* intriguing. Maybe setting that to sequencer_step in the UI is enough. I doubt it, though, because any FindNearestKeyFrame() call is going to override that value, and that's called a bundle. 

So I think you are going to have to create a variable in ui.cc / ui.h, something like active_sequencer_keyframe or something, which like sequencer_step in frames.cc starts at -1 (probably safer than starting at 0 and assuming data exists). Then, in frames.cc's ui.sequencer_mode() loop, make sure to pass sequencer_step to ui.active_sequencer_frame. Then in OnPotChanged, make a special if then branch for sequencer mode which basically handles active_sequencer_keyframe like that active_keyframe code in OnPotChanged (eg, directly setting the indexed mutable_keyframe value). 

Note that this won't affect the SyncWithPots() routine which seems to read immediate values for initialization purposes. My guess is for the purposes of what people want, you don't need to mess with that.

***

## Peaks

Only about half the flash storage space is currently used...

* expand the Easter egg so it plays back from a much larger WAV file? The WAV file would still be static, though.
* port the Grids code to Peaks, so that it implements 2 of the 3 channels in Grids (maybe selectable), but instead of outputting triggers, as Grids does, output actual drum/percussion sounds. It may even be possible to multiplex all three channels of Grids into the two channels on Peaks.

***

Ideas for Peaks from Steven Crichton on the MI forum:

one thing I had thought about was a swinging clock. There seems to be little in the eurorack way to introduce a swing to a clock without a lot of work. Currently I use an iphone app or an external sequencer.

The trigger could be used to translate a swing, then you could also have a hold and scale intervals into it in 4 pot mode.

1: swing +- (sensible amounts like +- 15)

2: pulse rests, as in scale the rest into the detected gate length: — — — — > – – – – (great for hats from envelope less modules like tides etc)

3: proportion of every 1/4th gate against the 4 1:1 > 4 un-proportional in the swing.

4: clock division. ( I use a channel on maths for this as it seems like clock dividers are very expensive in relative terms ) This super secret mode would mean both outs are controlled by the one 4 channel mode. so you can get boom chika chika chicka boom with a peaks and 2 vco’s.

Actually now I think about it this plus 3 more simple things utilising the 2 outs as a single master strip … Memory wise, possible? Peaks isn’t at breaking point like braids in terms of the footprint left is it?

If not, BennelongBicyclist .. I think I have a plan as to what to start playing with.

Peaks mode other.

1: swing clock mode
2: dual noise which can be quanta clocked or random with a pseudo filter for the random.
3: fighting clocks. master clock mode. (why use a VCO as a clock!) think a digital wogglebug of sorts nice clean output and 1 with influence against it by the 2 triggers.
4: dual clock divider. uses 1 in. second can be used to POP a division up and down to to the secondary value set to create a weird rhythmical messes.

I’d be happy to loose the sample and the morse code gen for these. Mainly because I could then remove theanalog solutions lfo I have for nothing other than a master clock at last.

***
Another idea for Peaks from Steve Crichton: open/closed hi-hats.
***

Tim Churches thoughts on this:

Watch [this video](https://www.youtube.com/watch?v=4mJXkAzvuoo) carefully and implement as many of it's features as is possible given the Peaks hardware.

***


Flocked from MI forum:

Peaks

* Bouncing ball (is already included in source code)
  * Interface idea: It could simply appear as fifth mode after the drum mode, reflected via two flashing mode LEDs. Edit: done in Dead Man's Catch v0.2
* Additional drums from Braids (I think many of braids modes would work great as one shot drum sounds)
  * Parameter: Pitch, envelope shape (AD), timbre and colour

***

Look at these suggestions for ADR mode from Olivier: [http://mutable-instruments.net/forum/discussion/5852/peaks-source-code-released#Item_14](http://mutable-instruments.net/forum/discussion/5852/peaks-source-code-released#Item_14)

Also, think about porting the Vactrol code from Streams.

***

Tim C: wrt the discussion about in the Frames section about the MakeNoise Rene, replace the Easter egg with a new Cartesian sequencer mode. Thus, why not make the Peaks 4 step sequencer into a 16-step Cartesian square sequencer? Each of the 4 notes in each of 4 rows is set by the 4 pots. The current row being edited is indicated by the 4 vertical LEDs. The lower button advances the row by one. A trigger on TRIG1 advances the sequencer position by one column, and a trigger on TRIG2 advances it by one row (or v-v). OUT1 is the CV out, and OUT2 is envelope out, which is fired every time a trigger is received on either TRIG1 or TRIG2. In envelope mode, the envelope params can be set for each of the 16 sequencer steps - the params are A, D, R and V(elocity/Volume).

A Grids could drive the TRIG1 and TRIG2 inputs, a any clock with a variable clock divider. Actually, clock dividers could be built-in too. And instead of outputting CV and envelope, OUT1 and OUT2 could output pitched voices (that might be feasible).

***
MAR71N on the MW forum wrote:

I think there is a lot of possibilities of modification/add to make with this little module especially too get round the stasis of certain modes, i was thinking about something like making the ADSR an ASR or AR and making the 3de and 4th pot randoms length parameters ( one for A and the other for D ), i don't know. 

And extension of that idea by Flohr on the MW forum:

I think a simple AR would be sick. Knobs: 1 Rise 2 Fall 3 Exp/Lin/Log 4 Random length. 

For the randomness maybe it's sweepable between rise/fall/both. Personally I'd only really need fall time randomization. But I could see a way to implement all 3 that made sense.

***

Tim Churches:

Speaking of Streams, given that Peaks is dual channel, some more dual-channel functions would make sense. The Easter egg numbers station is the only one so far. The Lorenz attractor from Streams is an obvious candidate, but I can think of some others…

***

How about random (or better, semi-random) drums on each channel? A bit like this: http://community.axoloti.com/t/percussion-generator-with-random/188

## Branches

Branches 
Flocked from MI forum:

I think it’s currently a bit limited for a 100€ module and a great platform for first programming steps into modular world)

* Additional voltage controllable trigger delay
* Additional voltage controllable clock dividier + multiplier
* Mini Grids (the remaining flash memory is probably not enough)
* Knobs/CV inputs control MAP X/MAP Y
  * Trigger in
  * Outputs (without fill rate, etc.)
  * Some other mini pattern generator

***

## Streams

Flocked from MI forum:

* Additional ADSR mode in twins mode

***

### 

## Yarns

Flocked from MI forum:

* "Pamelas Workout" mode
  * 8 trigger outputs with selectable clock division/multiplication, swing, etc.

###

## Clouds

Flocked from MI forum:

* Additional „Reverb“ mode with CV/knob for high/low-frequency damping, diffusion granularity, drey/wet and room size. (olivier mentioned that the integrated reverb code already supports all these parameters)

###

## Ultrabeige Ornament + Crime


O+C is a much better platform than Frames for this:
![](http://mutable-instruments.net/forum/uploads/FileUpload/9d/5b6619fb38921669f31d1977ce0917.png)

It is a forthcoming module from "Noise Engineering":http://www.noiseengineering.us, and it appears to implement gate/trigger-driven walk around a ["neo-Riemann chord triad Tonnetz toroidal surface"](https://en.wikipedia.org/wiki/Neo-Riemannian_theory).

Thus, Frames could be programmed to emit CVs for triads on outputs 1 to 3, with 4 providing an additional parameters (gain, expression, gate maybe). A frame set or frame sequence would be a particular walk across the surface of this neo-Riemann Tonnetz, with steps constrained by the Riemann dihedral operations. Of course, you could do that right now with Frames, but the set-up would be very tedious indeed. My idea would be to have the Tonnetz already stored in Frames, with the four knobs specifying one of the Riemann transformations for each frame in the frame set. Thus, without knowing any music theory, the user could set up a series of chord progressions that might actually sound nice, or at least interesting. I'm pretty sure that is the idea behind the Noise Engineering Tonnetz Sequent module shown above.

See also: http://www-personal.umd.umich.edu/~tmfiore/1/mathmusiccolloquiumslides.pdf