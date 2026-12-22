# Harmonikit

* **Speaker: Rich Hickey**
* **Conference: [Clojure/Conj 2013](http://clojure-conj.org) - Nov 2013**
* **Video: [https://www.youtube.com/watch?v=bhkdyCPYgLs](https://www.youtube.com/watch?v=bhkdyCPYgLs)**


[Time 0:00:04]

```
slide title: Harmonikit

Rich Hickey
```

[Audience applause]

[Time 0:00:08]

```
slide title: What is it?

+ A kit for building Harmonikit   [ this line is struck through ]

+ An additive synthesizer built in Clojure

  using Supercollider, overtone and core.async

+ Work in progress

+ Open source, on GitHub
```

I made a major scheduling error by going after Will and Nada, because
I forgot how entertaining they were.  Explaining how, when you have a
problem understanding a paper, you just need to take out core.logic,
and then you have two problems.

[Audience laughter]

So they asked me, "When do you want to have your keynote this year?"
And I said, "I do not want to have a keynote.  I never get to have any
fun.  I have to do these keynotes.  I have to try to think of
something profound sounding to say.  And it is just a lot of work, and
it is incredibly stressful and everything else."

So instead, I decided to pursue this little hobby project that I had
no time to work on, using this device that did not come out until
November 1st, and a whole bunch of software I had never tried.

So the first question really is: what is Harmonikit?  And there was a
good chance that by today, Harmonikit would have been a bunch of
random bits that may eventually become Harmonikit.  But I got lucky
and had a ton of plane time, and actually made something that makes
something.

So what Harmonikit is, is an additive synthesizer for Clojure, written
in Clojure, using SuperCollider via Overtone, and core.async.  So no
dating program, sorry.

It is work in progress, but it is open source, and it is on GitHub
right now, if I push the right shiny button.  But do not go look at
that.  Look at this, and you can look at that later.

[Time 0:01:50]

```
slide title: Additive Synthesis

+ The production of complex sounds via the summation of time-varying
  sine waves

+ A rendering technique for Fourier transforms

  + Not Harmonikit

+ A simple model for harmonic instruments

  + Goal is naturalistic, not emulative
```

So what is additive synthesis?  Basically it is making sounds by
adding together sine waves.  And in particular, making complex sounds,
and sounds that have pitch, via that method.

But you can use additive synthesis for other purposes.  In particular,
you can use Fourier analysis to produce time and frequency split data
about sound, and then use additive synthesis as a way of
resynthesizing.  That is not what Harmonikit is about at all.  So that
is not an aspiration of Harmonikit, and that is not what it is going
to do.

Instead, in the history of synthesis, additive synthesis was one of
the earliest techniques for models, for doing synthesis via modeling.
And it is an interesting model for harmonic instruments.  So a
harmonic instrument is something like a guitar, or a wind instrument,
or a trumpet, or a piano, or something like that, that produces tones
that generally have a bunch of partials at the harmonic intervals,
which would be whole number multiples of the fundamentals.

So it is a fundamental note, then two times that is an octave up, that
is the next harmonic.  Three times the fundamental is an octave and a
fifth.  Four times is two octaves, et cetera, et cetera, et cetera.
And it ends up that you can reproduce any harmonic sound by using only
harmonic partials.  And so additive synthesis that is trying to
emulate harmonic sounds does it via that technique.  You also need
some other things in order to have it be realistic.

But the goal of Harmonikit is to make something that produces
naturalistic sounds, but not necessarily emulative sounds.  Because we
have a lot of ways to emulate sounds, including that resynthesis
technique.  There is spectral synthesis now.  There is also straight
sampling, right?  You want to reproduce an oboe, just record a whole
bunch of oboe notes and play them back.  But we want to make something
that is evocative of that.

[Time 0:03:51]

```
slide title: The Problems

+ Computation

  + No longer a problem

+ Lots of parameters (hundreds or thousands)

  + Problem for sound design and control

+ Commercial implementations

  + Camel Alchemy, NI Razor
```

So it ends up that this is an old technique.  And it used to be
something that maybe you could do offline or whatnot, but it was
computationally intractable to do in real time.  That is definitely
not a problem any more.  We can do this easily with computers today.

The other problem, though, with additive synthesis traditionally has
been that there is just a ton of parameters, right?  To reproduce a
harmonic sound with any kind of fidelity requires dozens, if not a
hundred or more harmonics, that many sine waves.  And what you are
trying to do is have sine waves that vary at least in amplitude over
time, if not in pitch.  So there is a whole bunch of settings you
would make.

Typically, if you were to do a Fourier analysis, you would say this
sine wave has this envelope, and this other sine wave has that
envelope, and another one has that.  And so all those envelopes, and
all their breakpoints, times all those harmonics, would be all the
parameters.  And this is just something that is unwieldy.  I want to
make a sound that sounds like this, and you are like, "Okay, go to
harmonic 17, and set breakpoint 42 a little bit lower, and it sounds
like a trumpet."  That is hard.

So it is traditionally been a very difficult problem.  There are a
couple of commercial additive synthesizers right now that take on this
problem in different ways.  One is Alchemy, and Alchemy is
fundamentally in the resynthesis camp.  They do a very good job of
resynthesis.  They produce arbitrarily complex envelopes with
breakpoints.  They do breakpoint reduction, which allows you to look
at any one harmonic and say, "Do not show me 46 breakpoints.  Show me
the six most important ones."  But the breakpoints from one harmonic
to another do not co-align.  So every harmonic is its own story, and
it is still a ton of parameters.  So mostly there, what you would do
is do some generic transform in the time domain, and then resynthesize
it.  And you can do some kinds of transformations that way, but not
most of them.

And then Razor, Native Instruments Razor, is another one, that sort of
says, "Well, you know, additive synthesis is really cool, but the only
thing people really understand is subtractive synthesis", which is a
technique whereby you start with a sound with a lot of harmonics, and
use filters to reduce it.  And they basically give you controls that
are like that, that just basically reduce or boost high harmonics,
with the same style of control, that is tractable, that subtractive
synthesis does.

[Time 0:06:14]

```
slide title: Other Objectives

+ Human tractable parameter and control set

  + Yet amenable to analytic generation

+ Expressiveness

+ Explore core.async for control

+ Fit parameter set to touch UI

  + Using OSC and TouchOSC or Lemur
```

So what we are trying to do here is do something that is new in that
area, which is to have a human tractable parameter set, and therefore
a control set, both for trying to establish the initial sound, the
patch, and while you are performing, having parameters that you can
manipulate that perform useful modifications of the sound.

Yet I would like it to be amenable to analytic generation later.  That
is to say, to take those same kinds of Fourier techniques, perform an
analysis, but instead of creating an arbitrary set of envelopes for an
arbitrary set of harmonics, to yield parameters for this model.
Because this model is tractable for humans to manipulate later, that
would be a magic recipe.  I have not implemented all of that, but that
is the idea.

So we are trying for expressiveness in performance.  In particular, I
want to be able to work with devices that allow you to convey energy,
right?  We have seen maybe some demos of Overtone using Monome, and
some of these other controllers that are like switches.  No matter
how, you can move your body around all you want, but it is on or off.
It is not doing anything different.

But there are a ton of controllers, like this bad boy, that are
incredibly expressive.  They record how hard you hit, you can wiggle
them after the fact, you can squeeze them.  So those are the kinds of
controls that virtuosic performers need to be expressive.  So that is
what we are trying to do, is route that control to the model.

Other things I wanted to explore in doing this were to look at
core.async for control.  Right now in Overtone, there are very
traditional kind of event-y models for receiving OSC communication and
MIDI communication.  And they have the same kinds of problems that all
eventing models have, the kinds of problems core.async was meant to
address.

So one of the other experiments of this project was to go and say:
could we help out Overtone by starting to use core.async there, and
demonstrating how to route MIDI and other controller data with
core.async, for which it is a fantastic fit?

And the last thing I wanted to try was to do something with one of
these.  I have never actually owned an iPad.  I just bought this iPad
Air whenever it came out, on the first.  But the vision was: all these
controls, you need physical manipulation capability, so we will use a
touchscreen to do that.  And there are a couple of techniques for
doing that, pieces of software to help that.  So that is what we did.

[Time 0:08:44]

```
slide title: Supercollider

+ James McCartney et al

+ Real-time client/server synthesis platform

+ scsynth

  + Server engine renders graph of UGens

  + Audio and control rate streaming computation

+ sclang - OO lang for defining graphs
```

So to give you some background on the pieces.  The thing that actually
makes the sound is this fantastic engine called SuperCollider.  It is
what is underneath Overtone.  And it is a client-server platform,
where the server basically manipulates a graph of generators.  So you
can imagine it as a real-time graph of operators, like plus and times
and logarithmic operations, whose operands are streams of numbers at
different rates.  Some are at audio rate, so if you are listening to
samples, the audio rate would be like 44,100 samples per second.  And
others are at control rate, which would be 1/50th of that.

So that is scsynth.  That is the engine that does the hard work,
actually sends the output to the sound generation capability of the
computer.  And the other part of SuperCollider is sclang, which is
this object-oriented language for building and manipulating these
graphs.

[Time 0:09:40]

```
slide title: Open Sound Control (OSC)

+ Simple protocol

  + host port path args

+ Basic scalars

+ Some timing and bundles

+ Device control, often over UDP

+ Successor to MIDI?
```

The way sclang talks to SC server is via a new protocol, or newish
protocol, called Open Sound Control, or OSC.  And it is an extremely
simple protocol, and I really like it.  Basically you have a host and
a port, and then a path, which is arbitrary, you know, this slash
that, slash that, and then some arguments, which would be numbers,
usually floating point numbers and things like that, some basic
scalars.

There are some other things to it.  There are some timing things you
can do.  You can say, "I am sending you this message, but do not
process it for five seconds."  And some ability to bundle things.  But
that is basically it.  It is extraordinarily simple, and it is not
RPC.  It is one way, you just say blah blah.

And you can do two things with that.  You can say, "I am informing you
of things."  You can use OSC for that.  Or you could say, "I am trying
to transform you.  I can send messages to try to make you do something
different."  If you have seen the latest version of Pedestal, this
terminology will be familiar.

I mean, it has the word "sound" in it.  It really has nothing to do
with sound, but the people who invented it imagined it as a successor
to MIDI, which is the spec that goes back to the 80s for having
synthesizers talk to each other.  And it is both a protocol of what
the data is, as well as an electrical protocol for what happens over
the wires, because it is a wired protocol.  And we have had some
ability to route MIDI over USB, and eventually over wireless.  But
this is a much nicer and much more generic thing.  And you can use it
for anything, and it has been used far outside of the scope of sound.

[Time 0:11:11]

```
slide title: Overtone

+ Sam Aaron et al

+ Many things. For Harmonikit:

  + Interface to Supercollider

  + Express UGen graphs as Clojure code

  + OSC library
```

And then we have Overtone, which as we know is an awesome Clojure
library that Sam Aaron worked on with other people.  And it does a
whole lot of stuff, most of which, personally, is not really the way I
think about making music.  It supports a whole other way of making
music.

You know me and Emacs, I can not use it very well.  So I think, you
know, Emacs is one of the last things you want to have around when you
are making music.  You need Emacs for making music like you need it
for having sex.

[Audience laughter]

And for the uber geeks in the audience, just to be specific, that is
"not at all".

[Audience laughter]

[Audience applause]

And all the spouses out there can thank me later.

[Audience laughter]

But for the purposes of Harmonikit, Overtone is the primary interface
to SuperCollider.  One of the many things the guys did in Overtone was
build an engine for talking to SuperCollider that replaces the sclang.
It basically says you do not need sclang, you can use Clojure instead.
And it really does make an extension to Clojure that allows Clojure to
be a first-class language for defining these algorithmic UGen graphs,
and sending them over to the SuperCollider engine for rendering.

In addition, there is also library support in Overtone for talking
with this OSC protocol, which I used as well.  So, some great stuff in
Overtone.  That is the part that is used by Harmonikit.

[Time 0:12:46]

```
slide title: Approach

+ Master envelope

+ Sine bank with gains and optional deltas

+ Amplitude and frequency scaling

+ LFO, frequency envelope

+ Resonances and Noise

+ (Diagram)
```

Digging in a little.  First of all, how many people have ever heard of
additive synthesis, or have any idea how synthesizers work?  So most
of you do not, okay.

So the approach used here to try to solve this problem of tractability
is to have a master envelope.  And an envelope just says, you know, it
starts here, it goes up, it goes down, it goes down, it goes down, it
goes down.  So it is levels and rates over time.  And an envelope
describes a shape, a single line over time, with very few parameters.
You will say, the rate to attack is N, and that takes this much time.
The attack level may be fixed.  There will be some decay time, a
sustain level, a fade time, and a release time.  That describes the
overall shape, usually applied to amplitude.

And the idea then is to have this sine bank, which is going to have
100 different sine waves, 100 harmonics, that express their envelopes
and their gains as deltas on this master.  Which means that you get a
single small set of controls, the master envelope, that can shape the
entire thing.  And you can customize that a little bit for the
harmonics, but it is not necessary to set every breakpoint of every
harmonic.  And that is sort of the secret sauce of this model for
keeping it tractable.

So you have the ability to scale amplitude and frequency, to scale all
the parameters of the envelope via amplitude.  That means things can
get louder or softer, or take longer or less time, depending on how
loud the sound is, and/or depending on what frequency is being played.
And that is typical of natural instruments.  For instance, the
envelope of high-pitched sounds is often a lot shorter than the one of
lower-pitched sounds.  Or things may get brighter when you hit them
harder, or play them harder, than not.

[Time 0:14:37]

It also has a low frequency oscillator.  That is an oscillator that
does not run at audio rates.  It runs at rates, you know, 20 cycles
per second or less, that you use to modulate some of these other
parameters, to give you effects like vibrato.  Vibrato is the kind of
thing a cello will get, or a wind instrument will get.  And you can
hear it is like a little beating to it.  It is actually slight
fluctuation in both the amplitude and the pitch.  So you use that for
that.

It also has a frequency envelope.  Stringed instruments and other
kinds of instruments frequently will not immediately start at pitch,
even with a very good player.  You pluck a string, and it is sharp for
a little moment of time, and then flat, and it comes back up.
Modeling those kinds of details is very important for making something
that sounds natural.

In addition, it has resonance.  This is a property of the instruments
themselves.  So any instrument that has a body to it will have certain
frequencies with which the body sympathetically resonates.  So a
violin body, or guitar body, or the actual shape, the body of a
clarinet, will have certain frequencies with which it is resonant.
And it ends up that our hearing is more sensitive to resonance than
almost anything else, right?

When I talk in a single tone of voice, and I am making all these
different vowel sounds, I am not actually changing the pitch that I am
producing.  I mean, I did just say "pitch", but the rest of what I am
saying is actually pretty even.  But you can tell the difference
between all the vowels.  And the reason why you can, and the reason
why you can recognize your mother's voice, is because as you move your
mouth, and move your tongue around, and change the shape of your mouth
by speaking, you are actually moving around the formants of your head
and your vocal cavity.  And it is that that we are most sensitive to.
So modeling resonances in instruments is an extremely important part
of making sounds that are realistic.

[Time 0:16:32]

The final piece, which I have not actually gotten around to
implementing, is noise.  So most instruments are not super pure like
that.  If you play a flute, there is a little chiff to it when you
start.  If you pluck a string on an instrument, there is a thick sound
that is done there.  A bow will chiff on a string.  All these things
can be modeled via noise that is added to the harmonic stuff.

So it says I have a diagram.  Let me, whoa, and I am sideways.  There
we go.  I am just about as good at using this as any other computer.

[Time 0:17:07]

```
slide title: Harmonikit

[ Image of a data flow diagram, on the iPad:

  amp  -> +/- -> Master envelope -> Sine wave bank (1 ... 100)
  freq -> +/- -> Frequency Envelope -> Sine wave bank
  LFO  -> both of the +/- nodes

  Delay, Attack, Decay, Sustain, Fade, Release
       -> Absolute -> Master envelope
       -> Deltas   -> Sine wave bank
  Gain, Amp scaling, Freq scaling -> Sine wave bank

  Sine wave bank -> + (sum of the harmonics)
  sum -> Resonances
  sum, Resonances, Noise -> + -> out ]
```
![0:17:07 Harmonikit Signal Flow](Harmonikit/harmonikit-signal-flow.jpg)

So this is like the model of the model inside.  Fundamentally, any
sound is going to start with a specification of amplitude and
frequency.  You are going to say, "I would like to play this note,
this loud."  And that is the input to the model.

The LFO may modify that, adding, again, in a domain that makes sense.
So we are saying adding decibels to volume, or adding cents to a
representation of the pitch in octaves.  So a logarithmic thing that
allows addition and subtraction.

Then it will go through the master envelope, which is going to shape
the amplitude.  It has those parameters.  Delaying, so you might want
to wait a little bit.  Some sounds do not start until after the noise,
so there is a little noise and then the harmonic sound.  So you might
want to delay the entire envelope.  Attack is the amount of time it
takes to get to its loudest point.  Decay moves it down to its sustain
level.  Fade is the ring that would happen if you held the note.  And
release is how long the note takes to go away when you let go, or stop
blowing.  So those are the normal parameters.  And for the master
envelope, there they are expressed absolutely, right?

And then you have the sine wave bank.  There are 100 harmonics, 24 of
which give you this delta manipulation over these same parameters.
That number 24 came from: that is how many faders I can fit on the
screen, on a touch screen, and move without you, like, accidentally
hitting more than one.  So there is some, like, UI feedback to the
design of the model.

And then, similarly, there is that frequency envelope, which gets
modulated as I described, and that feeds the frequency.  So the first
harmonic is one times the frequency, the second is two, and three, and
four, and five.  And it really is just whole number multiples.  Again,
like I said, this is not for arbitrary noise effects, although I am
pretty good at making noises, and not very good at making anything
else so far.

[Time 0:19:07]

But I do not anticipate allowing you to set arbitrary pitches for the
harmonics.  It is going to remain harmonic.  The one thing we might do
is: stringed instruments, for instance, at certain tensions, will have
harmonics that are sharp.  So modeling something like that is in the
spirit of Harmonikit, but arbitrary pitches for the harmonics is not.

And then we get out of the sine wave bank, and we add them all
together.  And that plus sign over there, that is where the term
"additive synthesis" comes from.  Take all the sine waves, add them
together.

Then we feed that summation through the resonances.  And the
resonances are filters.  You can imagine them, they are just like the
body of wood in the violin.  And you put whatever pitch you have got
through it, and if it is not a resonant pitch, the body of the violin
says, "It is boring."  And if it is a resonant pitch, it says, "Whoa,
baby", and it starts wiggling around and amplifying that.  So there
are four tunable resonances that will allow you to model that aspect
of an instrument.

And then we have the noise thing.  Again, like I said, it is not
implemented, but that will get added.  So then you reintroduce the
resonance, add it to all the harmonics and the noise, and you send it
out.  Voila.  That is synthesis 101.

[Time 0:20:25]

```
slide title: Demo!

+ (Diagram)

[ Image of a magazine clipping, headed MUSIC SOFTWARE, with a
  screenshot of a synthesizer editor: "EDIT-8000 Copyright 1987
  Rich Hickey" ]

Edit-8000

Edit-8000 from Savant Audio is a graphically oriented
editor/librarian/patch creator for the Atari ST and Korg DW/EX8000
series synths.  The program allows parameters to be adjusted by moving
"faders" and "knobs" and pressing "buttons."  All waveforms and
parameters are updated in real time.
  Features include a built-in mini-sequencer, merge patches, MIDI
thru, ...
```
![0:20:25 Demo!](Harmonikit/demo.jpg)

Okay, demo.  Before I start the demo, I would just like to say that
doing this was a blast.  It took me back to my memories of a much
younger me.  And the very first piece of commercial software I wrote
was that thing, which as you could see was noted for having faders and
knobs.  And this was actually a new thing back in 1987, when I first
did it, after having taught myself C and 68000 assembly language.  So
it is fun.

Oh, I have another diagram.  Look at that.  See, touch screens are
great.  They are like computers, but they are harder to use.  You ever
notice everyone is like, they touch their screen like it might
explode?

[Time 0:21:20]

```
slide title: Harmonikit

[ Image of a component diagram, on the iPad:

  Clojure process:
    Harmonikit -> overtone -> (OSC) -> Supercollider Server
    Harmonikit <-> core.async

  Supercollider Server (on the edge of the process) -> Sound Out

  iPad: Lemur UI <-> (OSC) <-> core.async
  QuNexus Keyboard -> (OSC/MIDI, wired) -> core.async ]
```
![0:21:20 Harmonikit Components](Harmonikit/harmonikit-components.jpg)

So I have a pile of stuff here, which I can not necessarily pick up
without unplugging.  But I wanted to just explain sort of the high
level physical nature of what you are going to be seeing here.

We will start inside the process.  So inside of, I have started,
hopefully my computer has not gone to sleep, and, oh yeah, look at
that.  I hope it kept its network going.

So in the computer we have a single process, and Harmonikit is the
program that is running.  It is a Clojure process.  It has loaded
Overtone.  SuperCollider server can run either in process or out of
process.  In the case I am showing you right now, it is running in
process, mostly because that is what I got to work.  Theoretically,
everything I have done should run with it out of process, but that
might be something for us to fiddle around with during the unsession
later.

So what happens is Harmonikit has the model.  If you supply it a
frequency and a pitch, it will make a sound.  Let us make sure that
still works, and we will test our sound.  Everybody hold your ears, in
case it is too loud.

It is not loud at all.  Do we have sound?  Ah.  Could it be a little
louder?

[Plays: a test note, from Emacs]

All right, that is Harmonikit playing.  And that is playing it in the
Overtone way, which means you type something into Emacs and say "go".
It is a lot like playing the violin, except for being completely
different.

[Audience laughter]

[Time 0:23:06]

Actually, I do not want to make fun.  I mean, it is totally fine to
use Overtone the way it was intended.  And in fact, there is nothing
wrong with this either.  Overtone does all of these things, and I am
just using a slice of what it does.

So we can drive Harmonikit directly from Emacs.  It talks to Overtone.
Overtone sends OSC messages to SuperCollider server.  Even if it is
co-located, it still pretends to do the same job.  And SuperCollider
sends stuff out.

And then I have two control things.  One is this QuNexus, which is a
little MIDI device.  It is actually wired, but it is talking to a
driver that turns its MIDI into OSC.  So I am only listening to OSC
inside.  That is called cheating, because I did not get time to do a
MIDI interface, which would let it talk to anything MIDI.  I mean,
there is a sense in which OSC is supposed to be the future, but it is
not supported by a lot of devices.

By the way, this is the coolest thing ever.  Look how thin this is.
It supports MIDI, OSC, and control voltage.  You can play, like,
synthesizers from the 70s with this thing.  It is really amazing.

And Lemur, which is a piece of software for the iPad, which I will
show you in a second.  And Lemur is talking to the computer via OSC
over UDP, wirelessly.  And the wires are only to drive the monitor and
keep it powered up.

[Time 0:24:36]

[Returns to slide: Demo!]

Okay.  Oh, actual demo.  That would be good.

[Time 0:24:42]

```
slide:

[ Image of the Harmonikit control surface, in Lemur on the iPad:

  Tabs:  Gain, Amp, Freq, Delay, Attack, Decay, Sustain, Fade, Release
         each tab has 24 faders, one for each harmonic
  Under the faders: 24 on/off buttons, one for each harmonic

  LFO:         Rate, FreqScale, Ramp, AmpMod, FreqMod, Depth
  Freq:        Init, Rate, Freq, Return,
               FreqFreq, FreqAmp, RateFreq, RateAmp
  High Harms:  Taper
  Master:      Gain, Delay, Attack, Decay, Sustain, Fade, Release
  Res:         Freq, Width, Gain, for each of 4 resonances
  Patch Name ]
```
![0:24:42 Harmonikit Control Surface](Harmonikit/harmonikit-control-surface.jpg)

So this is Harmonikit.  Oh look, you can almost see that.  Okay, so
let us see if this is still talking.  No.  Yes, okay.  So we talked.

So I sent a patch from the computer into Lemur.  So Lemur essentially,
it has no sound production capability or anything else.  It is just a
bunch of controls that know what number they are set at, and if you
touch them, they send numbers back.

But we can quickly get a tour of the architecture here.  So right in
the middle is the main deal.  Let us make sure this is still talking.
Let us make sure this is still talking.  Make sure anything is still
talking.

[Plays: notes on the keyboard]

Good, okay.  So this should change the volume.

[Plays: a note, while he moves the master gain]

Great, okay.

[Time 0:25:55]

So this is the master envelope in the middle here.  Pardon my
fingerprints.  So we have gain.  We have delay, which is what is
keeping it from happening right away.  We have attack, so we can make
it slow.  So for strings sounds, you would want to take more time, and
for plinky sounds...

[Plays: notes with a slow attack, then with a fast attack]

So that is that.  We can turn that on and off.  There is also an LFO,
if I turn this back to something more sustained.

[Plays: a sustained note with vibrato]

So we hear, that is the LFO pretending to be vibrato.  And I can make
this extreme, this depth extreme, just to make it noticeable.  And to
demonstrate the frequency scaling, so there is some frequency scaling
set there that says, as you go up higher, it should be faster.  So if
I go up a couple of octaves, that is faster, right?

[Plays: a high note]

And lower.

[Plays: a low note]

Lower still.

[Plays: a lower note]

So that is that.  And you can use that to model vibrato, and you can
turn that on and off.  So that is without any vibrato.  It is very
unnatural to have that.

[Time 0:27:35]

Up top, in the center, we have the deltas.  So that is all the
harmonics.  Oh, that is actually the first 24 harmonics.  And you can
turn them on and off individually.  You will see every other harmonic
is turned off.  That is typical of a clarinet.  A clarinet does not
have all those other harmonics.  So we can turn them all on, and get
something that will seem a lot brighter and buzzier.

[Demo: turns on all 24 harmonics, and plays]

That is too bright.  So we can turn down the higher harmonics.  You
can boost a couple, to get like a nasally kind of...  Turn down some
of those.

[Demo: changes the gains of the harmonics, and plays]

I can not play and do this at the same time.  And when I am not doing
this, I also can not play.

[Plays: a short tune]

[Audience laughter]

This is not my instrument, this is just...  So we can adjust the gain
of the harmonics, and we can also have deltas for all the other
things.

[Time 0:28:38]

[Demo: opens the Amp tab, then the Freq tab]

So we can have amplitude sensitivity for the harmonics.  We can have,
oh, that is why that was not working.  So we can have frequency
sensitivity for the harmonics.

[Demo: opens the Delay tab, and raises the high harmonics]

We can adjust the delay.  So let us try this.  I will turn this down.
Anybody hear the high frequencies coming later?

[Plays: a note where the high harmonics start late]

That is pretty gross, but there are good reasons to do that.  We do
not have any right now.

[Demo: opens the Attack tab, and raises the high harmonics]

We can also make the high harmonics come in later.  There is some
tuning I need to do of these parameters in terms of the ranges.  I
literally made this work on the train yesterday, on the way here.  But
if this was more sensitive...

[Plays: notes, while he adjusts the attack]

Let us make this slow.

[Plays: a note with a slow attack]

That is going pretty slowly, but that is the path to brass sounds.
The high frequencies will come in later.  I can not actually fabricate
a brass sound.

[Time 0:29:52]

And similarly, you can have the decay vary, the sustain vary, and the
fade, and the release, per harmonic of the first 24 harmonics, and
turn them off and on, and all of that stuff.

We also have this frequency envelope I talked about.  I think it is
set to a pretty extreme setting at the moment.

[Plays: a note with an extreme frequency envelope]

It ends up, in practice, so the initial frequency is where it starts
relative to where it is supposed to be, so I can make that more
subtle.  And then where it goes to.  And we can tighten up the timing.
At this point, you can hardly hear it.

[Plays: a note with a subtle frequency envelope]

But in the context of a piece, in the context of playing a lot of
different notes, those very, very subtle things are the things that
will make it sound like music, as opposed to a machine.  So there is
all of that.

[Time 0:30:47]

And then we have the resonance, which has been on this whole time, but
I can turn it off.

[Plays: notes without resonance]

So it is pretty, there is not much body to this, right?  So I will
turn on the first resonant point, and turn the gain way up, and sweep
it, so you can hear what resonance does.

[Plays: a note, while he sweeps the first resonance]

If I could use a touchscreen.  So that is starting to feel like a
woody place.  So I will turn the gain down on that.  We will turn the
other one on, and do the same thing.  We will set the width tight, and
put it up.

[Plays: a note, while he sweeps the second resonance]

You can hear that sort of sound like "ah".  So there are certain
points you can set these formants where it starts to sound voice-like.
Because there are formants we associate with, "Oh, that is a person's
voice."  There are two in particular that, the setting of these two
formants will, you know, this is "ee", this is "ah", this is "oh",
this is "uh".

One of the things I would like to do is have more feedback to the
device about the actual specific frequency here.  So if you looked up
the formants for an instrument, and said, "Oh, I need 200 hertz", you
could find it, as opposed to, you know, wiggling around.

[Plays: a phrase, with both resonances on]

It is much more musical.  I can turn this back off again.

[Plays: the same, without resonance]

That is the path to, again, more interesting things.  And you have
four of those to play with, and just a lot of control.  I think that
is sort of all the parameters.

So the idea is, this is relatively tractable.  This is all on one
screen.  Obviously you are toggling between these, but they are all
doing the same thing.  It is eight times the same job.  And that is
essentially the inside of Harmonikit, the engine.  And I am here.
Here.  So that is the demo.

[Time 0:33:07]

```
slide title: Todo

+ Make true lib (vs interactive file)

+ Fine tune parameter ranges

+ Noise generator

+ Multitimbral

+ First-class synth, driven via channels

+ Loosen coupling to Lemur, QuNexus

+ Patches!
```

There is a lot left to do.  This is brand new stuff.  One of the
things that is not the case right now is, the code is not really even
a library.  One of the things about Overtone is it is extremely
oriented towards live performance.  So there is a lot of "use", like
use, use, use, use, use, uses everywhere.

And not only is there a lot of using, but there is a lot of using and
then, like, sucking the names into a different namespace.  So not only
is everything used, but if you take a name, and like type it in, and
press enter, and say, "I will figure out what the namespace is", it is
not the real namespace.  So it actually is quite difficult to figure
out where all these functions are.  You can see examples of use and be
like, "That is the function I want to use."  But trying to figure out
where in the namespaces it lies is tricky.

So I would love to go through and just do that, so this is a real
library, where everything is properly namespaced.  Because we are not
looking for that interactive, you know, "I only want to type one thing
so that I can play music on the computer."  We just want to make a
library.

As I said before, some of these parameter ranges could be fine-tuned,
so that the sweet spot of the range is, it maps to the controller
correctly.  There is no noise generator.  There is a design for it,
but it needs, I mean, the space on the screen for it too, but there is
no UI or engine for that.

[Time 0:34:27]

Currently it is monotimbral.  So one of the cool things about this is,
you know, Overtone is great, and you can write your own synthesizers.
A synthesizer like this is a big job.  I can attest that this is the
biggest synthesizer that has ever been made in Overtone, because
Overtone was incapable of compiling it, or sending it to
SuperCollider, without patching.

And I sent Sam the patch for the compiling part.  I will send him the
shoveling the graph over part.

But it is a lot of work, and I have talked before about the levels.
You know, if you want to make music, I do not even want to go back to
making the synthesizer again.  And a lot of synthesizer algorithms,
especially the small ones that you will see, there will be a little
bit of code, and it makes something that sounds a little bit like a
violin.  And if you want something else, you have to write another
kind of synth to make something that sounds like a clarinet.

Additive synthesis is really general.  So the effort we put into this
additive synthesizer is one that will benefit everyone, because you
really make a lot of different kinds of sounds.  And to the extent you
can, then it would be nice, for instance, to be able to play more than
one sound with the same engine at the same time.

If I have time, I can talk a little bit more about the Overtone part
of this, but it seems like, well, how many people use Overtone, or
hack Overtone, or play Overtone?  Right, so maybe the after hours
session is a better place for sort of the details of how that works,
because there were some interesting things about how this gets
implemented in Overtone.  So I want to do that.

[Time 0:36:06]

We want to make it a first class synth.  Right now there is just some
code that I am triggering.  But you would want something that is more
enduring, to send the messages to, and monitor, and load samples into,
and drive via channels.  Right now there is a bunch of code that is
sort of more specific to this Lemur software and this device than I
would like, but that is easy to do.

And finally, if you just want to be a consumer of this, you do not
want to work on the code at all, but you are a musician and you want
to play with it, I mean, making patches is just wiggling these things
around until it sounds like what you want to hear, and then saving
that.  It makes for a nice little 40 line bit of EDN.  And that is
what patches are for this synth.

So happy to have patches.  Right now there are no patches.  This is
one really bad clarinet-ish patch.  So I am happy to have people
participate just that way.  That would be fantastic.

[Time 0:37:00]

```
slide title: Analytic Generation

+ Given low note/high note x low volume/high volume samples of
  harmonic instrument

+ Fourier decompose

+ Fit to patch parameter set

+ Yielding naturalistic yet highly controllable sounds
```

I am going to talk now about three of the bigger picture ideas.  So
obviously I did not have much free time even to make this in the first
place, and I am not going to have more free time moving forward.  So
it would be great to get help, or these are just ideas I think would
be cool.

The idea is to support analytic generation.  I think that this model
can become the target of analysis.  So what you do is, well, there are
specific kinds of transforms, specific kinds of Fourier transforms,
that are really amenable to resynthesis.  If we would use one of
those, what it does is it will produce a set of arbitrary amplitude
envelopes for a set of harmonic partials, as well as a noise residual.

Given those two things, you now have like a curve fitting problem,
right?  I only have these breakpoints, right?  The model is delay,
attack, decay, sustain, fade, release.  Every harmonic has to get that
shape.  The first thing you need to do is detect the overall master
envelope, so that all the deltas are small, and then fit the
individual curves, which are arbitrary, to a set of parameters that
most closely fits them.  In which case, you are going to get something
that is not nearly as realistic as the full analysis resynthesis
stuff.  I mean, you can take those sounds, put them through that
process round trip, and not detect the difference with the source,
unless you really have great ears.

That is not the point here.  The point here is to get something that
is naturalistic, and a starting point for saying, "Well, I took a
clarinet in and did this job."  Specifically, the way to do it, or a
way to do it, is to take four samples, right?  A low note at both a
low and high amplitude, and a high note at both a low and high
amplitude.  Because we have all that frequency and amplitude scaling,
you can end up with an envelope, and settings for amplitude and
frequency scaling, that will allow you to fit it.

I am saying it because it is easy to do it like this.  It is harder to
do it with a program.  But I do believe it is possible to fit to a
parameter set.  And then the point is to get something that is driven
by this natural inspiration, even if it does not sound exactly like
it.  But then you have all these controls, which are, I think, quite
tractable, to shape it to be what you like, which is what you are
missing from the other ways to approach this.

[Time 0:39:20]

```
slide title: Higher-level Controls

+ Muting

+ Overblowing

+ Bow techniques
```

Another thing I think is particularly interesting about this,
especially given the fixed parameter set.  Again, this is the kind of
thing that is difficult if you have 100 arbitrary envelopes.  But if
you have 100 very specific envelopes, you can start modeling higher
level control things.  Like on a lot of instruments, there is some
notion of muting, right?  On a guitar, you rest your palm against the
strings when you play, and you get a different sound.  I mean, there
are ways to mute a lot of different instruments.  So having a notion
of muting, and getting a control for muting that was sort of a master
control that manipulated a set of parameters, is something that is
quite possible.  Because the other thing is, unlike Alchemy and Razor,
you have the source code of this thing.  So this is something that we
can do.

Overblowing, and the kind of alternate harmonic sets you get from
doing that on a wind instrument, are possible.  And then the bow
techniques, right?  There is a whole bunch of different bow
techniques.  And again, we are not trying to make something that
sounds like a cello.  We want to make something that is expressive
like a cello, and kind of cello-ish, in being musical like a cello is
musical, but not, I mean, we could learn to play a cello if we wanted
to do that.

[Time 0:40:33]

```
slide title: Context-sensitive articulation

+ Given context, such as prior notes, tempo velocity or pitch
  trajectories

+ Emulate legato, slurs, hammer-ons etc

+ Trigger higher order mods
```

Another area, which some of the commercial synthesizers are getting
at, but is incredibly difficult to do well in the technology they
deliver to end users, is something called context-sensitive
articulation.  So when you are playing any kind of instrument, you
have all kinds of options.  I will just talk about stringed
instruments, like violin or guitar.  If you are going to play two
notes on the same string, one of the options you have is to articulate
it twice.  So let us say I am going to play this note and then that
note on the same string, so this is just higher on the fretboard on
the same string.  I can articulate this one, and then articulate the
next one, or pluck this one and pluck that one.  Or usually, I can
pluck the first one and just lay my finger down to make the
transition.  On a guitar that would be called a hammer-on, and on a
violin it would be called a... what?  Okay.  Slur.  Oh look, it is
right on my slide.

[Audience laughter]

So it becomes really difficult to do that when you are using these
kinds of devices, right?  Because you do not have, like, a slur
button.  And maybe you are trying to play with two hands, and you have
got to use your nose, or foot, or some other thing.

But it ends up that these things follow rules and patterns.  For
instance, if you are playing really quickly, you are going to have a
lot more slurring, because you just can not articulate everything.  So
you could algorithmically figure out, at the rate these notes are
coming in, we are going to slur a lot, and automatically transition to
slur style articulation, as opposed to explicitly articulated stuff.

[Time 0:42:17]

And there are all kinds of things like this you can build models for.
For instance, on stringed instruments, there is often more than one
place to play a note.  I can play the note on this string here, or
that string there, or that string there.  So you can have a model of,
well, I mean, if your hand was here, and you need to play that note
next, you are not going to go like that.  You are going to play the
version that is nearby.  Which means if you have a model of how the
different strings sound, you can now move to the other string, and get
things that are more naturalistic that way.

So this is sort of like algorithmic context-sensitive rules that would
control these higher level parameters.  Some of the newest sample
playback engines will pick samples based around this kind of stuff.
But they all have these scripting languages that are like, you know
about scripting languages, right?  So now you would have Clojure.  So
you could write arbitrary, sophisticated things to do that, that would
perform well enough to happen in real time.  So I think that is a very
interesting area.

[Time 0:43:16]

```
slide title: Try it!

+ Github/richhickey/harmonikit

+ Unsession tonight
```

I would love for anybody who is interested in this to try it out.  It
is on [GitHub](https://github.com/richhickey/harmonikit), there.  And
there is an unsession tonight, for people who want to dig into it.
But that is it.

[Audience applause]

I think I have time for questions, if there are any.  Yeah?

[Audience member: And Lemur, is that just like a widget set, that you
can make your own UI?]

[Time 0:43:59]

[Returns to the Harmonikit control surface, on the iPad]

Yes, widget is essentially a pair of things.  Lemur, sorry.  Lemur is
a pair of things.  It is an editor that runs on your computer.  There
is also a way to edit in person on the pad.  I did not try that.  And
essentially, yeah, you drag and drop controls on a surface.  And then
for each control, you say what kind of message should it generate,
which is the path.  Again, this is OSC stuff, the path, and then the
range of values.  And so, yeah, you drag and drop the stuff, and move
it around, and pick all your colors.  And of course, that took three
times as much time as everything else.

[Audience laughter]

But yeah, it is quite good.  The other alternative is TouchOSC.  It
does not seem to be as active to me.  It is cheaper, but Lemur is $50,
and it is well worth paying for it.  The guys are doing a great job.

And Lemur is scriptable.  I did not use any scripting for this, but I
thought I might need to, so I did not want to be stuck.  It also
supports these tabs in place, which TouchOSC does not.  So I like it.
But I have not figured out a bunch of things, like how to send a
string to replace "Patch Name" with the actual patch name, and things
like that, yet.

Other questions?  Yeah?

[Time 0:45:12]

[Audience member: So the examples you have shown are synthesizing
sounds essentially from scratch.]

Yeah.

[Audience member: Is this a good fit as well for, like, piping your
guitar through here, using this as an amp modeler, or is it not a good
model?]

No, it does not do that at all.  It does not have any audio rate input
at all.  Yes?

[Audience member: some question about Lemur being available for
Android]

It is not available for Android, but TouchOSC is.  So one of the
possible growth areas for this is just to write a TouchOSC interface,
right?  That is just the edge of the system.  The model works the
same.  Currently, the thing that receives OSC messages is specific to
Lemur, but that is just a core.async map function away from mapping
Lemur to something generic.  And then we could target the same generic
thing from TouchOSC, which does run on Android.

And yeah, you can make your own interface for this, make alternative
interfaces.  I am not in love with this touchscreen.  So I have this
beautiful Livid Code controller, with actual real knobs, and push
buttons and stuff.  And the next thing I will probably do is set that
up to drive this, because that is a little more tactile.  And for some
reason, touch screens do not like me.  Yes?

[Time 0:46:30]

[Audience member: I am a fan of doing metallic sounds, which have very
unnatural...]

They are not harmonic, that is correct.  This is the wrong synth for
that, right?  Exactly, that is part of the mission for this.  This is
for harmonic sounds.  Because the problem is, when you start being
able to do anything like that, you lose the tractability.  You know,
if people had to tune these harmonics, wow, it is very difficult.

But there are not a lot of categories of sounds.  So you could make a
synth just for inharmonic, or not purely harmonic sounds, and do
bells, and ringy things, and cymbals, and things like that.  And then
you cover a whole additional area.  People have done some interesting
drum modeling, which is another thing that is not harmonic in the same
way.  So I would see them as complementary.  I would not try to make
one thing that made every sound, because it ends up making none of the
sounds really well.  Yeah?

[Time 0:47:32]

[Audience member: So, core.async.  Good things, bad things, surprises,
patterns you find yourself falling into?]

It ends up that the amount of core.async in this right now is very
small.  But already, I think the benefits are quite evident, when you
compare it to the code that is in Overtone for handling OSC and MIDI.
I mean, immediately they run into the "I have multiple callback
handlers, and they need to coordinate" kind of problem.  And all that
goes away.  Also, we have nice ways to do mappings, and routing, and
multiplexing, and merging.  So I think it is just a gigantic win for
control in this kind of environment.  And nothing about using it
surprised me at all.

[Audience laughter]

Which should not surprise you at all.  Yeah?

[Time 0:48:26]

[Audience member: Do you think the set of all the parameters is
something that is fixed, or is that something which is going to be
tweaked?]

No, I mean, the idea is to come up with a model that acts as a target.
If you saw my talk about design, composition, and performance, one of
the problems you have is, if every day the orchestra comes in
with, like, different instruments, you just can not write music.  And
so I think this, plus noise, is a well-known set of parameters.  I
mean, you have resonance modeling, you have low frequency oscillation,
you have frequency envelopes, you have a full harmonic spectrum.

And what I anticipate is having two noise generators, one for the
initial noise, and another for any sustained noise.  So for instance,
there is often an onset noise, and then something like a flute will
have an ongoing breath noise, or a bowed instrument will have an
ongoing bow noise.  So you have two noise generators.

No, the idea is to keep it simple.  Because when you do that, then you
force all, you know, again, constraint drives creativity.  You force
all that energy into patch creation.  And patches are things that,
everybody that is running the same synth can use all the patches that
everybody made.  So yeah, it is sort of like the same answer for, you
know, reader macros.

[Audience laughter]

Because it is actually the same problem, right?  If everybody is
working in a different language, and you can not
share the patches, or the programs.  Other questions?  Yeah?

[Time 0:50:07]

[Audience member: some question about moving between presets]

Moving between presets?  Yeah, so once it is multitimbral, then a
possible target is what patch to use.  So you could load in a set of
patches, and via remote control switch between patches.

And the other growth area, which I did not mention there, is there are
a lot more controls available on this.  And usually in synthesis, you
end up with something that is called matrix modulation, which
basically says, these are all the modulatable things, these are all
the modulation sources, and you can arbitrarily route any one to any
other.  And I think core.async is going to be a great tool to use to
make a matrix modulation thing, which I think would be very powerful.

Then you encounter a new device that has a whammy bar, or an XY
control, or a ribbon controller on it.  There are breath controllers.
There are a lot of really cool controllers.  It is definitely my
intention that this support dynamic control well, and that these
parameters would be targetable by that.

Other questions?

[Time 0:51:12]

[Audience member: When you say monotimbral, do you mean one note at a
time?]

No, no, it does two notes at a time right now.  Except when my
computer is asleep, or they turn the volume down.  One or the other.
Come on, baby.  "Too loud."  It is saying it is too loud.  There we
go.

[Plays: several notes at the same time]

Plays more than one note now.  So multitimbral is more than one sound,
timbre, more than one sound at a time.  So you could load up a cello
sound, and a violin sound, and a viola sound, and make a little trio.
That would be the idea.

[Time 0:51:55]

[Audience member: I am curious about the dynamic interface thing that
you were just talking about, because I could not help but notice that
the very first piece of commercial software you wrote had like knobs
and sliders on the screen.  And so I am curious, beyond breath
controllers, what have you thought about for alternative interfaces to
play an instrument like this?]

Oh, but that is not for me.  I mean, there are a gazillion things that
already generate modulation.  There are pedals, there are electric
violins, there are breath controllers that have all the keys of a wind
instrument in the same order.  There are ribbon controllers, there are
XY pads, there are joysticks.  There is MIDI everything.  So I would
not invent anything there.  I would just say, you pick your
controller, and we will map it.  Yeah?

[Audience member: Are you a guitarist?]

I am.  I can not do anything with this.

[Audience member: inaudible comment about a MIDI guitar]

Yeah, I know, I have a MIDI guitar.  I can play this, sure.

[Audience member: inaudible question about guitar synthesizers]

[Time 0:53:15]

Yeah, most of those things map to standard -- I will show you a little
bit of code, because we have five minutes -- most of those things map
to standard MIDI controller numbers.  So even though it is a guitar,
it is still mapping the whammy bar, or the amount of string bend, to
standard controls, like pitch bend and modulation wheel.  Which are,
you basically say, "I respond to modulation wheel", and there are six
different controllers, with very different shapes, that generate
modulation wheel output.

[Audience member: inaudible comment]

Yeah, yeah, yeah.  There is nothing new in any of this, really, except
probably the model design, the parameters of the model.  The model is
well known.

[Time 0:54:09]

[Audience member: inaudible question about the design]

Yes.  Yes.  Yeah, that is the generative modeling thing I was talking
about before.  I do think that is possible.  But what I will not let
you do is produce a partial that is not harmonic, that is not a whole
number multiple.

[Time 0:54:49]

```
slide title: harmonikit.clj

(osc/osc-rm-all-listeners server)
(def schan (async/chan 10))
(server->chan server schan)

(async/go (loop []
      (let [msg (async/<! schan)]
        ;;(prn msg)
        (swap! apatch edit-patch msg)
        (patch->buf @apatch b)
        (recur))))

(def qserver (osc/osc-server 8899))
(osc/osc-rm-all-listeners qserver)
(def qchan (async/chan 100))
(server->chan qserver qchan)
(def notes (atom {}))
;;(osc-listen qserver (fn [msg] (println "Listener: " msg)) :debug)
(async/go (loop []
      (let [{:keys [path args]} (async/<! qchan)]
        ;;(prn msg)
        (when (= path "/qunexus/keys/note_and_velocity")
          (let [[note vel] args]
            (if (zero? vel)
              (when-let [synth (get @notes note)]
                (ctl synth :gate 0.0))
              (swap! notes assoc note (harmonikit (buffer-id b) note (/ vel 127.0))))))
        (recur))))
```

So I just wanted to show you how cool Overtone is.  These are the
async loops.  Like, this handles the patch editing.  This one handles
the notes from the keyboard.  Really, that is all there is.  It is so
tiny, the whole thing is 200 lines.

But this is the big...  It does not quite fit.  Can people see if I
make this smaller?  All right, close enough.

[Time 0:55:23]

```
slide title: harmonikit.clj

(definst harmonikit
  [bid (buffer-id b)
   note 60
   amp 0.25
   gate 1.0
   lfo-depth 0.0]
  (let [abase 0.125
        fbase 220
        freq (midicps note)
        aratio (log (/ amp abase))
        fratio (log (/ freq fbase))
        lfo (lfo bid lfo-depth fratio)
        envfreq (fenv freq bid aratio fratio)
        mfreq (-> envfreq cpsoct (+ (* (bget bid :lfo :freq-mod)
                                       (* 0.1 lfo)))
                  octcps)
        mamp (-> amp ampdb (+ (* (bget bid :lfo :amp-mod)
                                 (* 60.0 lfo)))
                 dbamp)

        gain (master-scaled (bget bid :master-env :gain :val) bid :gain aratio fratio)
        delay (bget bid :master-env :delay :val)
        attack (master-scaled (fine-rate (bget bid :master-env :attack :val))
                              bid :attack aratio fratio)
        decay (master-scaled (* 4 (fine-rate (bget bid :master-env :decay :val)))
                             bid :decay aratio fratio)
        sustain (master-scaled (bget bid :master-env :sustain :val) bid :sustain aratio fratio)
        fade (master-scaled (* 20.0 (bget bid :master-env :fade :val))
                            bid :fade aratio fratio)
        release (master-scaled (* 4.0 (bget bid :master-env :release :val))
                               bid :release aratio fratio)
        ectl (envelope [0 0 1.0 sustain 0 0]
                       [delay attack decay fade release]
                       [0
                        (bget bid :master-curves :attack)
                        (bget bid :master-curves :decay)
                        (bget bid :master-curves :fade)
                        (bget bid :master-curves :release)]
                       4)
        env (env-gen:kr ectl gate mamp :action FREE)
        sig (* (bget bid :master :toggle)
               env gain
               (+ (primary-harms 24 bid mfreq gate aratio fratio delay attack decay sustain fade release)
                  (high-harms 100 bid mfreq gate aratio fratio delay attack decay sustain fade release)))]
    (+ sig
       (res sig bid 0)
       (res sig bid 1)
       (res sig bid 2)
       (res sig bid 3))))
```

This is the main part of Harmonikit.  And what is cool about Overtone
is that you are writing things that look like functions, like function
calls that are happening now.  But what is actually happening is, when
you call Harmonikit, these functions get run.  They decide: are these
ordinary numbers?  I will do the math right now.  Are these numbers
whose sources are control rate signals, or audio rate signals?  If it
is one of those, the result of the times or the log call is actually a
UGen specification that is going to go and turn into this graph.

But you can see what is nice is, an instrument is parameterized by the
buffer that is going to get the parameters from, the note number,
which is a MIDI thing, and the amplitude from zero to one, and a gate,
which basically says, "I have let go of the key, so therefore you
should start that release phase."

And then you can see that we take the frequency, and we turn it into
cycles per second.  And we can do the LFO manipulation on that, which
is just a call to LFO.  I will not go through these, but similarly you
calculate the gain and whatever.  You make an envelope out of all
those things.  You take the signal, and you generate 24 harmonics with
full specification, and the rest of the 100 follow the last one at the
moment.  And we add together that signal, that is the sum of all the
harmonics, plus the four resonators at the moment.  We will add the
noise right here.  So it is that tractable to look at this.

[Time 0:56:54]

```
slide title: harmonikit.clj

(defn lfo [bid depth fratio]
  (with-overloaded-ugens
    (let [freq (scaled (lin-lin (bget bid :lfo :rate) 0.0 1.0 0.0 20.0)
                       fratio (bget bid :lfo :fscale))
          ectl (envelope [0 1.0]
                         [(bget bid :lfo :ramp)]
                         :linear)
          env (env-gen:kr ectl)]
      (* (+ depth (bget bid :lfo :depth)) env (bget bid :lfo :toggle) (sin-osc:kr freq)))))

(defn res [sig bid n]
  (with-overloaded-ugens
    (* 10
       (bget bid :resonances :toggle n)
       (bget bid :resonances :gain n)
       (resonz sig
               (octcps (lin-lin (bget bid :resonances :freq n) 0.0 1.0 1.0 10.0))
               (bget bid :resonances :width n)))))
```

And then the parts are also quite tractable.  I will look at resonance
and LFO, because they both fit on the same screen.  So LFO says, take
the frequency, scale it out from 1 to 20 decibels in the amplitude
range, and not at all in the frequency range.  And you create an
envelope for that.  It is just going to go from zero to one.  That is
the ramp up.  The LFO has a ramp up, like how fast it comes in.  So
usually your vibrato does not kick in right away, it sort of swells
up.  So there is a ramp for that.  That is that envelope.

And then that produces a number that is going to go from zero to one
as a sine wave, that is going to get multiplied against the amplitude
and frequency of the master, to have them follow along.  So the
"sin-osc" right there is the actual source of a new signal.  And the
"kr" says that is a control rate.  So we do not need to do that any
faster than, you know, a thousand times a second, or something like
that.

And the resonance is the same kind of thing.  We are going to call
this primitive called "resonz", which is a resonance modeling
primitive in SuperCollider, that takes the center frequency of the
resonance, and then how wide is it.  So vocal resonances are really
small.  Sometimes instrument resonances are kind of wide.

So that gives you a taste of this.  But if you want to see more, come
to the unsession.  Thanks.

[Audience applause]
