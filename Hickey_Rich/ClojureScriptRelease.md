# ClojureScript Release

* **Speaker: Rich Hickey**
* **Meeting: Clojure/nyc - July 20, 2011**
* **Video: [https://www.youtube.com/watch?v=tVooR-dF_Ag](https://www.youtube.com/watch?v=tVooR-dF_Ag)**


[Time 0:00:00]

```
slide:

[ Image of the Clojure logo ]
```

[Audience member: Everyone got quiet all of a sudden.]

Alessandra Sierra: It is the power of an actor's voice, man.  I can
command a room.  [tbd]

All right, well, everyone is quiet, so we might as well start.  Hi,
everybody.  Thanks for coming.  My name is Stuart Sierra, if you do
not know me.  Eric Thorsen, who organizes this group, could not be
here tonight, but we have Rich Hickey, which is just as good.

[Audience laughter]

So, we also thank you to Google.  Where is Andre?  Thank you for
hosting us in this space, and giving us lots of awesome bandwidth that
is letting us do a live stream of this event for the first time ever.
How many people are watching?  We have got 175 people watching the
stream.  It is my biggest audience.

I will try to post a recording sometime later.  Before we start, any
general sort of user group type announcements?  People looking to hire
Clojure people?

[Time 0:01:18]

[Audience member: I was just going to say, if you can not get enough
of Clojure talks and Stuart's mellifluous voice, he is going to be
giving a talk on Clojure and the expression problem at LispNYC on
August 9th.]

Alessandra Sierra: Yeah.

[Audience member: So, lispnyc.org.]

Alessandra Sierra: Yeah, that is right.  If you did not hear, I am doing a
talk on Clojure here at LispNYC, I do not know if it will be in this
room, on August 9th.  Will it be here?

[Audience member: It will be at Meetup.]

Alessandra Sierra: At Meetup, right.  OK.  Yeah, any other announcements?

I am supposed to remind you, we are always looking for speakers for
both Clojure/nyc and LispNYC.  So if anybody is interested in one of
those, send a message to Eric or Brian.

[Audience member: Clojure Conj.]

Alessandra Sierra: I will get to that, in chronological order.  So next
week, Aaron Bedra and I will be at OSCON doing Clojure talks.  Then on
September 18th, we will be teaching Clojure workshops at Strange Loop.
And then two days later, on the 20th, Rich will be giving the keynote
at Strange Loop, in St. Louis?  Yeah, St. Louis.

And then, of course, Clojure Conj is November 10th through 12th.  Get
your tickets now, still in the early bird rate.  And you can also, if
you are interested, sign up for training for three days prior to the
conference.

And I think that is everything.  So unless there are any other
announcements or things that people want to bring up, I will turn it
over to Rich with something new.

[Time 0:03:02]

Rich Hickey: Thank you.  So thanks, everybody, for coming.  I want to
talk about something that is a lot of fun today.  I hope everyone will
find it interesting and useful.

[Time 0:03:14]

```
slide:

Clojure ...

          rocks

JavaScript ...

          reaches
```

It has to do with Clojure.  And I imagine everybody here, being
Clojure users, has a favorable impression of Clojure, but there may be
some new people.  But Clojure users tend to think it is a good thing.

What about JavaScript?  What is JavaScript's number one feature?

[Audience member: inaudible answer]

No.

[Audience laughter]

JavaScript is everywhere.  Yeah, so these are two interesting facts.

[Time 0:03:58]

```
slide title: ClojureScript
```

And what I want to talk about today is something we are calling
ClojureScript, which, as you might imagine, is Clojure that runs on
JavaScript.

[Time 0:04:05]

```
slide title: Why ClojureScript?

+ JavaScript is the only programming
  technology in key environments

  + e.g. the browser

  + has the greatest reach in mobile

  + but is not very robust

+ While demand for sophisticated
  applications increases
```

So why would we do this?  Why do we need something like this?  Well,
it is certainly the case that not only does JavaScript have a lot of
reach, JavaScript has exclusivity in several places, in particular on
the browser.  There is no other programmable technology on the
browser.  And JavaScript is the most portable technology in a bunch of
other places, particularly mobile.  So if you want to write a portable
mobile application, JavaScript is the key way to do that.

However, even its proponents would admit that JavaScript itself is not
particularly robust in several areas.  And while it is possible to
write robust JavaScript programs, doing that, well, falls to the user.
A lot of discipline is required.

At the same time, while we have this pervasive JavaScript that is not
so robust, we are having increasing requirements placed upon
applications, right?  We want more sophisticated applications on the
phone, more sophisticated applications in the browser.  In particular,
things that are true applications, moving away from the HTTP paradigm
of hypertext and page driven applications, to resident applications
that sit in the browser on an enduring basis, update the screen, talk
to services, not page oriented at all anymore.  And people want those
applications to do what desktop applications used to do, which puts a
lot of pressure on the applications, and in turn on JavaScript itself.

[Time 0:05:43]

```
slide title: Rationale

+ Clojure is arguably simpler, more powerful
  and more robust than JS

+ JS VMs getting faster

+ Clojure on JS empowers developers
```

So the rationale behind this is pretty simple.  I think, and I think
Clojure users would find, and many other people might find, that
Clojure is just a simpler, and more powerful, and more robust tool
than JavaScript.  And when you couple that with the fact that the
JavaScript VMs are getting higher performance implementations every
day -- I mean, it is essentially an arms race going on in JavaScript
VMs -- the opportunity presents itself to take Clojure and have it run
on these VMs, because they are strong enough and fast enough to run
Clojure.

So by doing that, we will empower developers to write these
sophisticated applications with a higher degree of robustness and more
power.

[Time 0:06:27]

```
slide title: Strategy

+ Compile (a substantial subset of) Clojure to
  JS source

+ Leverage best-of-breed JS approaches

+ Look beyond the browser
```

So the strategy overall is a pretty simple one, and one that is taken
by other languages as well, targeting JavaScript.  We will compile, we
do compile Clojure, a substantial subset of Clojure, and we will talk
about the details of what is there and what is not later, to
JavaScript source.

In addition, one of the strategic goals of ClojureScript is to
leverage some of the best of breed approaches to doing JavaScript
application development.  And they involve tools that Google has
developed.

The other thing we want to do is make sure we are not targeting just
the browser, right?  We said JavaScript has all this reach.  Certainly
the exclusivity lies in the browser area, but it is being used
elsewhere.  The availability of the V8 engine from Google, and its use
in things like Node, presents the opportunity to run JavaScript in a
bunch of other environments.  People are embedding JavaScript in
databases.  There is a bunch of places where JavaScript is the
extension language.  We want to reach all of these things.  It is not
a browser-specific play.

[Time 0:07:28]

```
slide title: Non-Objectives

+ Complete Clojure

+ Portable large applications

+ Browser REPL demos etc

+ The target is production applications
```

There are some things that we are not trying to do, and we are not
going to try to do.  One is to completely implement every single
feature of Clojure.  There are some that just do not make sense.
There are some where the more modern features of Clojure replace some
of the older features, so we probably will not do some of those.

Another non-objective is to make large applications portable.  Just
like Clojure reaches both the JVM and the CLR, the intent there was
never to have you write this large program on the JVM, and take the
large program and run it on the CLR.  That is not the point of Clojure
being on these different platforms.  The point of Clojure being on
these different platforms is, you need to target the JVM, or you need
to target the CLR, or you need to target now JavaScript.  What do you
do?

Well, you want to bring a certain skill set to bear.  And if you have
a skill set in Clojure, you can bring it to bear in all three places.
In fact, there are not many languages that can target all three
places.  In addition, you can have substantial libraries that you can
bring to bear in all three places, particularly libraries that involve
algorithms.  On the other hand, you are not going to try to make a UI
work in all three places, or database code work in all three places.
And there is not actually a need for that.  That is a theoretical
feature that nobody needs, so that is not an objective for us.

[Time 0:08:47]

Another non-objective is that this is not about getting Clojure to run
in the browser so people could try Clojure, and try a REPL in the
browser.  It is not a demo tool or anything like that.  It ends up, as
most large Lisp applications realize, you know, Lisp has always had
eval, but eval has always been something that you did not really use
very often in production.  You know, if you were, you sort of were not
getting it, and particularly when you have a compiled Lisp like
Clojure.

And so the same thing is true here.  So we are not trying to replicate
the development capabilities of Clojure on the JavaScript platform.
And you will see how that breaks down when we look at the particular
features.  So the target here is production applications.  We are
trying to make a version of Clojure you can use to write applications
that run every bit as well as something you would write by hand in
JavaScript, but with a lot more concision, with the power of macros
and a bunch of other Clojure facilities.  It is not a toy kind of
thing.

[Time 0:09:42]

```
slide title: Tactics

+ ClojureScript in Clojure(Script)

+ ClojureScript on (Google) Closure
```

So that is the strategy we are taking.  There is a couple of tactics
we are going to use to do it.  One tactic is that ClojureScript is
going to be, and is, written in Clojure and itself only.  No
JavaScript.  The other is that ClojureScript is delivered with and on
Google's Closure toolset.  And there are a lot of very significant
advantages we get from doing this.  So these are the two tactical
approaches we take to this effort.

[Time 0:10:14]

```
slide title: ClojureScript in Clojure(Script)

+ Compiler written in Clojure

+ Macros written in Clojure

+ Library written in ClojureScript

  + No JavaScript source files
```

So what are we talking about when we talk about ClojureScript in
ClojureScript?  The compiler itself is written in Clojure.  When you
write macros for ClojureScript, you write them in Clojure.  The
compile time environment is a Clojure environment.  And it will then
in turn compile to JavaScript, and that is where the libraries run.
The libraries for ClojureScript are written in ClojureScript, all the
way down.

There is no equivalent -- if you are familiar with the Clojure
implementation, there is a substrate that is written in Java, which
consists of a bunch of the core data structures, like the sequences,
and the maps, and vectors, and sets, and then the compiler.  You know,
boot.clj is a -- or core.clj now -- is sort of a bootstrap file that
sort of defines the rest of the language in itself.  But there is this
Java layer.

We are not replacing that Java layer with a JavaScript layer.
ClojureScript is written completely, the library is written completely
in ClojureScript, including the data structures.  And we get that, as
you will see in a second, because we have deftype and protocols at the
bottom.  So there is no JavaScript source files for ClojureScript.

[Time 0:11:33]

```
slide title: CinC

+ Core abstractions are protocols

+ Data structures are deftypes

+ Excellent mapping to JS under the hood
```

So, you know, we have talked about Clojure in Clojure many times, and
this is the first implementation of Clojure in Clojure.  It happens to
have a different back-end target.  But this is sort of, you know, a
lot of the design work underneath datatypes and protocols was based
around, you know, what would you need if you wanted to implement
Clojure in itself?  This is the proof of that, because ClojureScript
is written in itself in terms of protocols and deftype.

So all of the abstractions that were interfaces on the Java side for
Clojure are protocols in ClojureScript, which is what you really want.
And it is quite a beautiful thing.  We will look a little bit at the
code, but it is a lot of fun.

And all the data structures, the Clojure data structures, maps and
vectors and sets, are written in terms of deftype.  So again, we have
a lot of power right out of the gate in the core clj file when we are
booting up.  We have enough power to define the fundamental data
structures of the language in itself.

And it ends up that the mapping to JavaScript for these core features,
deftype and protocols, is very good.  It is very straightforward.  It
is not awkward.  It has not got a lot of layers.  What you end up with
are ordinary JavaScript types and ordinary JavaScript functions, which
is a beautiful thing.

[Time 0:12:55]

```
slide title: REPL

+ Written in Clojure

+ Hosts embedded Rhino

+ Compiles to JS on the fly

  + Rhino evals
```

From a development time standpoint, of course, Clojure is a Lisp, and
we expect to have an interactive development environment.  We have one
for ClojureScript.  There is a REPL.  The REPL is written in Clojure.
So you start up in Clojure, and you start a ClojureScript REPL inside,
or from, the Clojure REPL.  I will show you that later.

Currently we leverage Rhino, which ships with Java 6 and higher.  Was
it in there earlier?

[Audience member: Java 6.]

Yes, 6.  So there is embedded JavaScript in Java available, so we
target that.  We compile to JavaScript on the fly, send it to Rhino
for evaluation, and it just feels like a Clojure REPL.  It is a
beautiful thing, except for the performance of Rhino.  But it is a
growth area.  We have the potential to replace the Rhino engine with
V8 running in Java, which people have done.  So we could do that.

[Time 0:13:48]

```
slide title: Google Closure

+ Production Code

+ Closure Compiler

  + virtually all of Google's JS goes through this

+ Closure Library

  + Used by Google Gmail, Maps, Docs, Sites,
    Books, Reader, Calendar, Photos, Google+
```

Now, a couple of meetings ago here, I gave a little micro talk on
Google Closure, and if you were here, I am sorry, you are going to
hear it again.  So, unfortunately, we have two things named "closure"
in the world, although Clojure was released first.

[Audience laughter]

Some of my friends call Google Closure "Closer".  But I will call it
Google Closure, or maybe G-Closure.

Google has released an interesting set of tools for JavaScript
development called, collectively, Closure with an S.  And I am going
to talk about only two parts of that.  One is a compiler, and the
other is the library.  These are production tools that Google uses
every day on their biggest properties, on their biggest applications,
for their real meat and potatoes work.

The Closure Compiler is a compiler from JavaScript to JavaScript.  We
will talk a little bit about why you might want to do that, and what
it can do for you.  And the library is a large JavaScript library.
This is the stuff they actually use in all of these apps.  Google+ is
the hot new thing, and some of the leads have mentioned the fact that
it is built on the Closure Library.

[Time 0:15:06]

```
slide title: Why Give Google Closure Away?

[ The first five bullets are crossed out ]

+ Be cool

+ Make friends

+ See if it sticks

+ Not using it anymore

+ Sucker community into maintaining

+ They want the web to win as an application
  platform
```

When I look at these tools, I think of them as absolutely things that
most companies would consider to be competitive advantage kind of
tools.  So why has Google given them away?  There is many possible
reasons you see companies give away technologies, and I think most of
them do not apply here.

I think Google sincerely is motivated by having better, richer, more
powerful web applications be developed, and have given away their best
tools for doing it.  They are not throwing something over the wall.
This is not something that they have abandoned.  They are actively
developed.  They are not trying to dump it on the community for a
maintenance job.  They have another motivation, or several other
motivations, but fundamentally they want the web to win.  And that is
part of the story for ClojureScript.  It is for developing
applications on the JavaScript platform.  And that is what these tools
are for.

[Time 0:16:07]

```
slide title: Closure Compiler

+ Optimizing Compiler

  + Whitespace only

  + Within-function

  + Whole program (advanced mode)

+ Try it:

  + http://closure-compiler.appspot.com/home
```

So let us dig into the tools.  The compiler, the Closure Compiler,
Google's Closure Compiler, is an optimizing compiler in the
traditional sense.  It is not merely a minifier.  It does things that
look like minification, right?  It does whitespace removal.  It can do
within-function name shortening, and things like that.  But the key
feature of the Closure Compiler is that it is capable of whole program
optimization, in something they call advanced mode.  There is a link
here, you can try it.  I will talk a little bit more about this.

[Time 0:16:40]

```
slide title: Another Minifier, yawn

+ No!

+ Closure compiler _does_ symbol replacement

  + but also expression rewriting,
    transformation

+ Dead code elimination

  + read as: uncalled code elimination
```

So they threw these things out into the public a while back, and
people looked at the compiler and the libraries.  They looked at the
compiler and they said, "Oh, this looks like another minifier."  And
you can use it that way.  So they pointed it at their stuff and said,
"Oh, look at it minify."  And as a minifier, it is 5%, you know, plus
or minus, from the stuff you are already using for minification.  It
does do that.  It does symbol replacement, and it does it just about
as well as anything else.

But to think about it as a minifier is really to miss the point.  As
an optimizing compiler, in particular as an optimizing compiler to
which you are going to submit your entire program, it is able to do
whole program optimization.  It is able to say, "I see you wrote this
function, but you never call it.  So I can get rid of it."  That is a
lot more getting rid of, potentially, than turning foo into f.  And
that is what it does.  So it does dead code elimination in the large.
It really does uncalled code elimination for your whole program.  And
the results are dramatically smaller than minification can do.

[Time 0:17:56]

```
slide title: Why Whole Program Optimization Matters

+ Libraries

  + Large libraries

  + Many libraries

+ Sum of many minified libs is large again

+ What % of each lib do you use in one app?

  + Diminishing returns from delayed loading
    and modularity efforts
```

Why would you care about something like this?  I mean, why do you
care, right?  Everybody minifies their libraries.  You look at these
libraries, you are like, "Well, this is pretty tiny.  This got down to
15K, and 40K, and 30K."

The reason is that as you are looking to make more sophisticated
applications, you are going to need both larger libraries and more
libraries at your disposal.  But think about your average application,
right?  It does some UI.  It does some data interaction.  It may talk
over communications channels, right?  It may have some data structure
manipulation.  It may use a little bit of a bunch of different
libraries, but it will rarely use all of them.  And as you bring more
or larger libraries into play, and they are only minified, your
footprint is still the sum of the minified sizes, and you can not get
around that.  So you can not really fix that, but whole program
optimization can.

[Time 0:18:55]

```
slide title: Making it work

+ Convention, and lots of it

  + Welcome to Javascript!

  + Trickiness abounds - string access to
    properties, exporting, side-effects

+ Google's conventions not widely followed

+ What if we had a Javascript-emitting
  language that always emitted advanced-
  mode compatible code?
```

However, to do this well requires a lot of discipline.  In other
words, the other experience people had -- so people looked at the
compiler and they said, "Oh, this is a minifier", right?  And the
whole program optimization kicks in in a mode called advanced mode.
So people flip advanced mode on.  They are like, "Ooh, cool, this must
be better than minification.  I will turn it on."  And everybody found
that their programs could not make it through advanced mode.  Advanced
mode said, "I can not deal with this."  And so they said, "Advanced
mode does not work.  Why would Google make this sophisticated
optimizing compiler with an advanced mode that does not work?"

Of course it works.  It does not work on your code, because your code
was not written to the set of conventions it expects.  And that is
part of the whole trick with JavaScript.  I do not care what you are
doing with JavaScript.  You may not be targeting a whole program
optimizing compiler, but whatever you are doing with JavaScript, it
requires a whole bunch of discipline.  Using any particular JavaScript
library requires adapting their conventions for using JavaScript.

It is the same with Google's compiler.  It expects you to take a
certain approach to using namespaces, a certain approach to doing
dependencies, a certain approach to structuring your code.  And when
you do that, you have given it the recipe it needs to optimize your
program.  So if you take an arbitrary program, it can not do a good
job.

[Time 0:20:17]

It requires convention in your authoring of JavaScript.  And there is
a lot of trickiness to that, right?  You can write something and you
can give it a name, and it can make that name go away.  OK, but what
if some other part of your program, you are accessing that same
property by string?  Well, it better not have minified it, right, or
that string access will not work.  So how do you talk to your compiler
about what you are exporting to the users, that needs to be kept, you
know, intact, and what you can minify?  It has conventions for all
those things.  But unless you learn them and use them, you do not get
the benefits.

So it begs the question, right?  That sounds like a lot of work and
discipline.  Of course the Google engineers do that, and they get
these benefits.  But as a consumer of this that does not work at
Google, and does not have an environment and community around using
this tool, how would you do this yourself?  It would be pretty
difficult.  But what if you were using a language that automatically
produced code in this form?  That would be pretty cool, I think.

[Time 0:21:18]

```
slide title: Closure Library

+ Huge!

  + UI, events, DOM, communications, testing,
    algorithms and data structures...

  + Packaging and dependency resolution

+ Yet, not

  + Symbiotic with Closure compiler

  + Your app will include only the code it uses

    + require lib != use all of it
```

Now we flip to the other side, which is the library.  OK, this is a
huge JavaScript library.  It has stuff for everything.  It has UI.  It
has XML.  It has JSON stuff.  It has got all kinds of event handling
things.  It has DOM manipulation.  It has got mathematics and
collections.  And it is enormous, and full of useful facilities, which
have been tested in production applications by Google.  It has a
packaging system and a dependency resolution system, which are very
good.

And yet it is not huge.  Why is it not huge?  I mean, it is plainly
huge.  It is like hundreds of thousands of lines of JavaScript code.
It is gigantic.  It is not huge because it was written with these
conventions.  It is completely designed to be compiled by Google's
Closure Compiler.  You can take this giant library and say, "Include
the giant library", and then write hello world, and get a 300-byte
JavaScript file, because it said, "Oh, unused, the whole library.  I
will eliminate it."  And so that is really great.

So again, they threw this stuff over the wall.  People looked at the
compiler and said, "Oh, this is a minifier, and advanced mode does not
work on my code.  Yawn."  Then they looked at the library and said,
"Oh my God, this is another giant JavaScript library.  It looks like
it was written by Java programmers.  I do not want to do this.  I want
to use my tiny minified cool kids stuff."

That is completely missing the point.  These two things were made to
be used together, and when you use them together, it is much more
powerful than anything you could cobble together from libraries you
found on the Internet, right?  It is just not even the same game.  And
this is Google's approach.  You really only get the benefits from
combining the two things.

But it is really a game-changing thing to say, requiring a library,
saying "I use this library", does not imply pulling everything it has
in it in against your application.  When you separate those two
things, you can make completely different decisions about how you use
libraries, and what libraries you choose to use.  You are not afraid
of a large library.  You are not afraid of using a lot of libraries in
your program.

[Time 0:23:37]

```
slide title: Whole-program Optimization for the Win

+ Google has decided this is the key to
  delivering

  + rich applications

  + over thin wires

  + to memory constrained devices

+ Given away sophisticated tools for making
  that work
```

So I consider this to be an absolutely winning strategy, and obviously
Google does, because that is what they do.  They have decided it is
the right way to do rich applications, and deliver them in the
memory-constrained and wire-delivered environments that they target.
And I think they have given away really stellar tools for doing this.
And they are tremendously underappreciated.

[Time 0:24:05]

```
slide title: ClojureScript on (Google) Closure

+ Emits advanced-mode compatible code

  + encapsulates conventions

+ Participates in dependency system

  + maps Clojure namespaces to Google's
    optimizable format

+ Profit! - whole-program optimization and
  large library support
```

So what does this mean for ClojureScript?  ClojureScript is built to
run in a way, it compiles code that is built to be symbiotic with
this, just like their library is, right?  So their library is already
symbiotic with their compiler, but you have to write JavaScript code
by hand that also is, to get the benefits.  So if you use
ClojureScript, it emits code that is compatible with advanced mode.
It only emits code that is compatible with advanced mode.  It is a
permanent objective of ClojureScript to emit code that is compatible
with advanced mode.  You do not have to think about that.  It
encapsulates all the conventions that are required to do that.

In addition, it bridges the gap to the dependency system.  So another
critical thing that Google's Closure Compiler requires is that you use
the dependency system, because it needs to know the dependencies,
right?  If it is going to do whole program optimization, it has to be
able to find your whole program.  How could it do that?  Well, you
have to either enumerate what your whole program is, or it has to have
a way to look through dependency require calls and provide calls, to
see what is actually being used.  And so what ClojureScript does is
preserve Clojure's namespace model, preserve the namespace construct,
and emit things that make sense to Google's Closure Compiler, and are
compatible with this library.

And I think there is a tremendous amount of benefit to be gained from
doing this.  In particular, ClojureScript gains, by taking this
approach, whole program optimization, and the ability to target large
libraries, of which it is a contributor, right?  Clojure comes with a
bunch of large library, and we want you to be able to use as much of
it as you want, without having a giant footprint.  And that is what
you get.

[Time 0:25:47]

```
slide title: Find Out More

[ Image of the covers of two O'Reilly books, "Closure" and
  "Clojure", each with a bird on the front ]

"The O'Reilly [kloh-zher] book  -
you know, with the bird on the front"
```
![0:25:47 Find Out More](ClojureScriptRelease/find-out-more.jpg)

If you are interested in how [kloh-zher] works, just get the O'Reilly
book with the bird on the front.

[Audience laughter]

Easy to do.  You sort of can not go wrong now.  It is actually quite a
good book.

But if you do want the full story about Google Closure, the Closure
book, with the S, is a good description of Google's Closure, and I
think it is terrific stuff.

[Time 0:26:20]

```
slide title: What's There

+ Compiler

+ REPL

+ Primitives

+ Arity overloading

+ Macros
```

All right, so I did not come here to talk about the idea of
ClojureScript.  I came here to talk about the reality of
ClojureScript.  So what have we got?  We have a compiler that compiles
ClojureScript to JavaScript.  Optionally, you can also run the Google
compiler on that and get whole program optimized JavaScript.  We have
a REPL.  It does what you expect, and I will show you that later.  We
have all the primitive operations that make sense, which is most of
them.  We have arity overloaded functions, all the stuff you expect
from Clojure.

You have macros.  You have full-fledged macros, just like Clojure
macros.  In fact, many of the macros for ClojureScript are just sort
of imported by theft from Clojure, and just work, which is really
terrific.  So you have all the power of a Lisp in having syntactic
extensibility.  You have an interactive development environment.  So
this feels like Lisp to me.

[Time 0:27:21]

```
slide title: What's There

+ Seqs, maps, vectors, sets

  + and much of supporting library

+ Symbols, keywords

+ Destructuring

+ Regex
```

You have got the Clojure data structure set.  You have sequences, and
maps, and vectors, and sets, and most of the library for this is in
place.  So you can go in there, assoc, conj, map, concat, all that
stuff is working.  You have proper symbols and keywords, so you can
write code that uses symbols and keywords, and have that all work
correctly.  Destructuring works.  You have access to regex in a
compatible way.

[Time 0:27:50]

```
slide title: What's There

+ deftypes

  + core datatypes

+ protocols

  + all abstractions

  + extend-type, extend-protocol

  + can extend primitives e.g. string, nil, default

+ Both defined in terms of primitives
```

Down underneath the hood, you have deftype.  Deftype works.  All the
core datatypes, as I said before, are written in it.  Protocols are
present.  So all the abstractions are written in terms of protocols.
You can use them for yourself.  Extend-type and extend-protocol work.
And you can extend JavaScript primitives like string and number.  You
can extend nil.  And you can extend default.  You have a way to
specify defaults for protocols.  So the protocol story is completely
sound here.

What is interesting and somewhat different about ClojureScript versus
Clojure is, for instance, in particular, protocols in Clojure are
written in terms of a fairly sophisticated and large set of Clojure.
So it is kind of hard to bootstrap Clojure on protocols.  In
ClojureScript, I implemented protocols in such a way that they are
defined in terms of the primitives that the compiler can emit.  So you
have protocols at the very beginning of core.cljs, as we will see,
which is very exciting.

So the definition of ClojureScript in terms of itself is not like sort
of that really weird part at the top of core.clj where we have
nothing, right?  You start at the top of core.cljs with deftype,
protocols, and macros all working.  So the implementation of
ClojureScript in itself is quite pretty, and a lot of fun to hack on.

[Time 0:29:18]

```
slide title: What's There

+ 2500+ lines of core lib

+ clojure.string

+ clojure.set

+ clojure.walk

+ clojure.zip
```

What else is there?  There is over 2,500 lines of core code in,
running, ready to go.  So tons of it.  clojure.string is there.  The
clojure.set library is there.  clojure.walk is there.  clojure.zip is
there.  And just to get an idea of sort of what it takes to move stuff
over: one morning somebody said, "I think we need clojure.walk", and
somebody else said, "I think we need clojure.zip".  And an hour later
somebody said, "Well, we have got clojure.walk", and somebody else
said, "We have got clojure.zip".

Any kind of algorithmic code like that is an easy walk to get running,
and I expect the rest of the libraries to fall into place rather
quickly.  So that is fun.  clojure.walk was about a two-line change,
yeah.

[Time 0:30:04]

```
slide title: What's There

+ Reader

  + Why, given JSON?

    + Sets, keywords, symbols

    + Metadata

  + Great fit when Clojure on the server
```

And of course, once people know how ClojureScript relates to Clojure,
it will be relatively easy to write libraries that run without change
on both.  But, you know, you might find a Clojure library that has a
little bit of Java-ism in it, that you have got to hide somehow so it
does not leak over.

There is a reader, a reader for Clojure data, because -- I do not even
know why I have to ask this question to a Clojure room -- why not
JSON?

[Audience laughter]

We know why not.  Clojure data is just a much richer format than JSON.
You have got -- well, first of all, you have to use strings for
everything [in JSON], right?  You have keywords and symbols.  You have
sets.  You have metadata.  So if you are writing client-server,
client-service applications in Clojure on the server and ClojureScript
on the client, it is just a terrific story.  You are just going to
have all the fun you want.  Send Clojure data over and start using it
on the other end.

It has been fun.  We have been debugging a demo app, and we are like,
"I wonder what is in that data structure."  We just print it to the
log, and in the JavaScript console we are seeing Clojure data.  And we
just cut it out of that, paste it in the REPL, and eval it.  It just
works.  It is really sweet.  So there is the reader.

[Time 0:31:26]

```
slide title: What's There

+ Namespaces

  + integrated with Google Closure provide/
    require

+ compile-file, build project, including

  + deps calculation

  + invocation of Google Closure compiler
```

What else have we got?  We have got namespaces.  They work as you
expect.  You have an ns form.  It does less than ns in Clojure.  It is
circumscribed somewhat, but it is so that it integrates with Google
Closure.  So you can declare namespaces.  That turns into Google
provide calls.  You can require Clojure libraries and Google
Closure-compatible libraries, including all of Google Closure, using
require.  You just say, "require goog.math", and boom, you are ready
to rock with Google's math library.  And you can use the namespace
syntax to use it.  It is very sweet.

We have some of the, you know, higher level build tools.  You can
compile files.  You can compile whole projects, including the ability
to do the dependency calculation that is required by Google's
compiler, and invoke Google's compiler on the entire project.  So with
a single thing you can say, "Build this thing in advanced mode, spit
out the JavaScript thing at the other side", which is really terrific.

[Time 0:32:32]

```
slide title: What's Not (yet)

+ Full collection persistence

+ defrecord

+ multimethods/hierarchy

+ Full numerics

+ Testing

+ Misc core library
```

We are not done.  There is a bunch of stuff that is not in place yet.
In particular, the first cut of the collections are oriented towards
small collections, so they do not have all of the mechanisms for doing
full persistence.  So if you put a million things into them, they will
not have that nice preserving-your-performance behavior.  But it is
certainly our intention to do that.  We just have not done that yet.
We wanted to get all the interfaces up and get the library running,
and that is all working.  Of course, making it fully persistent under
the hood is sort of an optimization, which we intend to do.

Defrecord is not yet there.  We do not have multimethods yet, but it
will be straightforward to do that.  We do not have the full numeric
suite yet.  You know, we have sort of ordinary JavaScript numbers,
which means we have double arithmetic in place at the moment.  We have
not brought over the testing facilities.  Of course, we want to
integrate with Google's testing facilities, and do stuff that makes
sense for browser-based testing, and things like that.  So that will
be probably a little bit different in ClojureScript.

And there is all kinds of little miscellaneous pieces of the core
library still to be done.  You know, we are pulling them in as we need
them, and as people say, you know, "Well, I am going to go take on,
you know, the predicates", and things like that.  But a lot is there.

[Time 0:33:47]

```
slide title: What Won't Be

+ Thread-related things

+ eval and runtime compilation

+ structs, proxy, Java type-stuff

+ Runtime reification of

  + Vars, namespaces, protocols etc
```

There are some things that are not going to be in ClojureScript.  In
particular, JavaScript is not a threaded runtime, so a lot of stuff
around threads makes no sense.  So we are not going to have those
things.

In addition, and this is probably more important to understand, there
is not going to be a runtime compilation environment.  We are just not
doing it, right?  Clojure is the compilation environment, not
ClojureScript.  There is no eval.  It is not the objective of this
thing to write a web hosted IDE or anything like that.  So there is
none of that.  We do not have structs, and will not have structs, or
proxy, or any of the Java type stuff.

I guess another important point I should make here is that the target
for this is, you know, ECMAScript 3, period.  That is the thing that
has the reach.  ECMAScript 5, ECMAScript tomorrow, those things will
never have this reach, or if they do, it will take a long time for
them to get it.  So our target is what is out there now.  Just like
Clojure, right?  What is the benefit of Clojure?  It runs everywhere
Java runs now, not future, think, maybe, later.  Same thing with
ClojureScript.  It targets a JavaScript baseline that everybody
supports.  So even though JavaScript may talk about type this and
that, and maybe we will have bridges to that, we will never require
that in our implementation.

[Time 0:35:10]

The other thing that is not there is, there is no runtime constructs
for Vars, namespaces, or protocols.  A lot of these things are used by
development time and compile time environments.  In other words, there
is typically in Lisps this merging of your dev experience and your
runtime experience.  And sometimes you tap into that.  But often you
are just sort of taking advantage of the fact that -- you are more
often taking advantage of the fact that my runtime is available at dev
time, than you are taking advantage of the fact that my dev time
environment is available at runtime.  Does that make sense?  And so we
do not actually have the latter.  We have the former, we do not have
the latter.  So we do not have that stuff, and we will not have that
stuff.

[Time 0:35:55]

```
slide title: It's Alpha!

+ Bugs

+ Missing bits

+ Rough edges

+ Work to do
```

I should be clear, this is still new.  It is very new.  The target is
for production use.  It is not ready for production use.  But there is
nothing to our mind that keeps us from thinking that it is going to be
quite suitable for production use.  It is just a matter of some more
effort.  But it is at a good state, obviously.  I just enumerated a
whole bunch of stuff that works.  It is totally ready for people to
play with it, and that is why we are here.

So there are some bugs.  There are definitely missing bits, as you
will see.  There are some rough edges on things.  Like, occasionally
we see we have ported a function and not gotten all the arities in
place, and things like that.  Some arity checking.  There is a bunch
of things that we would like to make better, which will be obvious if
you try it.  So that is OK.  There is more work to do.

[Time 0:36:41]

```
slide title: Who Did This?

+ Clojure/core and friends:

  Aaron Bedra, Alan Dipert, Alex Redington

  Bobby Calderwood, Brenton Ashworth

  Chris Houser, Devin Walters, Eric Thorsen

  Frank Failla, Michael Fogus, Jess Martin

  Luke VanderHart, Chris Redinger, Jonathan Claggett

  Stuart Halloway, Stuart Sierra, Tom Hickey
```

A lot of work was done already, though.  It has been done, and I would
really like to give my sincere thanks to this team of people who
worked on it, which is the members of Clojure/core and a bunch of our
friends.  It started as a personal effort by me, and I opened it up to
core and some other people.  Obviously you can not start from scratch
with, you know, hundreds of people participating.  But, you know, we
are ready now to share that.

So I would like to thank everybody here, and give a special thanks to
all of them, because they spent their Friday time and their spare time
putting this together over the last couple of months.  So, yay, go
team.  Thank you all for being awesome.

[Time 0:37:28]

```
slide title: Participating

+ This is a Clojure/dev project

  + all with Clojure CAs welcome to participate

+ Plenty to do

  + Libraries

  + Environment

  + Tooling
```

And so, I do not say most things are awesome, so I really mean that
they are awesome.

However, just to be clear, this is a Clojure project.  It is under the
Clojure CA.  All the normal rules apply.  It is released under the
Eclipse license.  It is just like Clojure.  I am sure Stu is busily
trying to get the repo --

[Audience member: I am trying to fork it right now.]

-- copied right now, so everybody can start playing with it.  So it
will be on Clojure's GitHub repo as soon as he finishes.

[Audience member: We have hardcore forking action.]

Hardcore forking action, right?  That sounds inappropriate somehow.

[Audience laughter]

[Audience member: It is up.]

[Audience member: You want to tweet that?]

No.

And of course, we could definitely use help moving forward.  There is
a lot left to do.  There is more libraries to be ported.  There is
completeness stuff.  There is testing.  There is things we would like
to do around the environment and the tooling.  We have got everything
started, and we have a bunch of pieces in place, as you will see.  But
the more the merrier.  This is really a killer tool.

[Time 0:38:29]

```
slide title: Face Time

+ The Conj!

  + Nov. 10-12 Raleigh, NC

  + With training: Nov. 7 -12

  + http://clojure-conj.org/

+ Core Fridays
```

In addition to the ordinary participation things, I would also like to
remind you about opportunities to interact in person.  The first is,
the Conj is coming up in November.  You should get your early bird
tickets now.  It is a discount, do not let it go.  You will end up not
getting the discount.  It also helps us, you know, estimate things as
to attendance, and how much we will need of this and that.  So get
your Conj tickets.  It was so good last year, and I expect it to be
even better this year.  And we do have the training option now, so if
you want to come early and get training, if you are not a Clojure
expert, there will be plenty of experts there.  I expect that training
to be really good.

Another thing that is kind of new: I talked about the fact that we did
this on Fridays.  It ends up that the core team pretty much has
Fridays to work.  Everybody has day jobs and other things that they
are doing, but the companies that they work for sponsor open source
Fridays, and the core team chooses to use their core Fridays to work
on Clojure.  It ends up that sometimes people are in the neighborhood
in Raleigh and want to stop by, and a couple of people have stopped
by, including a few people on that list, and joined us on Fridays to
work on ClojureScript.  And this is something that we would like to
try to make more of.  So if you think that you might be in the Raleigh
area, and you are a Clojure dev, and you have signed the CA, and you
might be interested in working with the core team -- am I saying
something wrong?

[Audience member: No, no.]

OK.

[Audience member: Well, Durham.  It is Durham.]

[Time 0:40:00]

The Durham guys are so picky.

[Audience member: It is still the Raleigh area.]

In Durham.  I am seeing Raleigh here, so I keep saying it.  Relevance
is actually in Durham, which is a swell place.  And if you are in
Raleigh, you are actually pretty near Durham.  If you are in either
Raleigh or Durham, or think you might be, and you are a Clojure dev
that signed the CA, and might have time on a Friday, you might want to
work right next to the core team.  That is something that might be
arranged with some advance communication.  So that is an invite that
has been opened, which I think is quite cool, and the people that have
done it have had a lot of fun.

[Time 0:40:36]

```
slide title: Demo

+ REPL

+ Compilation

+ Web app

+ CLI app
```

Oh, now I am supposed to show you this.  Time for a demo.

[Audience member: I am going to try to move the camera.]

That means I have to switch away from this.  This looks horribly
distorted on my screen.  Can you see the bottom?  You want that bigger
too?

OK, oh, I am actually already in here.  Let me get out of this.

[Time 0:41:24]

So right now, can everybody see the bottom?

[Audience member: Kind of, sort of.]

This is always bad.  You can say "no" out loud if you can not.

[Audience member: The Internet is saying they are having trouble
seeing it.]

I am not sure we can fix it.

[Audience member: That could be a clarity issue.]

[Time 0:41:44]

```
slide:

[ Image of Emacs, with a file of examples above a Clojure REPL ]

(require '[cljs.compiler :as comp])
(def repl-env (comp/repl-env))
(comp/repl repl-env)
;having problems?, try verbose mode
(comp/repl repl-env :verbose true)
;don't forget to check for uses of undeclared vars
(comp/repl repl-env :warn-on-undeclared true)
```

Yeah, so right now I am in the Clojure REPL.  So I just started
inferior-lisp the ordinary way, and I have Clojure.  I am just going
to manually start ClojureScript, so you can see what that is.  But the
ClojureScript compiler is a Clojure thing, and I am going to require
it ordinarily, like that.  This REPL environment is something that we
use to communicate with Rhino.  It has some stuff in it that they want
to see.  And finally we start a REPL with that environment, and that
sends all of ClojureScript's core source code through Rhino, which, as
I said before, is not particularly peppy.  And then we get this
prompt, which is now the ClojureScript prompt.

And of course, you do not need to go through this multi-step thing.
There is a script in the repo that just starts the ClojureScript REPL.
It does both of these steps, and you start with this prompt.  And
everything you type here -- oops, not up there, down here -- does
something different.  Or not.  Hopefully not.

[Time 0:42:47]

```
slide:

ClojureScript:cljs.user> (+ 1 2 3)
6
```

But what happened here was, this form was read by Clojure, compiled by
Clojure, the JavaScript was sent to Rhino, it was evaluated, the
result was printed in ClojureScript, and that string got printed here,
but not by them, by ClojureScript.  So we have printing facilities in
ClojureScript.

So it does the kind of stuff that you expect.  You can see some stuff
here.  I am just saying "eval expression".  As I put my cursor up, it
does the thing below.

[Time 0:43:27]

```
slide:

(+ 1 2 3)
([1 2 3 4] 2)
({:a 1 :b 2} :a)
({1 1 2 2} 1)
(#{1 2 3} 2)
(:b {:a 1 :b 2})
('b '{:a 1 b 2})
```

So, you know, that is the stuff you expect, right?  You can call maps
like that.  Oops.

What is this one?  Oh, that one does not work.

[Audience member: inaudible comment]

How about that guy?  That one is weird.  No.  Somebody is not happy.

[Time 0:43:49]

```
slide:

[ Image of a long Rhino and Java stack trace in the REPL ]
```

We have new, longer stack traces.

[Audience laughter]

Since that was the one thing, you know, we really felt people needed
from Clojure, was longer stack traces.

I hope somebody did not break me right before my demo here.

[Audience member: It all works at Rich's house.]

[Rich restarts the REPL]

[Time 0:44:28]

And maybe because I restarted.  Let us hope.  There we go.  It all
works perfectly.  It is just because I loaded some code, and I did not
restart this thing.  So, my fault.

[Time 0:44:55]

```
slide:

(goog.global/parseFloat "1.234")

(defprotocol Foo (foo [x]))
(extend-type string Foo (foo [s] (count s)))
(foo "string")
```

So that is cool.  But, you know, even more interesting things work,
right?  So can we see this still, this bottom here?  So this is, you
know, interop calls, right?  parseFloat, that works.

This is particularly fun, though.  Defprotocol works, and extend
string, JavaScript string, to the protocol.  We can even see what it
compiled.  There is a mode where you can see everything that is
compiled, and all the JavaScript that is compiled.  And then we can
call foo on string.  We defined foo to be the count.  And so
protocols, extend-types, extend JavaScript primitive types, all that
stuff works.

[Time 0:45:26]

What else did I say I would do?  Compilation.  I am not actually going
to hand compile anything, but I do want to show you the results of
compilation, so you can sort of see what happens.  This is the
ClojureScript directory over here.  So when we compile all of core,
which I can show you -- let us look a little bit, let us look at that
briefly, so you can see what we started with.

[Time 0:45:53]

```
slide:

[ Image of core.clj in Emacs ]

(import-macros clojure.core
 [-> ->> .. and assert comment cond condp
  declare defn defn-
  doto
  extend-protocol fn for
  if-let if-not let letfn loop
  or
  when when-first when-let when-not while])
```

So we have two things that constitute the core of ClojureScript.  One
is the set of macros that are used.  So you will see, this is core.clj
for ClojureScript.  This is way too much code, so it is wrapping.  But
it defines a macro called import-macros, and actually steals all these
macros from Clojure, right?  So the arrow macros, dot dot, and,
assert, comment, cond, condp, declare, defn, doto, extend-protocol,
fn, for, if-let, all of these macros worked out of the box with no
modification, right?  We just stole them.  They work in ClojureScript
right away.  And then there are custom versions of some of the macros,
like extend-type is different.

I am sorry this is wrapping so terribly.  I would almost rather drop
the font so it was not so out of order.  Would people prefer that?

[Audience member: I think it is probably as small as people will be
able to see.]

All right, so this wide stuff just gets wrapped massively.  Let us see
how core works.

[Audience member: inaudible suggestion about truncating lines]

Sure, tell me where I do that.

[Audience member: Meta-X toggle truncate lines.]

Oh my gosh.

[Audience laughter]

Truncate lines.  All right, it worked.  That is beautiful.  It just
gets better.

[Time 0:47:20]

So you write your macros in Clojure.  And macros, remember, are just
transformations of forms to forms, right?  Of data to data.  Clojure
can still do that, and can do it on behalf of ClojureScript.  Woo-hoo!

All right, the other big component, and the much bigger component, of
ClojureScript is core.cljs.

[Time 0:47:50]

```
slide:

[ Image of core.cljs in Emacs ]

(ns cljs.core
  (:require [goog.string :as gstring]
            [goog.string.StringBuffer :as gstringbuf]
            [goog.object :as gobject]
            [goog.array :as garray]))

(defn truth_
  "Internal - do not use!"
  [x]
  (js* "(~{x} != null && ~{x} !== false)"))

(defn type_satisfies_
  "Internal - do not use!"
  [p x]
  (or
   (aget p (goog.typeOf x))
   (aget p "_")
   false))
```

So this is ClojureScript code.  This is not Clojure code.  Everything
that you see here is being compiled by ClojureScript.  So all these
forms and primitives are accepted.  So namespaces work like that.  You
will notice we are requiring JavaScript libraries with require forms,
because we have unified namespaces and Google's convention for
packaging and dependencies.

There is a couple of little portals to raw JavaScript.  There is a new
js* primitive to expose the things that we do not end up exposing in
ClojureScript.  Nasty things like this, and the way truth works in
JavaScript.  I am not going to ever expose that in ClojureScript.  So
if you need to use it, you can just drop down.  But you can see, the
js* primitive is really cool, right?  What is it doing?

Some string coolness.  It is doing interpolation.  But what is it
putting in there?  Because I can tell you, this x is not the symbol or
string x in compilation.  It is this nasty munged thing.  So it is not
merely interpolation, it is actually interpolating things with
knowledge of how names resolve in the scope in which it is used.  So
it is a very powerful tool.  So we have defn, we have defs, we have
metadata on things.  I mean, this looks like Clojure code to me.

[Time 0:49:28]

```
slide:

(defprotocol ICollection
  (-conj [coll o]))

#_(defprotocol IOrdinal
    (-index [coll]))

(defprotocol IIndexed
  (-nth [coll n] [coll n not-found]))

(defprotocol ISeq
  (-first [coll])
  (-rest [coll]))

(defprotocol ILookup
  (-lookup [o k] [o k not-found]))

(defprotocol IAssociative
  (-contains-key? [coll k])
  #_(-entry-at [coll k])
  (-assoc [coll k v]))

(defprotocol IMap
  #_(-assoc-ex [coll k v])
  (-dissoc [coll k]))
```

But look, right away, we did not define defprotocol, we are using
defprotocol.  Here are all the abstractions of Clojure: associativity,
right, dereferencing, metadata, being able to reduce, being able to
seq, being able to print, right?  All those ideas that underlie
Clojure, and the way Clojure works, why everything works together, is
based around the fact that these abstractions are polymorphically
implemented by the library.  They are all protocols.

[Time 0:49:58]

```
slide:

(extend-type nil
  IEquiv
  (-equiv [_ o] (nil? o))

  ICounted
  (-count [_] 0)

  IEmptyableCollection
  (-empty [_] nil)

  ICollection
  (-conj [_ o] (list o))

  IIndexed
  (-nth
   ([_ n] nil)
   ([_ n not-found] not-found))

  ISeq
  (-first [_] nil)
  (-rest [_] (list))
```

And then we can start extending.  Like, we extend nil.  So the
implementation of nil for all these protocols is right here, which is
a beautiful thing.

[Time 0:50:06]

```
slide:

(extend-type goog.global.Date
  IEquiv
  (-equiv [o other] (identical? (.toString o) (.toString other))))

(extend-type number
  IEquiv
  (-equiv [x o] (identical? x o))

  IHash
  (-hash [o] o))
```

We can extend capital letter, you know, uppercase types from
JavaScript.  We can extend primitive types of JavaScript.  And, you
know, and then this is -- well, so here is array seq.  So here we have
extended array to participate in the things that it knows how to
participate in.  So all that gook, if you have ever looked at the
Clojure implementation, right?  I could do things with some types,
because I own them, and I could make them derive from my interfaces.
But the built-in types, I could not modify.  So I always had to have,
"If it is a Java this, do that.  If it is a Java that, do the other."
That all disappears, because now we have defined the abstractions as
protocols, and we can extend anything using protocols.

And then it just goes on and on.  First, rest, blah, blah, blah.  It
is a beautiful thing.  But it is more beautiful because there is
nothing else.  There is no JavaScript.  There is no big library of
other gook.  The entire definition for everything is right here.  Of
course, this is a huge file.  It is just going, and going, and going.
Maps, and whatever, and all the key stuff.  Partition.  More, more
stuff.  Printing.  Atoms.

[Time 0:51:19]

[Audience member: Was that all written by hand, or did you partially
mechanize the generation of this?]

This is written by hand.  Yeah, mostly copying and pasting from the
source code.

And we have some tests here, and stuff like that.  So before we get to
the tests, whatever, it is a lot of code.  It is, whatever, 2,600
lines of code.

[Time 0:51:50]

```
slide:

[ Image of a file manager window, with the file selected: ]

core.js   366.0 KB
```

So this is a great example, right?  Because when you compile this
file, you get a 366K JavaScript file.  And then Google has two modes
of the compiler, simple mode and advanced mode.  Simple mode does just
whitespace elimination and pretty printing.  So rather than show you
the output of the compiler, I will show you the output of core simple.

Oh, it is already loaded here, so I should just do that.  So, why do
you not switch this, reread -- no, it says -- oh wait, it has changed
on disk.  This is what messed me up before.  There we go.

[Time 0:52:28]

```
slide:

[ Image of the generated JavaScript in Emacs ]
```

So it turns into this boatload of JavaScript.  This, in simple mode,
absolutely everything you wrote in your source is compiled to
JavaScript.  So you can see all the compilation of everything.  We are
not going to talk really about implementation details today, but this
just goes on and on and on.

[Time 0:52:53]

```
slide:

[ Image of the file manager window, with these files selected in turn: ]

coresimple.js         336.6 KB
coreadvanced.js        39.6 KB
coreadvanced.js.zip     6.4 KB
```

But what is cool is advanced mode.  So that is 300K.  Now, you could
minify this all you want, but it is not going to turn to less than,
you know, 200K through ordinary minification methods.  But look at
core advanced.  It is only 40K.  And in fact, if we say compress this
thing, does that work?  It is 6K.

What happened?  What happened was nothing.  We did not call anything,
right?  So our baseline footprint is, you know, in other words, the
amount of code we can not get them to remove because we did nothing is
just this 39K at the moment.  And actually, we are still working on
making that even smaller.  And so what is fun is, you can keep adding
functions to core.cljs, and core advanced does not change.  It does
not get bigger.  You keep adding, it does not get bigger.  That is the
magic sauce here.

[Time 0:54:03]

So that is the results of compilation.  What else are we doing?

[Returns to slide: Demo]

Oh!  Well, it would be nice if it ran on the web somehow.  So there is
a sample here.  I guess I will show you the app, and then we can talk
about it.

[Time 0:54:27]

```
slide:

[ Image of a web browser, with a page titled "TwitterBuzz: A ClojureScript
  Demo".  The page has a leaderboard and a timeline, both empty. ]
```

What might be a good thing to look for in the Twitter space?

[Audience member: ClojureScript.]

Do you think people are talking about ClojureScript?

[Audience member: Yeah, I have got it on the screen.]

On the Internet?

[Audience member: Yeah.]

Let me make this as big as I can.

[Audience member: You may need to do it as a hashtag.]

I do not think so.

[Audience member: The question is, are you going to be able to get
connected?]

Oh, you better not have used up our --

[Audience member: None of us are connected.]

The problem with this is that Twitter only lets you talk to it only so
often.  And so once it has decided it has heard from you often enough,
it will lock you out.  Is anybody using the app, actually using the
app, from this IP address?  If anybody on the team is here, you have
to stop [tbd].

[Audience member: No, we are not.]

All right.  I do not think it is going to let me in as long as it is
doing this.  Let me rebuild it.

[Time 0:55:29]

```
slide:

[ Image of a terminal ]

cljsc src > twitterbuzz.js
```

So we have two kinds of tools for doing builds.  This is the command
line one.  This is really slow right now, because it has to load Java,
then it has to load Clojure, then it has to load ClojureScript through
Rhino, then it compiles to JavaScript, then it has to run Google's
Closure Compiler.  So -- is it done?  No.  It takes a long time.  I
think that is all.  But we have a build thing that runs in the REPL,
where a bunch of those steps have already been done, and the
turnaround time there is sub-second compiles.  And of course,
compiling to Google's Closure is optional.

So, oh, I should have done this, should I not have?

[Audience member: Yeah, you killed it.]

Let me try that one more time.  Now I have nothing to say while this
one goes on.

[Audience member: So seriously, it probably is, if you have an app
that is using the Twitter API, we are probably all sharing the same IP
address, and getting booted off.  I just killed my seven apps that
were using it.  Sorry.]

Yeah, it does sort of limit you by your source IP, right?

[Audience member: I thought it was by account.]

[Audience member: No, it is definitely source IP.  We were in the same
room, we were all [tbd] together.]

[Time 0:56:52]

```
slide:

[ Image of the TwitterBuzz page.  User pictures are nodes in a radial graph,
  with lines between the users who mention each other. ]
```
![0:56:52 TwitterBuzz](ClojureScriptRelease/twitterbuzz.jpg)

Hey, there you go.  Look at that.

So what this app does is, it just asks Twitter for the results from a
Twitter tag, and keeps track of who tweeted what, but also who
retweeted and mentioned who else.  And it builds a graph of the
relationships between people's tweets.  So we can see here that
disclojure also [tbd].

[Audience member: Hey, you picked a bad one.]

I will hover over disclojure.  Let us see if there is somebody happier
here.  He is probably retweeting Stuart, saying the same thing.

[Audience member: I did not say that.]

[Audience laughter]

[Audience member: You are mousing too fast.]

I am?

[Audience member: There you go.]

OK, so, and then it polls Twitter as often as they will let us, and
updates this graph, replacing people as they become sort of the
leaders of the conversation, and people start following them.  So it
is a cool thing.  It is not rocket science or anything, but it is
written completely in ClojureScript.  There is no JavaScript.  It uses
the Google Closure libraries.  It can be compiled in advanced mode,
producing a single JavaScript file.  And let us look a little bit at
--

[Audience member: How many lines?]

I do not know.  Let us look.  Somebody will have to tell me how to do
line count in Emacs.

[Time 0:58:29]

Well, there is a bunch of files.  So one of the cool things is, you
are not all concerned about files, right?  "Oh, I do not want to have
that many files.  What is the browser going to cache?  Oh, blah blah
blah."  That is all gone, right?  You have as many files as it makes
sense from your development perspective, because what is going to
happen to it all?  It is all going to go through this meat grinder
that is the Google Closure Compiler.  It is going to spit out one tiny
little thing.  So there is actually several files.  I do not even know
how many files.  There is six or seven files.

We can look at -- the core thing is one of these two files.  No, it is
this one.

[Time 0:59:06]

```
slide:

[ Image of the TwitterBuzz core.cljs in Emacs ]

(ns twitterbuzz.core
  (:require [goog.net.Jsonp :as jsonp]
            [goog.Timer :as timer]
            [goog.events :as events]
            [goog.events.EventType :as event-type]
            [goog.dom :as dom]))
```

Right, so it is just beautiful stuff.  Require Google network code,
and timer code, and events code, and DOM code, and set up state with
Clojure literals, right, and have an atom for our state, because we
are still going to do state the right way in ClojureScript.

[Time 0:59:18]

```
slide:

(def state (atom initial-state))

(defn add-listener [old-state k f]
  (let [l (-> old-state :listeners k)]
    (assoc-in old-state [:listeners k] (conj l f))))

(defn register
  "Register a function to be called when new data arrives specifying
  the event to receive updates for. Events can be :new-tweets or :graph-update."
  [event f]
  (swap! state add-listener event f))
```

Even though it is a single-threaded thing, it is still saner to do
this.  And believe me, we have seen the benefits from doing this just
in this little tiny app, right?  You do not have to care about
aliasing when you use immutable data structures.  And you do care
about aliasing even in a single-threaded app, right?  Because one part
of your app is like, "I would like to remember this."  The other part
of your app is like, "I would like to change that."  Right?  Now you
are screwed.  It does not matter if they take turns,
single-threadedly.  That does not work, right?  This state model still
has value here.

So we have an initial state, we have listeners, and it just looks like
Clojure code that does this job.

[Time 1:00:00]

```
slide:

(defn update-graph [graph tweet-maps]
  (reduce (fn [acc tweet]
            (let [user (:from_user tweet)
                  mentions (parse-mentions tweet)
                  node (get acc user {:mentions {}})]
              (-> (assoc acc user
                         (assoc node :last-tweet (:text tweet)
                                     :image-url (:profile_image_url tweet)))
                  (add-mentions user mentions))))
          graph
          (map #(select-keys % [:text :from_user :profile_image_url]) tweet-maps)))

(defn num-mentions [user]
  (reduce + (vals (:mentions user))))

(defn update-state [old-state max-id tweets]
  (-> old-state
      (assoc :max-id max-id)
      (update-in [:tweet-count] #(+ % (count tweets)))
      (assoc :graph (update-graph (:graph old-state) (reverse tweets)))))
```

Adding mentions, updating the graph, right?  This is nice, right?  Do
I have to do that in every window?  Toggle whatever?  Yikes.  That is
a lot of typing.  All right, well, you can mostly see this, like this.
So this is sort of the main infrastructure.

[Time 1:00:33]

```
slide:

(defn draw-graph [{:keys [locs mentions]} text]
  (let [canvas-size (. g (getPixelSize))]
    (. g (clear))

    ; Draw mention edges
    (doseq [[username {ux1 :x, uy1 :y}] locs
            :let [x1 (unit-to-pixel ux1 (.width canvas-size))
                  y1 (unit-to-pixel uy1 (.height canvas-size))]
            [mention-name mention-count] (:mentions (get mentions username))]
      (when-let [{ux2 :x, uy2 :y} (get locs mention-name)]
        (let [x2 (unit-to-pixel ux2 (.width canvas-size))
              y2 (unit-to-pixel uy2 (.height canvas-size))]
          (.drawPath g
                     (-> (. g (createPath)) (.moveTo x1 y1) (.lineTo x2 y2))
                     edge-stroke nil))))
```

Then we have a file for the drawing bits.  So there is some
configuration things and some background stuff, but this is the basic
canvas drawing code right here.  And it is a combination of interop
and Clojure code.  It is just like what you are doing on the JVM,
right?  You leverage the platform, you leverage the Clojure data
structures.  It is the same kind of recipe, it is the same kind of
power.  Drawing the avatars, and things like that.  We register a
callback, so when the data changes, we repaint, that kind of stuff.

[Time 1:01:10]

```
slide:

(ns twitterbuzz.radial
  (:require [clojure.set :as set]
            [goog.math :as math]))

(defn get-mentions
  "Returns the set of mentions for k in mentions-data"
  [mentions-data k]
  (-> (get-in mentions-data [k :mentions])
      keys
      set))

(defn get-descendants
  "Given child-fn (a map of parent to child), and k, return the
  set of all k's descendants. Set includes k."
  [child-fn k]
  (loop [kids #{k}
         check #{k}]
    (let [[c] (seq check)]
      (if c
        (recur (into kids (child-fn c))
               (into (disj check c) (remove kids (child-fn c))))
        kids))))

(defn weight
  "Weight of node, given child-fn (mapping of node to set
  of kids)."
  [node child-fn]
  (if-let [kids (seq (child-fn node))]
    (reduce + (map #(weight % child-fn) kids))
    1))
```

Then there is an algorithmic component, which is this radial -- the
algorithm for doing the radial layout is in here.  And this is pure
algorithm code, right?  You write this code in the REPL.  You test it
in the REPL.  You hand it data literals.  You do not have to go into
the browser to see what happened.  You just interact in the REPL.  And
so doing this work is here.  So it is really simple.  Getting the
mentions, right, the descendants calculation, calculating the weight,
which is a tree dive, right, and the basic layout thing, which I do
not understand, because it is too big a function, he says, needling.

[Audience laughter]

But it works.  And the coordinate conversions.  So the cool thing is
that this is the kind of stuff you will not be afraid to do in
ClojureScript.  You have some algorithmic stuff.  Like, the first cut,
because I was familiar with it and nobody else had some free time, I
tried to do the layout with a simulated annealing approach, right?
Which is a cool thing for optimizing.  Back then we were trying to
show all the relationships with everybody.  It ends up being a really
crappy way to do this, and it looked bad.  So we changed it to this
one.

[Time 1:02:23]

```
slide:

(let [init state
      init-score (energy state)
      step (fn step [{:keys [state score best best-score t] :as ret}]
             (loop [next (permute state) t (inc t)]
               (let [next-score (energy next)]
                 (if (> (prob score next-score (temp t)) (random))
                   (let [ret {:state next :score next-score :t t
                              :best (if (< next-score best-score) next best)
                              :best-score (min next-score best-score)}]
                     (lazy-seq (cons ret (step ret))))
                   (recur (permute state) (inc t))))))]
  (step {:state init :score init-score :best init :best-score init-score :t 0}))
```

But, you know, it is just so sweet.  I am writing simulated annealing
that can run in the browser, using Clojure.  It is like ten lines of
Clojure.  This is the entire inner loop of a simulated annealing
algorithm.  You will be able to do stuff like this.  You will not even
care that it is JavaScript.  You will not have any fear of, "I do not
know if JavaScript is really good for that kind of thing."  Because
you have Clojure.

I do not know how to count all the lines in the directory.  It is not
too many.  Most of the stuff is in those two other files.  We do not
even use this one anymore.

[Audience member: It is too bad Clojure is not suited for command line
usage, because then you could write a program with that, that would
enumerate all the files in the directory.]

I know, that would be cool.  It is too bad.

[Audience laughter]

[Time 1:03:02]

[Returns to slide: Demo]

Who is on first?  That is the extent of our routine, by the way.  And
[tbd] told me to shut up.

[Audience laughter]

So that -- let us see if this is still going.

[Returns to the TwitterBuzz page, which now has more users in the
graph]

Yeah, look at this.  More people are talking.  And, oh, Stu is now the
center of the universe over here.  What did you say, Stu?

[Audience member: I said, "Retweet, and you will appear in the demo."]

Oh, no!

[Audience laughter]

Some people.

[Audience member: I thank all my fans.]

[Time 1:03:35]

So, you know, this is nice, the Google stuff is really nice, and, you
know, you can use CSS on it.  And it is not what people are using,
right?  People are using libraries, you know, from other places.  But
Google is using it, and there really is a ton of stuff here.

You are not limited to this.  But if you want to use a little library,
you have got to figure out how to get it to play the game.  There are
two ways.  One is, it could actually play the game, and be designed
for this.  The other is, if the library is not too far off, you can
write these descriptor files to describe the library to the Google
Closure Compiler, so then it can know what the dependencies are, and
how to do the name elimination.  And they have done that for libraries
like Dojo.  So if you want to use Dojo, you could do it, and it would
play the whole game.  And in the Google Closure book, you can see the
recipe for doing that stuff.  So that is that.

And yeah, so we said we would do something else.  It will be over here
somewhere.

[Time 1:04:32]

So one of the other things that Clojure struggles with -- obviously
you can not run Clojure on the browser until something like this --
but one of the other things that Clojure is not so great at, nor are
any other JVM languages, is command line apps.  Because the JVM
startup time dominates your tiny little program.  In addition, it is
hard to make a tiny little program.

But V8 is quite fast.  And V8 runs at the command line.  V8 has been
used for things like Node.  And V8 works with ClojureScript just fine.

[Time 1:05:10]

```
slide:

[ Image of a terminal ]

node nodels.js src samples

...
samples/twitterbuzz/src/twitterbuzz/anneal.cljs
samples/twitterbuzz/src/twitterbuzz/core.cljs
samples/twitterbuzz/src/twitterbuzz/layout.cljs
samples/twitterbuzz/src/twitterbuzz/leaderboard.cljs
samples/twitterbuzz/src/twitterbuzz/radial.cljs
samples/twitterbuzz/src/twitterbuzz/showgraph.cljs
samples/twitterbuzz/src/twitterbuzz/stats.cljs
samples/twitterbuzz/src/twitterbuzz/timeline.cljs
...
```

And so this is a little bit of ClojureScript written against Node
libraries.  So this is going to run Node, load ClojureScript, load
this ClojureScript, or load this ClojureScript compiled JavaScript
file, and enumerate the directories, these two directories.  I will
just do that again.  So that is much more responsive than starting
Java.

So you can do that.  So we can target V8.  You can run V8 command line
apps.  You can compile for that purpose.  And it is just another
example of using, you know -- another example of the reach of
JavaScript is actually command line.  So I think it will be a good way
to do that.  And we are just starting this side.  There is a lot of
little tricks involved in running with the Node libraries, and things
like that.  But it is certainly possible, and it certainly starts
fast, right?

All right, that is my demos.

[Time 1:06:12]

```
slide title: Summary

+ ClojureScript is

  + Clojure's client story

  + Clojure's mobile story

  + Clojure's CLI scripting story

+ The power of Clojure

  + The reach of JavaScript
```

So to summarize, I think that ClojureScript is the way Clojure reaches
the client.  I think it is the way Clojure reaches mobile.  I think it
is a suitable tool for Clojure to do command line work.  And it
satisfies the thing the first slide said, right?  It is the power of
Clojure everywhere you can, you know, run JavaScript.

And I am hoping it will really enable people to do sort of next
generation development in these environments.  You know, given a tool
with macros, and the ability to write DSLs, and, you know, the ability
to generate code to run on the client that is just that
straightforward.  In other words, think about ClojureScript as a
target for your DSL.  It is really quite sound, and a lot easier to
emit and manipulate than strings.  So I am hoping to see some new and
really interesting applications.  And I guess we will throw it open to
questions.

[Time 1:07:15]

Yeah?

[Audience member: So persistent data structures work well with the
JVM, because the VM is very efficient at allocating and releasing
small objects.  Can you make a comment about the performance of those
types of VMs that run JavaScript?]

Right.  So the question is, the persistent data structures work well
on Java, because Java is good at small object allocation and clean up,
garbage collection.  What about these JavaScript VMs?  The JavaScript
VMs are getting incredibly good at the very same things, because they
have to be, because it is the same game there.  So we have not done
any performance testing of V8, but the tests of V8 against Java will
be the same for ClojureScript as they are for JavaScript.  V8 is, you
know, is competitive.  So I expect the persistent data structures to
perform really well.

Other questions?

[Time 1:08:12]

[Audience member: How do you -- the arbitrary keys, how do you guys
make that work?]

Arbitrary keys?

[Audience member: You might put a vector to set.  It is like the thing
that drives you insane in JavaScript, you only have strings as keys.]

Yeah, we do not have that problem.

[Audience laughter]

[Audience member: inaudible comment]

It is tricky.  No, I mean, you have to implement hashing and equality,
and the basic rudiments, and then you can build on top of those.  I
will say, though, that the implementation is extremely clever, right?
We are trying to leverage the fact that we are running on top of an
environment that was made for dynamic languages.  That is not true of
the JVM.  So the JavaScript environment in particular has fixnums.
Most of the sophisticated JavaScript VMs have fixnums.

In addition, well, we will take Google V8 as an example, because they
have been very explicit about what they do.  They have a strategy for
making object access, you know, constant time, by compiling little
micro internal classes as you build up an object by hand.  So you keep
adding properties to an object, and it says, "Well, you know, if I
ever see somebody have those same properties in the same order, I will
just pull out this class I already filled, where I know, if you ask
for number foo, that is slot two, and I do not do any lookup, I just
pull out slot two."

We have made the Clojure maps that have strings, symbols, or keywords
as keys, and are small, directly mapped to that, so you get that
optimization.  And only when they have non-string keys do we end up
with a proper hash and equality based thing.  So you get it all.  And
that will only be made better as we take the third step, which is,
when you get large, you will switch to a system like the one that is
in Clojure, for the hash based trees of trees.  You will have
everything you want.  Big data structures, small data structures that
work.  You know, using maps as objects will work, just like
JavaScript, and using maps as collections will work, just like
Clojure.

[Time 1:10:30]

Yes?

[Audience member: question about tail calls in the JavaScript VMs,
partly inaudible]

The presumption is not, because I would not change Clojure if suddenly
JavaScript had that.  Oh, so, I am sorry, the question is, do the
JavaScript VMs have tail call elimination, and if not, how do we deal
with it?  We already dealt with it in Clojure.  We do not presume it
is there, and so we do not presume it is here.  You have loop/recur,
and all the normal facilities.

But the semantics of Clojure were baked when I made the decision to
target the JVM, and not to have tail calls.  So I do not believe that
tail calls should be treated as an optimization.  I believe they
should be treated as a semantic promise, if you are going to have
them.  So Clojure has never made that promise, and ClojureScript does
not make it either.  Yes?  No?

[Audience member: I was agreeing with you, because I guess that is
what Scheme did, after all.  Except that it made the other decision,
but it is, again, semantic.]

Right.  But Scheme made the promise, and therefore you can really
leverage it.  You can write different kinds of code that way.

Other questions?

[Audience member: When you guys get slow in questions, I am going to
open it up, because there are people on IRC that would love to ask
questions.  So you guys have first dibs because you are here, but you
have got to use it.]

[Time 1:11:43]

Yes?

[Audience member: partly inaudible, if we have arrays of doubles, how
fast does that work?]

They are as fast as JavaScript can do.  I mean, JavaScript has a lot
of -- so the question is, what about numerics, and the performance of
numerics, and arrays of numerics?  JavaScript has, you know, a number
type which is essentially a double, but most of the implementations
also have internal fixnum logic, in the classic dynamic language
optimization.  And so we are just letting them do that.  It is as good
as it is.  ClojureScript can not make JavaScript do anything it does
not already do.

[Audience member: Your slides from today will be available?]

Yes, I will make the slides available.  I will take some questions
from the Internet.  We will go back.

[Time 1:12:38]

[Audience member: Can I ask a different kind of question?  If there is
a runtime error in the browser itself, what does the diagnostic look
like?  Does it look like anything useful, or is it completely
cryptic?]

I guess it depends on how you handle it.  I mean, there are
exceptions, and we throw exceptions, and then you have to decide what
your strategy is in your application, right?

[Audience member: No, no, not in that sense.  But is there a way I can
map what the browser tells me back to my ClojureScript program?]

[Audience member: Like Closure Inspector?]

Yeah, there are some tools available in Google's toolkit for doing
mapping.  They are used to map back to the original JavaScript.  We
are still investigating whether or not we can map back to
ClojureScript.  But we do not have that yet.

[Audience member: Work in progress, then.]

It is an open area, right.  Yeah, it is definitely one of the tricky
things about compiling to another language.  So, get it right.

[Audience laughter]

[Time 1:13:43]

All right, now let us take a question from the Internet.

[Audience member, from the Internet: What is the interop with things
like jQuery, YUI, and Underscore.js?]

OK.  It depends on the library.  As I said before, there is a recipe
in Google Closure land for describing libraries to the Google Closure
Compiler.  The libraries can not be too far off from what Google
Closure can optimize.  And the purpose of these extern files is to
describe the library to the compiler, describe the dependencies to the
compiler, describe the names that are exported by the library to the
compiler, so that it will not get rid of that stuff, or munge it.  And
when that can be done, you can use the library transparently.

If you can not use the library transparently, then you will not get
the benefits of whole program optimization, but you can still make
calls.  I know that Dojo has been done, and jQuery has not.
Apparently, so far, the story in Google world is that jQuery is not
compatible with advanced mode, somewhat fundamentally.  I have no idea
what the details of that are.  I know some people are trying to do it.

[Time 1:14:58]

On the other hand, I would say that your attachment to these
JavaScript libraries should be relaxed, if nothing else, right?  What
does jQuery do?  It does three things, right?  It encapsulates the
difference between DOMs on different browsers.  It provides a
declarative abstraction for DOM manipulation.  And it provides sugar
for JavaScript, for the access to that.

Now, we are in ClojureScript.  Do we need sugar for JavaScript?

[Audience laughter]

We are like chocolate syrup, whipped cream, and cherries, and
sprinkles, and everything, right?

[Audience laughter]

So we do not need sugar for JavaScript.  And we have macros.  It is
just like your own, like, hot fudge machine.

[Audience laughter]

Do we need DOM encapsulation?  Do you think Google has a library that
encapsulates the difference between DOMs on browsers?  Do you think
they might need something like that?  Do you think it might be decent?
Yeah.  OK, so that is covered by Google's library.

Which leaves what?  Declarative access to the DOM.  Now, jQuery may
have done a perfectly good job of that.  Would there possibly be a
Clojure twist on that, that might be more intuitive and idiomatic for
Clojure use?  I see people, like, their light bulbs already go: "I
could beat jQuery."  I am expecting libraries that provide jQuery-like
capability to be written in ClojureScript.  So it is a mixed answer.
There will be libraries that work, and ones that will not, but you
should have an open mind.

[Time 1:16:52]

[Audience member, from the Internet: Using my evil power to pick
questions, someone says, core.logic?  As he looks over to the author
of core.logic.]

[Audience laughter]

[Audience member: That will take some time.]

It will take some time.  Although I think, to the extent you are using
protocols and deftypes, it will be straightforward.  You will probably
just have to suck out a lot of, you know, some of the, all the type
hinting, the type stuff.  I do not know, though.  I do not know.
Because the thing is, you can put some of the types in there, and
ClojureScript just ignores them.

[Audience member: inaudible comment]

Yeah, right now.  Another thing that everybody should be aware of is
the fact that Google's Closure Compiler actually can do static typing
for JavaScript that is suitably annotated.  For instance, the
ClojureScript compiler -- I am going to say "closure" so many ways
today -- the ClojureScript compiler does emit some annotations that
are already consumed by the Google Closure Compiler, like for arity
purposes.  And the potential exists to emit more.  In fact, the first
statically typed version of Clojure might actually be ClojureScript
emitting type hints so that the Google Closure Compiler can do the
checking.

[Time 1:18:00]

Other questions, from anywhere?

[Audience member: Clojure in Clojure?]

Yes, so there were questions about, does this move us --

[Audience member, from the Internet: Yeah, several questions related
to Clojure in Clojure.  Is this moving us closer?  Is this the first
step?  What is the relationship?]

I think this is a great story for Clojure in Clojure, right?  This is
a demonstration that Clojure in Clojure is possible.  It is also a
demonstration of what is required at the bottom.  I would say that my
experience in having designed and implemented the bottom of this is
that I would need to get Clojure protocols lower than they are
currently in Clojure, because they are defined in terms of a lot of
Clojure, and they need to be defined in terms of primitives.  On the
other hand, that is not impossible.  So yeah, this is definitely a
recipe for how that might be done, and an experience, if nothing else,
gives us experience in how to do it.

[Time 1:18:54]

[Audience member, from the Internet: So, question, how long has
ClojureScript been in development?  Clarification: hammock time or
coding time?  Yes, both, please.]

[Audience laughter]

Hammock time or coding time?  [tbd] units of time.  I can not tally,
like, hammock time.  It has been a long time.  You know, there is a
sense in which the design of protocols and deftype are about Clojure
in Clojure, and enabling this kind of thing.  So that is a very long
time.  Actual work on the compiler, I do not know, what is that, three
months ago, maybe?  Somewhere in the last three months, in terms of
typing in ClojureScript code, and calling it ClojureScript.

Other questions?

[Time 1:19:38]

[Audience member, from the Internet: Here is an interesting one.  How
feasible is it to hoist the compiler into the browser?  There is
another question about embedding cljs in a Clojure web app.  I am not
sure if those are related.]

So these are both questions about putting the dev environment in the
runtime.

[Audience member: Yeah, that was listed as a non-objective.]

Right.  So I can not stop anybody from doing it, but I am not going to
do it.  I do not need it.  I do not think people actually need it.  So
that is a thought exercise or whatever, but it is not something that
is a core objective.

[Audience member: That does prevent you from defining functions on the
fly.]

At runtime, right.

[Audience member: Someone is already volunteering.]

[Audience laughter]

Other questions?  There is no way somebody is not going to do that.  I
am not going to do that.

[Time 1:20:36]

[Audience member: Did you leave the thing running, so we could see how
big the buzz graph is?]

I do not know.  Yeah, I guess I did.

[Returns to the TwitterBuzz page, where most users now surround one
user]

Wow.  Wow.

[Audience laughter]

[Audience member: Domination.]

Stop retweeting Stu.  See, Stu knows how this works.  He knows if he
does not mention anybody else all night, he is going to remain the
center of the universe.  He just has to [tbd] the conversation.  See,
you should talk about somebody, something else.

[Audience member: I told people to retweet me instead.]

Nice.  That is pretty funny.  We can change the keyword.  So yeah, I
mean, it is fun.

[Time 1:21:11]

[Audience member: I have a question.  So what sort of challenges --
the V8 thing is pretty interesting, and integrating with Node is
pretty interesting, sort of a platform that has a lot of traction.  So
what are the challenges you guys are running into?  You said you were
running into challenges getting working with Node.]

No, it is just that, you know, it is very new.  I do not know that
there is anything fundamentally challenging there.  The general
challenge with working with other libraries is the fact that Google's
dependency system is one in which they intend to resolve everything
statically at compile time.  And a lot of JavaScript dependency things
are oriented towards runtime loading of files.  So runtime loading of
files is sort of anti whole program optimization.  It sort of says,
there is no possible way you are going to do it.  And so once you are
doing that, you sort of get very cavalier about loading.  And so if
those loads can not be seen, then it is harder to, you know, hide
things.

I did not do the Node work, so I do not know what some of the other
challenges were, but I think it is just novelty.  Like, it is three
days.  Three days ago somebody started working on that.  So it is as
hard as, "I have never worked with Node, I have never worked with
ClojureScript."  We are -- you know, everything is new.  It is not
necessarily inherently hard.

Other questions?

[Time 1:22:32]

[Audience member, from the Internet: Someone asks, I am curious about
moving forward, what kind of unified ecosystem are we shooting for as
a community?  I.e., unify on Node, unify with current tools like
Leiningen?]

I am not sure that is actually a question.

[Audience member: I am not sure either.]

[Audience laughter]

I think there is a good question, which is sort of, what is the story
for making libraries that work in both places?  And I think that our
experience has been, you know, if you take a Clojure library, you
might be able to get it to run all the way through, but you might not.
And a lot of times the reasons are, there is some Java stuff that sort
of was not encapsulated, but it could be.  I think that if you have
Clojure and ClojureScript in hand, and you are trying to write a new
library that is substantially algorithmic, and is not drawing on
screens, or writing to disk, or doing something I/O oriented, it
should be straightforward to write something that will run in both
places with a single set of code.

In terms of ecosystem things, you know, the ecosystem has been varied,
and will continue to be varied.  Not everybody uses Leiningen.  I
would hope that Maven would never get near ClojureScript.

[Audience laughter]

I would like it -- you know, we have binary delivery on Java.  There
is no such thing in JavaScript.  So I would like to, you know,
maintain a source-oriented delivery scheme for ClojureScript.  There
will not be jar files.  I am not going to superimpose that.

[Time 1:24:11]

Other questions?  Yes?

[Audience member: Is there any possible hope or desire to sort of
unify the ClojureScript core with the Clojure core?  Does that make
any sense at all?]

Well, I mean, so there is a bunch of cool things about ClojureScript,
one of which is, you know, we got to write the compiler in Clojure,
right?  So the Clojure compiler is written in Java, the ClojureScript
compiler is written in Clojure, and has -- what?

[Audience member: Can you repeat the question?]

The question is, is there any hope for unifying ClojureScript and
Clojure, you know, sort of at the lower level?  And so the
ClojureScript being written in Clojure is very nice, because, again,
an opportunity to get rid of all the Java code, and an opportunity to
revisit the way the compiler works.  In particular, the analysis phase
is now discrete, and the output of the analysis phase is, you know,
directly consumable, and is all Clojure data structures.  So yeah, I
could see you taking the ClojureScript compiler and emitting something
else, maybe Java code, pretty straightforwardly.

[Time 1:25:25]

[Audience member: So you think the compiler is pluggable?]

It is not written to be pluggable, but it is not terrible, and it is
actually quite small.  The ClojureScript compiler, well, when I was
done with it, before other people started touching it, there is only
500 lines, the whole thing, the analysis and the emitting.  It is
tiny.  So yeah, I think that a refactoring would be required in order
to make it pluggable.  But, you know, it is not rocket science.  It is
a recursive descent compiler, and then an emitter that spits out text,
which is exactly the way the original Clojure was written.  So yeah, I
think there is a lot of interesting things that could come out of it,
for sure.

[Time 1:26:09]

All right, there is something funny going on.  I do not know what it
is.

[Audience member: So, what is his name?  I do not know how to
pronounce it, but his question is hysterical.]

[Audience member: Oh, the unifying one?  Yeah.]

[Audience member, from the Internet: So with respect to unifying
Clojure and ClojureScript, is it plausible to have shared memory
between a server app in Clojure and a client in ClojureScript?]

[Audience laughter]

I guess anything is possible.  Yeah, I mean, to the extent
ClojureScript is running on V8, and you have access to OS-level
facilities there.  I do not expect doing that from the browser.

Other questions?

All right, well, try it out, and have fun.  Thank you.

[Audience applause]
