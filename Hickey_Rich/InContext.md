# In Context

* **Speaker: Rich Hickey**
* **Conference: [Clojure/Conj 2026](https://2026.clojure-conj.org) - Oct 2026**
* **Video: [https://www.youtube.com/watch?v=P5eO7BNyJao](https://www.youtube.com/watch?v=P5eO7BNyJao)**


[Time 0:00:03]

```
slide title: In Context

Rich Hickey

[ Image of the Clojure logo ]
```

Hello, hello!  Welcome, everybody.  Alex did a good job of saying
thank you all for coming, but I am going to say thank you all for
coming, and I hope you really enjoy this couple of days of being in
the presence of other human beings, which is increasingly rare.

So today we are going to be talking about context.

[Time 0:00:18]

```
slide title: Fight?

+ Milner:
  + well-type programs cannot "go wrong"
+ Greenspun:
  + Any sufficiently complicated C or Fortran program contains an ad
    hoc, informally-specified, bug-ridden, slow implementation of half
    of Common Lisp
+ tl;dr
  + there is no fight, but there are real tradeoffs
```

And that means, unfortunately, I will be talking a little bit about
static typings, and static things, and static thinking.  And I want to
just make sure that it is clear that there is no fight here, although
people get very defensive.  I think we all should recognize, as people
in the technology world, that all technologies have trade-offs.  There
is no trade-off free technology or approach to doing what we do.

But these are two interesting perspectives.  If you use types, you can
not go wrong, for some definition of wrong.  And Greenspun, whose 10th
law said, yeah, okay, but you are going to end up building Lisp if you
do not have Lisp.

[Time 0:01:04]

```
slide title: Correct

+ 'free from error'
  + consistent with its propositions
  + consistent - 'not containing contradictions'
+ 'in accordance with fact or truth'
  + consistent with the world
  + consistent - 'compatible or in agreement with something (else)'
+ the latter dominates the utility of software to the world
```

So what does it mean to be right or wrong?  I mean, these are things
that come up all the time.  What does it mean to be correct?  And what
is interesting about these definitions is that they bifurcate, right?

Correct means being free from error, which means being consistent with
your own propositions, right?  And then, furthermore, consistent has a
bifurcated definition, and in this case, it means not containing
contradictions.  This is the world static typing is trying to enforce.

The other meaning of correct means being in accordance with fact or
truth.  I think people who are forced to use certain kinds of
approaches to development these days are increasingly valuing
consistency with the world, and finding it wanting in many areas.

So we want to be consistent with the world, and here consistent means
something else.  It means standing with, or being compatible or in
agreement with, something else, something outside of what we are
doing.  And I will contend that this latter definition of correct is
really what you get paid to do.  Okay?

[Time 0:02:14]

```
slide title: Static

+ 'lacking in movement, action, or change'
+ 'stand' (still)
+ requires synchrony
  + 'the state of operating or developing according to the same time
    scale as something else'
  + never happens in the world
    + there's no distributed 'now'
  + not even your program once it and your team gets large
    + independent development and deliverables, codebases, timelines
      etc
```

So what does it mean to be static?  It means to not be moving, to
stand still.  And in particular, I think the thing that matters in
software development is: to be static means to be standing still with
other things, or other parts of your program, or other people, at the
same time.

Being static means having synchrony, and synchrony means operating on
the same time scale.  It means we all have a shared notion of now, and
right now we all think these are the definitions we are going to use.
This is not something that occurs in the natural world very often, if
at all, because there is no such thing as distributed now, right?
Anybody who does distributed programming theory knows there is no such
thing as distributed now.

And I would also contend that in a development effort, as soon as your
team gets large, as soon as your program gets broken up into more
parts, independent libraries, independent programs, independent teams,
independent delivery schedules, you also lose the sense of now.  And
if you are using tools that require you to have shared now, you are
going to struggle to move in a quick and timely manner, and deliver
for your org, and meet your market requirements.

[Time 0:03:32]

```
slide title: Information Programs

+ track activity of people and systems in the world
  + customers, employees, patients, students, suppliers...
  + to support decision-making and activity of an org
+ situated
  + involve databases
  + external systems
  + handle events
  + comprise multiple programs
```

So the other thing I want to talk about, in talking about context, is
to think about where you are.  There is nothing inherently wrong with
static tools and static checking, and the things that they can
accomplish.  You have to think about where that is appropriate, and
what kind of programming that is appropriate for.

And I think that Clojure is interesting in being a language that is
primarily pointed at people that are doing what I would call
information programming, which is not a commonly used term, but it
should be more commonly used, because I think the overwhelming
percentage of developers do information programming.  They are not
writing device drivers.  They are not writing compilers.  I mean,
these are important things, but most people are not doing that.

Most people are writing information programs, where information means
facts about the world, things that are actually occurring: people
buying stuff, people moving stuff, products and packages moving
around, logistics, people getting sick, people taking x-rays, events
that systems generate, things that are actually happening.  And
information programs need to track those things, and manage the flow
through systems that make decisions and support decision making.  And
I think that is what most people do.

[Time 0:04:55]

So how do you know if you are an information programmer?  Well, most
information programs are very clearly situated in some way.  They
involve a database.  That already means, right, sort of implicitly,
the stuff that is not in your program that matters to you, the stuff
that is not in your program that you care about from instantiation to
instantiation of your program, the stuff that is not in your program
that other programs may care about, right?  Now you are situated.  Now
there is this outside world.

External systems, if you talk to external systems.  Handling events.
In other words, you write a compiler, a compiler opens a file, it
compiles a file.  It is driving the entire time, right?  Nobody is
saying, "Oh, wait, what about this?"  There are no mouse clicks in the
middle of a compilation where you are like, "Whoa, they clicked on
this, and now I need to do something else."

And another aspect of information programs is that usually they are
broken up into more programs than one.

So I want to just ask the audience, how many people use a database?
Use external systems?  Handle events?  Have their program broken up
into multiple programs?  All right.

How many people write programs that do none of those things?  One
person.  What do you do?  Two people.  What do you do?

[Audience member: I teach.]

You teach.  Okay.

[Audience laughter]

That is always the out, is it not?

[Audience laughter]

So we have a room full of people who are doing what I would call
information programming.  And I think the appeal of Clojure is to
people who do information programming.  And there is nothing wrong
with appealing to people who do one kind of thing, and not appealing
to people who do another kind of thing.

So what does it mean in information programming to get it correct, in
the real world sense?

[Time 0:06:43]

```
slide:

+ get the types right
+ get the right information
+ from the right DB
+ with the right query
+ on the right tables
+ combined with other info with the right basis
+ process with the right algorithms
+ on the right thread pool
+ coordinating with the right external systems
+ over the right channels
+ using the right protocol
+ using the right credentials
+ dealing with exceptional situations
+ rendering in the right format
+ communicating to the right parties
+ over the right channels
+ at the right time
+ recording the right activity
+ in the right places
+ ...
+ return the right answer
```

Well, we have to get the types right.  And we have to get the right
information from the right database, with the right query, on the
right tables, combined with the right information from other
databases, with the right basis there too.  Process it with the right
algorithms, on the right thread pool, coordinating with the right
external systems, over the right channels, using the right protocol,
using the right credentials, dealing with exceptional situations,
rendering in the right format, communicating with the right parties,
over the right channels, at the right time, recording the right
activity in the right places, and a lot more other stuff, and
returning the right answer.

Okay.  So there is a lot of things that we need to make work that are
not going to be in static scope.

[Time 0:07:27]

```
slide title: Static Types

+ ok for programming _mechanisms_
  + mechanism -> machine - 'device, contrivance'
    + something invented or fitted to a particular use or purpose
      (e.g. HashTable)
  + inherently internal, parochial
    + synchrony is _possible_
+ For _information_ and the world?
  + a fool's errand
  + external, independent
+ brittle - 'hard, but liable to break'

[ Image of a network cable plug ]
[ Diagram of a DB-25 connector, with a label for each pin ]
```
![0:07:27 Static Types](InContext/static-types.jpg)

So if we look at static types, I think that we are talking about a
right tool for the job.  When are static types right?  I think static
types are particularly good and useful for handling the part of your
programs that are mechanisms.

And what do I mean by a mechanism?  Mechanism means mechanical,
machine, and a machine is a device or a contrivance.  Essentially, it
is something that you are making up to serve your purposes.  But like,
you are inventing it.  An example of this in a program would be a hash
table.  A hash table is a contrivance, right?  There are no hash
tables in the world.  There are only hash tables in programs.  We make
them up.

And what is interesting about your contrivances and the mechanisms,
which are usually sort of at the bottom of your programs, is that they
are inherently internal, right?  They are parochial.  You made them
up.  You define what they mean.  If you are writing a programming
language, you write all the rules, you make up everything.  So you
have no challenges in conforming with anything outside.

And so an analogy in the physical world would be, I have these
connectors, right?  I have a DB25 connector, right?  It has got 25
pins, this pin means that, that pin means that, that means...  And,
like, what is great about that?  Well, you can not accidentally plug a
DB9 into a DB25.  Woo-hoo!  You know, static typing, no errors, right?

And there is a lot of utility to that.  It makes for compatibility,
and you are more confident, when you plug in two things with the
matching connector, that they are going to do something useful
together.

[Time 0:08:58]

But what about using that same approach for information?  Do we do
that?  Can you imagine taking your DB25, and every time you have a new
piece of information you want to have go over that wire, you put
another pin on this connector, and you make a different shaped
connector, and you break everybody who was using the other connector,
and say, "Oh, just start using this connector", right?  It does not
matter if your language or your tools, if you call that refactoring
and it makes it easy, this is still what you are doing, and this is
not good, right?

Think about it.  Think about your older computers.  How many different
kinds of connectors did you have on your older computers?  You had one
for printers, one for the modem, one for the mouse, one for this, one
for that.  How many connectors do you have on your computers now?
USB-C, Thunderbolt, like, everything happens over that same thing.
And what is interesting about that is that you want to have fewer of
these things.  The fewer you have, the better off you have.

And what travels over that universal thing?  That is the U, right?
What travels over it?  A heterogeneous set of stuff.  It is a
heterogeneous conveyance.  This is essential to making flexible
systems.

[Time 0:10:08]

```
slide title: Of course you will get it wrong!

+ you can't statically prove a toilet is going to work in space
+ presumptions will be violated
+ unexpected things will happen
+ making a bank that works on a phone is like making a toilet that
  works in space?

[ Image of the Artemis II mission patch: Wiseman, Glover, Koch, Hansen ]
```
![0:10:08 Of course you will get it wrong!](InContext/of-course-you-will-get-it-wrong.jpg)

So should we be concerned with getting it wrong?  No, we should know
that we are going to get it wrong.  You are absolutely going to get it
wrong.  You need to write programs, when you are dealing with the
outside world, that you expect to get wrong, right?

Did anybody watch Artemis?  The Artemis flight or whatever?  It is a
phenomenal lesson in dynamic programming, right?  You have put the
spacecraft into space.  Okay, well, there is no, like, recompiling, or
do-over, or anything.  After that, what happens?  You made your best
effort.  You are trying to do things.  Some things are not working.
Some things happen that you did not anticipate.  All of a sudden, you
need a whole bunch of visibility, right?  What happened?  The toilet
did not work on Artemis.  They had people looking out the window while
they are trying to, like, evacuate the toilet, to explain what was
going on.  Like, this is the real world of trying to make a complex
system work in the real world, or in space.

And I think that making a bank that works on a credit card, or writing
a big e-commerce system, or a medical information system, or whatever,
these are things that you are not going to completely know how to do
in advance, and you are going to need to learn as you go.

[Time 0:11:20]

```
slide title: Successful Large Systems

+ Dynamic
  + 'characterized by constant change, activity, or progress'
  + dynamis - 'power'
+ Flexible
  + 'capable of bending easily without breaking'
  + 'able to be easily modified to respond to altered circumstances or
    conditions'
+ Observable
```

So successful large systems have some qualities I think they always
share.  They are always dynamic.  Big systems are dynamic.  The
internet is dynamic, right?  Large systems are not dynamic.  Nature
and natural systems are all dynamic.  And it is interesting, the root
of dynamic means power.  And I think this is absolutely true.  You
have more power when you are being dynamic than otherwise.

Large systems are also flexible, and that means that you can bend
them, you can make them do something slightly unanticipated, not
necessarily completely unanticipated, without them breaking.  And the
third quality I think all large systems share is that they are
observable.

[Time 0:12:00]

```
slide title: How Many Languages?

+ one for program to talk to itself
  + more mechanisms = more constructs
  + each construct is more 'language'
  + types are necessary for decoding
+ other(s) for talking to the outside world
  + more information, same constructs
  + schemas are optional, aid understanding
```

So one of the questions you have, if you are going to be programming,
is like, how many languages do you need to do your job?  Do you need a
language for your mechanisms and a different one for your information,
right?  Because you are going to have some mechanisms and some
information.

I mean, how many people routinely write something like their own new
kind of hash table?  It is very uncommon.  One person, and two people
in the room raised their hands, right?  It is very uncommon.  Mostly
you are not doing that.  You are reusing those things.

But if you are working in a language that is primarily oriented at
making mechanisms, what is the language giving you for what you have
to do every day, for your primary domain problem, for the information
problem?  And usually that is nothing.  You are going to have
different libraries, a hodgepodge of stuff, all kinds of impedance
mismatches, conversions, dealing with JSON, and it is just like, "This
is your problem."  But this is your problem.  I think you want a
language that helps you with your problem, that works in the space
that you are thinking about.

[Time 0:12:59]

```
slide title: Clojure's Approach

+ One information-oriented language for both:
  + program communicates about itself as it does about the world
  + dev-time and runtime are not different
+ first-class names at dev and runtime
+ late binding, polymorphism
+ more information, same core types
+ develop in your running program (REPL)
```

So Clojure's approach is to use an information orientation to all
programming, between parts of the program, how the program will talk
to itself, and how it will talk to the outside world, right?  That is
why we do, you know, everything is a map.  Dev time and runtime are
not different.

There are many things that are involved in making something flexible,
and I think there is a separate talk, actually, about Clojure and
every way in which it tries to embrace that.  But specifically today,
first-class names are very important.  Late binding is very important.
You want to be able to adapt your program and manipulate more
information without more mechanisms, without more stuff, right?
Equating information with the mechanism, I think, is an absolute
anti-pattern.  And you want to develop in your running program.

[Time 0:13:53]

```
slide title: Clojure's Approach...

+ spend far less time inventing constructs
+ your program is much smaller, with greater reuse
+ spend more brainspace on the domain than on construct-building
+ your program is more easily broken apart
+ get observability, wire format and durability support for free
+ your program is programmable
```

So what benefits do we get from this?  I know everybody here is, I
think, aware of most of these things, but I am just going to say them
for the people at home.  You spend far less time inventing new
constructs, right?  People here are rarely doing that.  Your program
is much smaller, right?  And it is a fact, it does not matter what
language you are using, more code is more maintenance cost.  It is
more bugs.  More code is more bugs in every language.  You spend more
of your brain space on your domain, and less on making up, you know,
fake abstractions.

Your program is more easily broken apart.  You get observability, a
wire format, and durability support for free.  It is not necessarily
that you are going to use edn everywhere forever, or have that be your
database, or anything like that, but it is a high value proposition
that when you want to see something, you just look at it, and when you
want to manufacture something to pass to something, you can just
manufacture it, right?  These are universal tools that are available.
You want to have a properties file, you need to think about it?  You
are just going to use edn.

[Time 0:14:59]

```
slide title: Info All the Way Down

+ large systems become info systems _about themselves_
  + keep runtime information needed to convey program problems
+ single approach to errors, testing etc
+ telemetry in language of intent/design
  + enhances ability to analyze
+ inspect/intervene in a running program without extending program
  + in REPL, with handwritten or generated data
```

So this is an approach that says information is the dominant way we
are thinking about the world, and we are going to do that all the way
down.  And I think that this is interesting, because what happens is,
if you make a large system not using an information-oriented
technology, what you find is, as your system gets larger, it becomes
an information system about itself, right?  Who has programs that
produce logs?  Yeah, everybody.  Everybody is logging.  Who has
dashboards to see how the program is working, right?  And et cetera,
et cetera, et cetera, like telemetry and whatnot.  It is super
important.

And what are you going to do if your language has, like, thrown away
everything about how you thought about things during compilation?  You
have to reinvent all of this stuff to get this information at runtime,
as opposed to using a language that says, "You called this this in
your program, and I am showing you this in your log."

And yeah, we talked about this REPL capability.

[Time 0:16:00]

```
slide title: Dynamic Tradeoffs

+ static can be more efficient than dynamic
+ without mandatory constructs, dynamic relies on good documentation
+ consistency errors join the majority of errors in manifesting at
  testing/runtime
  + typos turning into far-flung runtime NPEs is no fun
    + enter checked keys
```

So there are absolutely trade-offs to doing a dynamic style of
programming, and you should not be afraid to acknowledge what they
are.  One is that static programs can be more efficient, right?
Static programs can compile into, you know, "go to offset 42", and
computers love to do that.  They are very fast at doing that.

The other big trade-off, and this is what these constructs are pointed
at, is that if you do not have really good documentation, it can be
unclear as to what the requirements are for a particular function, or
what it returns.  This need not be this way.  People could write
better documentation, and they should.  And if you look at good Common
Lisp programs from back in the day, I mean, those people were
documenting like crazy, crazy good documentation.

But when you have mandatory constructs, you sort of get a form of
documentation for free, and you are forced into doing it.  So no one
is forcing you, and you are not doing it.  And that is true.  People
walk up to Clojure codebases and are like, "I wish I was back in
static typing land."  And they are not thinking about the trade-offs,
they are thinking about the benefit.  And the benefit was, I could see
what the expectations were.

And the other thing is that if you have an inconsistency in your
program, right, if one part of your program was supposed to pass X, Y,
and Z, and only passed X and Y, and this guy is expecting X, Y, and Z,
and does not see it, that turns into a breakage that will turn
potentially into a null pointer exception far away from where the
mistake was made, or even detected.

And so that is what these features coming in Clojure 1.13 are about:
checked keys.

[Time 0:17:41]

```
slide title: 'Maybe Not' Redux

+ Context-independent aggregate information types (and specs!) are a
  _broken idea_
+ You can't accommodate all possible contexts with Maybe/Optional
  (N.B. mechanisms, not abstractions)
+ Any such constructs don't compose/nest well
+ WIP on ideas to handle this in spec
```

So a longer time ago than I wish I had to admit, I gave a talk
called [Maybe Not](https://www.youtube.com/watch?v=YR5WdGrpoug),
which was engaged with these kinds of issues, and how difficult it is
to deal with context-specific requirements.  Because that is what we
are talking about when we are talking about documentation.  We are
talking about: I am looking at a function, I have expectations of the
function, about what is going to be passed, and maybe giving me
expectations about what it is going to return.  How do we do that?

And the most common thing done everywhere, including in Clojure, by
most of the schema libraries and by spec one, was to have
context-independent aggregate types, that said there is this aggregate
type called, you know, whatever, and it has these six things in it.
In spec, at least, it did not say those six things are these types.
Those things were independent.  I will talk about that in a second.

But that talk was about the fact that that does not work.  There is no
possible way you can have a context-independent, single definition
that will work in every context.  You do not know what is going to
happen in the future.  You do not know where things are going to do.
And sometimes the contexts disagree.  So something is optional here
and mandatory there, or mandatory here and optional there.  There is
no way to say that.

In addition, they do not nest well at all.  They do not compose, that
kind of approach.  Even if you thought you had all the maybes right
over here and over there, when you nest them, now, well, that is maybe
there, but not maybe inside this.  And I speculated about things we
might do in spec.

[Time 0:19:13]

```
slide title: Design is Taking Things Apart

+ context- and aggregate- independent
  + names and semantics of properties/attributes
  + a la RDF
  + spec
+ context-specific
  + aggregation and requirements
  + checked keys
```

So the fundamental idea here, though, was to split out the two
different things, right?  I still contend RDF had it right.  The right
way to think about properties is independent of any aggregation.  You
have a property with a global name, has a global semantic, and a
global, probably scalar, type, and that is a thing.  And you can
combine those things and talk about an aggregate, or you can talk
about those things as being required in a particular context, right?
So that is important.

And then we have the separate idea now, where we are not doing these
two things together.  We are not saying struct foo, and then has X, Y,
and Z, and X, Y, and Z are these types.  We are not doing that
anymore.  We are saying X, Y, and Z mean this, and here, I would like
to see X and Y.  So we have the context-specific part, which is about
aggregation, right, this is a collection of things I expect to flow
through here, and requirements.  So that is what checked keys is
pointed at.

[Time 0:20:10]

```
slide title: Context

+ 'the circumstances that form the setting for an event, statement, or
  idea, and in terms of which it can be fully understood and assessed'
  [* RH - and used]
  + 'weave together'
+ your program in the world
+ information flowing through _this part_ of the program
```

So this is a form of context, right?  So what does context mean?  It
means the circumstances that form the setting for an event, statement,
or idea, and in terms of which it can be fully understood and
assessed.  And I am going to add, "and used", right?  In other words,
context is also important for use, right?  I am going to take
advantage of this thing.  So not only do I understand it, I am going
to try to take advantage of it.

And it means weave together, which seems particularly dangerous to our
thinking world here, where I showed you that picture where weaving was
bad.  But the fact is that weaving happens, right?  And there are sort
of two forms of weaving.  There is, I know about this weaving, and I
am going to say, "Oh, this thread and that thread, I am going to do
this with those two things."  And then there is weaving which is about
sort of flow, which is inherently going to happen.  But you can do
flow in a highly ignorant manner.  I am going to advocate for
ignorance here quite often, right?  The less you know, the less you
need to know in a particular context, the more flexibility you are
going to get.

So you do not want to know about everything that is woven together.
You want to be able to tap into a woven thing, access what is
important to your context, and leave the rest of it alone, and let the
rest of it flow.

So there are different contexts.  We talked already about your program
in the world, your program being situated, other programs, databases,
things like that.  And now here we are talking about more in the
small.  The context is, in this part of your program, what are the
expectations, what are the needs?

[Time 0:21:55]

```
slide title: Checked Keys

+ Desire to have something in core Clojure to document/enforce
  context-specific requirements
  + w/o requiring spec
+ Destructuring is already a place where we talk about
  context-specific expectations
  + _in context_, not globally!
+ Map destructuring already has syntax for nesting
```

So checked keys is a different approach that came out of thinking
about Maybe Not, and continuing to work on it for however many years
it has been.  And I had a few things I was trying to accomplish.  One
is I wanted to have something in core Clojure.  I mean, I do think
this is a legitimate criticism of Clojure, that it does not have tools
for you to do this, and without those tools, people are not
documenting, and therefore it is a challenge for people coming to new
codebases, moving between codebases, adopting Clojure, and things like
that.

So we would like to have something in core Clojure, but not dependent
on spec.  I did not want to, like, privilege spec here.  And spec does
very powerful things with powerful tools, but it should be more
lightweight to be a proper language construct.  So something that
could go in `defn`, and it ended up not being a part of `defn`, but a
part of destructuring, but could go in place in the syntax.

So it ends up that destructuring already was involved in the kinds of
things that matter for doing this context.  It is already a place
where we talk about context-specific stuff, right?  We have this map,
and we are trying to pull stuff out of it.  So implicitly, we get some
expressions of what our expectations are.  And it is context-specific,
right?  Here, I destructure this thing here this way.  I might
destructure that same thing over here differently, because I care
about different parts of it.  So these are not global things.  There
are no global destructuring things in Clojure.

And the other thing that destructuring had that was useful is, map
destructuring already had syntax and a method for talking about
nesting, which is the other really challenging thing about doing
context-specific requirements.  It is never about just a root level.
You are going to have some nested thing, right?  I have the person
records coming through, but the person record has an address record.
I am saying record, but, you know, like, maps, right?  It has an
address in it, and the address is its own map, and it has these things
in it.  So you can not just define address over here and say address
is like the third thing in person, because in a context, I may need
the zip code only.  In another context, when I am taking a person, I
may need the whole address, because I am going to try to send them a
package.

So you need something that talks about nesting, and destructuring
already did.

[Time 0:24:26]

```
slide title: Approach

+ move map destructuring from implicit expectations
  + derived from bindings
+ to an explicit superset of bindings
+ add to the implicitly optional semantics
  + i.e. missing keys are nil or defaulted via :or
+ syntax to express/enforce required keys
```

So the idea behind what I am going to show you is that we are going to
move from destructuring, which is not an expectation system, right?
It implicitly reveals some expectations, but it is incomplete, right?
It is just what you are choosing to bind.  So it is not doing the
whole job.

We are going to try to move from that implicit expression of intent to
an explicit superset of your bindings.  You may have some things you
want to bind.  You may have nothing that you want to bind.  But we are
going to enhance destructuring to allow you to explicitly talk about
things you might expect, either optionally expect, or you require.

So in addition to the optional stuff, and what we are going to say is,
of existing destructuring, that everything is optional, right?  If you
make a destructuring thing, you get a default, right?  You get a
default of nil for the bindings for which there are missing keys.  So
that means it is optional, right?  It will work without the stuff
being present.  So what you have today is completely optional, and
there are two forms.  There is a baked in default of nil, or you can
use `:or` to say, if they fail to provide this, use this value.

To add syntax to enforce required keys, to express and enforce, and
those are two different ideas.

I hope I do not need to say this.  Of course we did this by only
adding stuff and breaking nothing, right?  Which is probably rule
number one of flexibility, which is caring about other people, right?
And thinking that breakage, even if you could automate it, is bad.
Breakage is bad.  And you really can avoid it.  And when you look at
how rich a thing we just glommed onto this, you see you can actually
accomplish a lot without breaking things.

[Time 0:26:21]

```
slide title: Destructuring Redux

+ about bindings
+ provide a destructuring form where a map is expected
+ binds locals to the values of particular keys in the map
+ an implicit, incomplete indication of the needs in context
+ everything is inherently optional
  + bindings for missing keys are nil
  + or supply defaults for bindings with :or
```

So again, I know probably the people that show up here are among the
most experienced Clojurists, but not everybody is.  I am just going to
give you a little refresher on destructuring, because a lot of people
do not use all the parts of destructuring, and when they see them,
they are like, "What?  You could do that?  What?"

So right now, today, right, before the new feature, destructuring is
strictly about bindings.  You use it when you are trying to create
bindings, right?  You are trying to create a local variable whose
value comes from part of this map that has been provided.  And I am
really only talking about map destructuring today, not otherwise, but
this is true, obviously, of sequential destructuring.

You provide this form where the map is expected, right?  So I am
taking this argument, and instead of calling the argument "a map", I
use a destructuring form.  It will create locals bound to the values
from the map, or these implicit values.  I already talked about that
being incomplete and everything being optional.  So that is the
purpose of destructuring today.

[Time 0:27:25]

```
slide title: Destructuring Form

+ map destructuring form is itself a map
+ keys are one of:
  + binding names (symbols)
  + nested destructuring forms (maps/vectors)
  + directives (keywords)
+ values are either:
  + names of keys to lookup (for bindings/nested)
  + directive-specific syntax
+ current directives - :as :or :keys :syms :strs
```

The shape of destructuring, the syntax of destructuring, looks like
this.  It is a map.  So a destructuring form for maps is itself a map.
It has keys.  The destructuring map has keys, and they can be one of
three things.

They can be binding names.  Now, there are people who only use
`:keys`, and they never use the binding names part.  I mean, the
primitive destructuring used binding names, before there was `:keys`,
and now nobody uses them unless they need to rename a key or something
like that.  But they can take a simple symbol, right, as the key in
this destructuring form.

They can take another form, right, a map or a vector, which means
further destructure the value at this key.  This is how you handle
nesting, right?

So it can be a symbol, it can be a form, or it can be a directive,
which is a keyword.  Now, this is a new word, a new tagging of what
the keywords are, but we need it because I need to talk about these
directives more, because we are actually going to expand the space of
directives.

So what are the directives we have now?  What are the keywords we can
see in destructuring?  We can have `:as`, which just names the
entirety of the map, because you use this destructuring form, you do
not have the ability to name it except for this way.  We have `:or`,
which allows you to define the default values for bindings for keys
that are missing.  And we have `:keys` and `:syms` and `:strs`, which
are ways to easily create bindings that have the same name as the key.
Okay, so these are our current directives.

[Time 0:28:57]

```
slide:

(let [{name :first-name
       {:keys [city zip]} :address
       :keys [id nickname]
       :or {nickname "newb"}}
      amap]
  ;;use name, city, zip, id, nickname
  )

[ Labels with arrows:
  "lookup keys" points to :first-name and :address
  "directives" points to both :keys and to :or
  "nested destructuring" points to {:keys [city zip]} ]
```
![0:28:57 Destructuring Form Example](InContext/destructuring-form-example.jpg)

And this is what it looks like in practice.  And again, if people do
not do a lot of nested destructuring, they can get confused by that.
But we say `let`, `name` is a symbol, right?  So we are going to have
the local variable `name` come from the `:first-name` key of the map
that is provided.  We are going to take whatever is at the `:address`
key, and we are going to break it into `city` and `zip`, and bind
local variables to those parts.  We are going to create a local
variable `id` from the keyword `:id`, and a local variable `nickname`
from the keyword `:nickname`.  And if they do not have a nickname, we
are going to call them "newb", and/or "noob", depending on how old you
are.

And then we pass a map, and it takes this map apart, and sticks it in
local variables.  So then we will have code that uses these locals.
So this is destructuring today.

[Time 0:29:59]

```
slide title: Destructuring Next

+ about bindings and requirements
+ new syntax to talk about required keys
+ new syntax to talk about additional keys not used in bindings
+ new runtime enforcement when required keys are missing
```

So where do we go?  So we are going to say now, of destructuring,
destructuring is about binding and requirements.  All right?  So we
are going to talk about expectations, things that are required.  We
are going to have new syntax to talk about required keys.  We are
going to have new, and by this I mean additional, not changes to
things, additional syntax to talk about additional keys not used in
bindings.

This is kind of a mouthful, and hopefully it becomes evident why you
would want to do that later.  But I do not want to make a thing that
forces you to create local variables in order to document stuff, or to
have requirements, right?  Sometimes you consume keys of the map by
using, you know, `get` the keyword, or the keyword as a function, or
you `map` something, or you use `select-keys`.  I mean, you do not
have to use bindings.  So this should not be dependent on making more
bindings, and it is not.  So you have ways to talk about keys without
creating more bindings.

And now there is going to be some new runtime enforcement, right?  So
you say something is required, that is useful as documentation.  What
is going to happen if somebody does not give you what you want?  Well,
that is about policy.  So there is going to be enforcement.

[Time 0:31:11]

```
slide title: Required Keys

+ new 'binding list' directives
  + :keys! :strs! :syms!
+ syntax just like original variants
  + but keys are required
+ no defaults for required keys
  + no default nil bindings
  + not allowed in :or
```

So we are going to have some new directives, and I am also going to
invent another term for `:keys` and `:strs` and `:syms`, so I do not
have to keep saying `:keys` and `:strs` and `:syms`, which is: these
are binding list directives, right?  These are directives that take
a vector of bindings today, right?  And that list of bindings all
become independent bindings with the same names.

So now we are going to have variants of those binding list directives
with bang at the end.  `:keys!`, `:strs!`, and `:syms!`.  And they
have exactly the same syntax as the originals.  And as I enhance the
syntax for the originals, it is the same thing here.  So the same
syntax.  Inside the square brackets, same syntax.  So these are just
like that.  They are shaped the same way.  They do binding the same
way.  The difference is that these directives say these keys are
required.  I expect you to provide them, and if not, something is
going to happen.  I will tell you what that is in a second.

You can not have defaults for required keys.  You will not get any
from the construct.  There is no supplying nil.  And you can not put
them in `:or`.  You can not talk about them in `:or`.  You said these
were required.  Providing a default means they are not, so you can not
provide a default.

[Time 0:32:35]

```
slide:

user=> (let [{:keys! [a b]} {:a 1 :x 11}] )
Execution error...
Missing required key: :b
```

Okay, so it looks like this.  It does not look a lot different than
before, right?  We added the bang, but we said now that I want to see
`a` and `b`, and somebody passed me a map with `:a` and not `:b`, and
I said, "You are missing the required key `:b`."  So the default
behavior, the default enforcement of required keys, is an exception
will be thrown.

[Time 0:33:00]

```
slide title: Additional Keys

+ in 'binding list' directives (:keys[!] et al)
  + follow binding names with '&'
  + followed by explicit key names
+ no bindings are created
+ documents they are allowed
  or specifies they are required (!)
```

Okay, so now I said you are going to have the ability to talk about
additional keys.  So this is in all the binding list directives, the
original set of three and the new required variants, which is that you
are allowed to follow the binding names.  So in that square brackets
where I said `a` and `b`, I can now say ampersand, and follow that
with explicit names of keys, like keywords if it is `:keys`, or
symbols, or quoted symbols, if it is `:syms`, or strings if it is
`:strs`.

And these are the explicit names of keys.  These are keys for which I
am not creating bindings.  I do not want to talk about them in terms
of binding names.  I want it to be clear, when I am glancing at the
destructuring form, what locals I am getting.  So I am not going to
try to be clever, although I did try to be clever.  I have discovered
that was not a good idea.  So you have to say that explicitly.

No bindings will be created for the things you put after ampersand.
And it documents that they are allowed, if you are just using a
regular, you know, non-bang variant.  And if you are using the
required variants, it says these are now required.  So it is a way to
require things that you are not creating bindings for, you are going
to use in some other way.

[Time 0:34:11]

```
slide:

user=> (let [{:keys! [a & :b]} {:a 1 :x 11}])
Execution error...
Missing required key: :b
```

So that looks like this.  We moved `b`, you know, where I do not
actually need a binding for `b` in my code, so I am going to move `b`
to the right side of the ampersand, and talk about the keyword
explicitly, right?  I am making the same expectations, I just do not
get a binding for that.  And I get the same error.  And so now we can
talk about keys after ampersand.  This allows us to have a complete
specification, without forcing you to just, for effect, create
bindings.

[Time 0:34:41]

```
slide title: Selection

+ you can say what you care about, how do you get (only) that?
  + this is not a prohibition system!
+ 'selection' - the (deep) structure implied by the entirety of the
  destructuring form
+ orthogonal to bindings and required/optional
+ new directives that leverage selection
```

Okay, so, "That is great, Rich.  You gave us this thing.  You can say
the thing.  You can slap my wrist, whatever."  But a big part of
talking about the static part of this talk is, I think what people
expect when they get tools that let them do schema or whatever is,
like, what they had in Java or whatnot, which is, if you did not give
me what I said, it is wrong.  And that is brittle.  That is not the
approach we want to take, right?

This system so far says, "You have to give me what I need."  And that
is different from, "Did you give me what I said?", right?  It is not
wrong so far, and it will never be wrong in anything I write, to pass
more stuff.  I am never going to give you a closed thing.  I am not
even going to apologize at this point.  It is not going to happen.  So
it is not a prohibition system.

And Chouser is not here this year, but I had a conversation with him a
year ago where he said, "You know, but there are just some times where
I need to know I have only what I care about", right?  And there are
two ways to get only what you care about.  You can deny anyone from
giving you anything other than only what you care about.  That is
prohibition.  Or you can do what we are going to talk about now, which
is selection, and give you tools that let you get only what you care
about, without disallowing things you do not care about.  And this is
sort of one of the recipes that is throughout a lot of Clojure.  There
are all kinds of these recipes for flexible systems, and this is part
of it.

[Time 0:36:24]

So we are now going to reify this concept of the selection.  And what
I am going to say is that a selection is the structure that is implied
by the entirety of your destructuring form.  So all the keys you
talked about, all the keywords, all the binding names, all the nested
structure, whatever, that implies a structure.  It says, I like these
keys here, and under here I want to see these keys, I like this.  It
is orthogonal to them being required or not.  This is a structure.
This is not about how it is used.  So it is orthogonal to that.  It is
orthogonal to whether or not you are binding anything, right?

But if you look at any particular destructuring form in this new
world, you can say there is a selection implied by that.  And then I
am going to give you some directives that take advantage of this
selection.

[Time 0:37:20]

```
slide:

(let [{name :first-name
       {:keys! [city & :zip]} :address
       :keys [nickname]
       :keys! [& :id]
       :or {nickname "newb"}}
      amap]
  ;;bindings
  ;; name, city, nickname
  ;;selection
  ;; :first-name, :address, :nickname, :id
  ;; :address -> :city, :zip
  )
```

So let us first just try to see a selection.  This is a slight
modification to what I showed you before that just uses a little bit
more of the new stuff.  `name` is bound to whatever is at the key of
`:first-name`.  We still have the address, but we are only going to
bind `city` from that.  We still want to see both city and zip.
Nickname is optional, and defaulted in `:or` as it was before.  And ID
is required and not bound.  Okay, so I hope that is clear from what I
have been saying so far.

So what are the bindings?  And I hope this is good.  So when I glance
at this now, the only unqualified keys, or unqualified symbols, are
the bindings.  So you could still at a glance see that this binds only
`name`, `city`, and `nickname`, right?  Everything else is explicit.
So those are the bindings.

And then what is the selection?  What is the structure implied by this
form?  It says at the root, I want to see `:first-name`, `:address`,
`:nickname`, and `:id`.  And inside `:address`, I want to see `:city`
and `:zip`.  Now, I am saying I want to see, like, I could use.  It is
optional, it is required, it does not really matter.  This is the
structure implied by this form.  Okay.

[Time 0:38:38]

```
slide title: Selection Directives

+ :all
  + everything in input, with :or defaults
+ :select
  + everything in selection, with :or defaults
+ :excess
  + predicative - nil if no excess
  + excess = input - selection
  + select + excess = all
  + (transform select) + excess
    = well behaved conveyance
```

So now what can we do with that?  We understand what a selection is,
what can we do with it?  Well, we are going to have these new
directives.

The first one is `:all`.  It says, I want to see the original map, but
I want all the missing keys to be filled in with their `:or` defaults.
So that is what `:all` means.  Everything you gave me, but the
defaults are in place.  And all these directives work deeply through
the map, all the way down, all the nested maps.  Okay, so we have the
`:or` defaults.

We have `:select`.  This is the one that you would normally get
through a prohibition system.  Only the stuff in my selection.  So
this is only the things that are in the selection, but also with the
`:or`'s defaults in place.  So that is what `:select` means.

And then there is `:excess`, right, which is predicative, which means
if there is no excess, this will be nil.  So all these directives, I
should have said somewhere, I will show it to you in a second, all
these directives are `:all` and a binding name, `:select` and a
binding name, `:excess` and a binding name.  So this will be bound to
nil if there is no excess stuff.  Otherwise the excess is whatever was
coming in, whatever was in the input, that is not in the selection.
And this is sort of a deep set minus, right?

It also means that this other set algebra works, which is: the
selection, the select, plus the excess equals the all.  These are
important properties.  They will really let you write interesting
programs.

[Time 0:40:21]

And in particular, the point of excess, right, is not to throw an
exception if it is not nil.  It is not to turn this into a prohibition
system.  Please do not do that, right?  This would have done that if
that was a good idea.  That is not a good idea.  This is not why that
is here.

But it does leave people wondering, what can you do with this?  And
what you can do with this is you can write what I would call a
well-behaved conveyance, a conveyance that is ignorant of some of what
is coming through it.  That is super important.  Anybody that has
used, like, cascading processing things, or transforms, or
intermediaries, or anything like this, this is how the world works.
You need to be able to have trucks that can handle, like, whatever you
put in the truck.  They do not need to know what is in the truck.  And
they go someplace, and they take out the package for you.  That is
what you need to build a big system.

So in the case here, you have some logic you want to do.  You are
interested in this part.  You need this information to do it.  You are
going to do something and end up with, for instance, a transformed
map.  And you are going to need to reconnect the stuff you did not
understand, or do not want to know about, to what you made, and flow
that down.  Or you may also want to just pass the excess to somebody
else who deals with the excess.  That is fine.  You can flow these
things.  But it gives you power to manipulate information you do not
need to understand.  That is flexibility.

[Time 0:41:43]

```
slide title: :all

(def input
     {:id 12345
      :first-name "Fred", :last-name "Smith"
      :address {:city "Boston" :state "MA" :zip "02139"}})

(let [{name :first-name
       {:keys! [city & :zip]} :address
       :keys [nickname]
       :keys! [& :id]
       :or {nickname "newb"}
       :all all} input]
  all)

=>
{:nickname "newb",
 :id 12345,
 :first-name "Fred",
 :last-name "Smith",
 :address {:city "Boston", :state "MA", :zip "02139"}}

[ Green box around ":all all" ]
```

So this is `:all` in practice, and this is the same binding form.  We
are going to use the same input map, so that is not going to change.
The only thing that is going to change is, they are going to put in
one of these directives and show you what it yields.

So let us look at the input, so we know what is going on.  It has
provided ID.  It has provided a first name, but also a last name.  We
never talked about last name.  And it has provided a city and a zip,
but also a state, which we never talked about.  So this is an input
that has some extra stuff.  It is not missing anything, because
otherwise the requires would all just fail.  So this is all code that
is correct.

So what do you get if you say `:all`?  Well, you get everything that
was talked about, but you see we have subbed in the nickname, because
the nickname was not supplied.  Okay?  So it has first name, but it
also has last name, and it also has state.  So this is everything that
came in, with the defaults supplied.  That is `:all`.

[Time 0:42:42]

```
slide title: :select

(def input
     {:id 12345
      :first-name "Fred", :last-name "Smith"
      :address {:city "Boston" :state "MA" :zip "02139"}})

(let [{name :first-name
       {:keys! [city & :zip]} :address
       :keys [nickname]
       :keys! [& :id]
       :or {nickname "newb"}
       :select sel} input]
  sel)

=>
{:nickname "newb",
 :id 12345,
 :first-name "Fred",
 :address {:city "Boston", :zip "02139"}}

[ Green box around ":select sel" ]
```

Okay, `:select`, right?  We are going to have just what we selected.
We say `:select sel`.  What do we get?  Nickname, ID, first name,
city, zip.  That was everything we said.  And address, right?  That is
all the structure we talked about in the destructuring form, and
nothing else.

So this is the way you get what you want so you can work in a context.
Maybe you need to call somebody who is brittle, right?  You did not
make a brittle thing, but you know there are other brittle people that
you need to talk to, right?  And they will, like, fall over if you
give them a new thing.

But why is this important?  Get in the real world.  How many people
have ever tried to update a client server system where the clients and
servers are owned and run by different people, at different time
frames, right?  Is that something you want to do with DB25 connectors?
"Oh, I have a new connector", and like, you are instantly broken,
right?  How many people have ever tried to solve that problem in a
world where you have, like, a cluster, and you are rolling updates
across a farm of machines?  So not even all your own machines on one
end are doing the same thing.  Okay?  You need stuff like this to
build systems that can do that without, like, driving you crazy.

[Time 0:44:00]

```
slide title: :excess

(def input
     {:id 12345
      :first-name "Fred", :last-name "Smith"
      :address {:city "Boston" :state "MA" :zip "02139"}})

(let [{name :first-name
       {:keys! [city & :zip]} :address
       :keys [nickname]
       :keys! [& :id]
       :or {nickname "newb"}
       :excess ex} input]
  ex)

=>
{:last-name "Smith",
 :address {:state "MA"}}

[ Green box around ":excess ex" ]
```

Okay, and finally we have `:excess`.  So excess is just the extra
stuff.  So last name we never talked about, and we never talked about
having a state in address.  And so this is the extra stuff.

[Time 0:44:15]

```
slide title: Enforcement Redux

+ throw on missing key an ok _policy_ when:
  + in the context of information flow between parts of program
    + e.g. malformed arguments (inconsistency)
  + fix program, don't expect to see again
+ throw on missing key a bad _policy_ when:
  + in contexts dealing with external info
    + malformed API call, missing data from DB query
  + should expect (forever)
  + shouldn't use exceptions for ordinary flow control
```

Okay, so now we get to something I think is super interesting, and I
am going to have to go even faster, which is enforcement.  So far we
have used exceptions, and that is an okay way to have one part of the
program say to another part of the program, that part of the program,
"You are broken."

Okay, but how many people have to deal with input that comes from
databases, input that comes from external people who are calling your
API?  How many people do either of those two things, right?  So, like,
going and looking in the database and finding that something is not
there, well, that could be because the org does not know that piece of
information.  And that is something you have to be able to, like, deal
with.  You are not going to fall over.  You should not be using
exceptions to do normal flow of control.

So there are two different policies you might want.  You want one
policy for "my program is broken", which may be a direct call, but it
may also be the database.  It could be your program is broken if you
look in the database and the ID is there, but the record was never
initialized, because your code expects this other part of your code to
initialize the database.  That is information that comes from outside
that reflects a program error, not being there.  Or you have these
cases where external things are supplying stuff.

[Time 0:45:30]

```
slide title: One Language, Two Contexts

+ internal program information
  + expected 'correct'
+ external runtime information
  + handle gracefully
+ difference in _policy_, not expression
+ enter :missing
```

So we want some other way to do this.  And this is, again, you have
one language and two contexts.  How do we talk from the language to
itself?  And how do we talk about the outside world, where we need to
be graceful?  It is the same expression of what you care about.  I
need this thing to do my job.  But if an external entity did not
provide it, or it is not in the database, some flow of control needs
to go and manage that.  Talk back to them, talk to the user, put up a
new screen, go to a second source of information to see if we can find
it there.  Not throw an exception and fall over.

[Time 0:46:03]

```
slide title: :missing Directive

+ missing required keys are collected instead of throwing
  + if keys are used in bindings, will be nil
+ result is predicative
  + will be nil if nothing is missing
+ supports programmatic handling
  + flow, reporting, retries, returns
```

So now we have this additional directive called `:missing`.  This is
going to say, instead of throwing on required keys, we are going to
collect them into a map.  We are going to hand you that map and say,
"This is what is missing."

Now, of course, if you are doing this, and you are using bindings, you
are going to have to get values for those bindings, and those bindings
will be nil.  So if you have missing stuff, you are going to have to
look at what it is, and realize that those things have been bound to
nil, because I have nothing else I could do for you there.  And you
could not have defaulted them, right, because they were required.  We
are talking about missing required keys.

But now you can do programmatic handling, and this also is
predicative, right?  If nothing is missing, `:missing` will be nil.
So you have an easy, you know, nil punning test.  If nothing is
missing, you know, we are fine.  If something is missing, go through
this path where we report, branch, log, you know, whatever.  Real
world stuff.

[Time 0:47:03]

```
slide title: :missing

(def input
     {:first-name "Fred", :last-name "Smith"
      :address {:city "Boston" :state "MA"}})

(let [{name :first-name
       {:keys! [city & :zip]} :address
       :keys [nickname]
       :keys! [& :id]
       :or {nickname "newb"}
       :missing miss} input]
  miss)

=>
{:id nil
 :address {:zip nil}}

[ Green box around ":missing miss" ]
```

So this is what `:missing` looks like, right?  Now we have a different
input, because I am not going to have everything.  And we do not have
the ID, which is super critical, nothing can happen, no other calls
can be made without it, and I can not do something important without
your zip code.  And you get this kind of unusual looking return, where
the structure has only keys.  And it is like this because we want to
support nesting, and it has the same form as everything else.  So this
is not an information conveying structure, it is a key only conveying
structure, but it is a map of maps, to deal with the nesting.  So that
is the kind of return you get.  And you will use keys to look at,
like, what exactly is missing here.

[Time 0:47:48]

```
slide title: Broadening :or

+ was - defaults for bindings
+ now - defaults for any call for value at missing key
  + i.e. in selection too
+ explicit keys are now supported as keys in :or
  + in addition to binding names
+ must refer to a key named in, or implied by, an _optional_ construct
  + remember, no defaults for required keys
```

All right, so we need to broaden `:or` a little bit.  It was just for
bindings.  Now we can talk about keywords, keys, explicitly in `:or`,
for optional things.  And you need to think about `:or` a little bit
differently.  It used to mean defaults for bindings.  Now that is a
subset.  That job is a subset of a bigger job, which is defaults
whenever this system needs a value at a key that is not there.  So
that could be when I need to supply a value for a binding, but it
could also be when I need to supply a value for one of these selection
directives, right?

So whenever the constructs need to produce a value for a key, and the
key is not there, `:or` says, "Let this be the value for that key."
So this will be what appears in `:all` and those other things.  And
remember, there are no defaults for required things.

[Time 0:48:38]

```
slide title: Beyond Binding - Selectors

+ selection outside of destructuring contexts
  + i.e. as ordinary fns
+ selector - a macro returning a fn
+ (selector map-destructuring-form)
   -> selection-fn
+ Form must contain one or more of
  + :select :all :excess :missing
+ returns selection-fn f of
  + (f amap) => selection-result(s)
```

So the last feature we have, which is very recent, in the latest thing
we shipped today, which is to say, this is cool stuff, this is really
powerful, it seems a shame for it to be locked into destructuring
only, right, which is kind of a fixed position, and it is not very
programmable.  So we have this notion of a selector, which is making a
programmable, or program useful, version of the same logic.

So `selector` is a macro.  It takes exactly the same destructuring
form I have been talking about, with exactly the same semantics I have
been talking about, and returns a function which does that same job.
It does not do any of the binding, because obviously we are not in a
binding context, but it will support one or more of these directives,
`:select`, `:all`, `:excess`, and `:missing`.  So you get a function
back from `selector`, which is a function that takes a map and gives
you the selection results.

[Time 0:49:37]

```
slide:

(map (selector {:keys [a b]
                :or {:a 0 :b 0}
                :select _})
     [{:a 1 :b 2 :c 3} {:b 2 :c 5} {:x 1 :y 1}])

=>
({:b 2, :a 1} {:b 2, :a 0} {:b 0, :a 0})
```

So using it looks like this.  I have a selector.  It looks exactly
like that binding form.  I am going to map it across these data
structures and get normalized data.  In this case, that is what I am
using it for, but you could use it for anything.  You could use it for
validation.  Map that there is nothing missing, these things.  Map all
the excess of these things.  Map a select, in this case, so I get my
normalized data with all my defaults in place.

So this is all that power, now in a programmable way.  And this is one
of the things you can do in a language like Clojure, right?  There is
not this bifurcation between, the language does this and throws
everything else away, and everything about runtime is your problem,
and you do not have, like, the same language for the two things.  You
have one language, it does both things.

[Time 0:50:18]

```
slide title: Stay Flexible!

+ tools for flexible information programming
+ for a dynamic world
+ select, don't reject
+ think about flow, conveyance, intermediaries, manifests...
+ move fast, learn
+ don't make concrete please

[ Image of a concrete mixer truck, crossed out by a red prohibition sign ]
```
![0:50:18 Stay Flexible!](InContext/stay-flexible.jpg)

So finally, I implore you to use this for good and not evil, right?
These are tools to support flexible information programming for the
dynamic context you are in.  Select things out.  Do not reject things.
Think about flow.  Think about conveyance.  You have some power maybe
you never used because you were afraid, right?  Because I would say
doing the things that this does manually is really not trivial.  It is
not like rocket science, but it is code that is easy to get wrong,
walking through nesting, using `walk`, trying to build stuff back up.

We will also, I should have said before, there is also merge deep
coming, so that you can do that algebra coming back, so you can
actually merge deep my transformation of select with excess, and get
something to pass along.

[Time 0:51:15]

I think one of the most interesting insights I had in doing this is
that I think that dynamic systems support learning as you go, right?
As opposed to static systems, which require you to be a know-it-all.
You have to know it all before it compiles.  And that is not like big
systems.  You never know everything that is going to happen in a big
system.  So you can learn.  You are interactively developing.  You can
see all of your values.  You can develop inside the middle of your
running program, with your database loaded.  All those things.

But you do have the ingredient -- I do not actually know what is in
concrete, but what is in concrete is here, right?  You could make
concrete.  So please just do not do that.  But otherwise, have fun,
and thanks for coming.

[Time 0:52:03]

```
slide title: Thanks!

[ Image of the Clojure logo ]
```

[Audience applause]
