# How One Programmer's Pet Project Changed the Way We Think About Software

* **Speakers: Alessandra Sierra, Alex Miller, Brian Goetz, Chris Houser, Christoph Neumann, David Nolen, Ed Wible, Eric Normand, Eric Thorsen, Lucas Cavalcanti, Michael Fogus, Nathan Marz, Rich Hickey, Steph Hickey, Stuart Halloway**
* **Film: Clojure documentary by CultRepo - April 2026**
* **Video: [https://www.youtube.com/watch?v=Y24vK_QDLFg](https://www.youtube.com/watch?v=Y24vK_QDLFg)**


[Time 0:00:00]

Steph Hickey: For a long time, we had an ongoing joke that we had
misread a fortune cookie, that he had received a fortune cookie that
said, "You will be rich and famous."  And that we thought it meant he
would be wealthy, but no, it meant that he was already named Rich, and
that he would be famous doing open source software, which nobody would
ever pay for.

Nathan Marz: I think what makes programming languages interesting, and
also difficult to an extent, is that a programming language is an
encoding of a philosophy of how to think about code.  And Clojure
definitely has a philosophy that is different than other languages.

[Clip from: Effective Programs - 10 Years of Clojure (Clojure Conj, 2017)]

Rich Hickey: Fundamentally, what is Clojure about?  Can we make
programs out of simpler stuff?

Alessandra Sierra: It introduced a whole community of developers to an
idea that you can build a program out of pure functions on immutable
data structures.

[Clip from: Are We There Yet? (JVM Language Summit, 2009)]

Rich Hickey: So I am trying to provoke you today to just reconsider
some fundamental things.

Christoph Neumann: I just did not get it.  So my first experience is,
"This is a crazy language made by a Lisp fanatic for other Lisp
hobbyists."  I really did not take it seriously.

[Clip from: Effective Programs - 10 Years of Clojure (Clojure Conj, 2017)]

Rich Hickey: Clojure is the language for cranky, tired old
programmers.

[Time 0:01:15]

Eric Normand: Open source means a lot of different things to different
people.

Nathan Marz: When you open source something, you do not owe anybody
anything.  You are giving something away for free.

[Clip from: Effective Programs - 10 Years of Clojure (Clojure Conj, 2017)]

Rich Hickey: I did make it for myself, which I think is an important
thing to do.

David Nolen: It was just different.  It is different from what people
expected from programming language projects.

[Time 0:01:37]

Rich Hickey: My name is Rich Hickey, and I am the creator of Clojure.

I got into programming for music, using computers for recording.  It
was still before you were able to record audio in a computer, but I
was definitely intrigued by the software that was being used, and
eventually taught myself how to make similar software, and I taught
myself C, and started programming.

It was a great time to be an enthusiast in programming languages.
There were not languages that were dominant.  There were articles
about Lisp and Prolog, and various languages that would never become
mainstream, because it was still sort of an open field.  It was not as
entrenched as it has become now, in terms of there is a few very
dominant programming languages.

Around 2000, I got a proper Common Lisp environment, LispWorks.  I was
just blown away.  I basically thought to myself, "What have I been
doing with my life, with my time?"

[Time 0:02:33]

Eric Thorsen: My name is Eric Thorsen.  My organization was the
earliest adopters of Clojure.  I used to work for this chain of music
stores, and Rich was setting up a recording studio.

Rich Hickey: One of the things you get to do when you start a new
recording studio from scratch is buy a lot of gear, and he worked at a
music store, the nearest music store to my studio.

Eric Thorsen: We got to talking, and he casually mentions that he is
writing some editing software for this digital sampler, which kind of
blew my mind, because I thought only companies could do those kinds of
things.  You know, they would have to be like Yamaha to do something
like that.  So I was very impressed.

Rich Hickey: He was doing some database programming, dBase, I think,
at the time, and I was teaching myself C, because I got intrigued by
the music software I was using in the studio.  And eventually we sort
of got to know each other as programmers, as we both became
programmers.

Eric Thorsen: At some point, I had the courage to pick up the phone,
and I called him up, and I asked him to tell me everything he was
reading, which he did.  And that became the beginning of a long-term
friendship that I have had for almost four decades now.

[Time 0:03:39]

[Clip from: Expert to Expert: Rich Hickey and Brian Beckman - Inside Clojure]

Brian Beckman: What is some of your background in computing and
language design, and that kind of thing?

Rich Hickey: I have been working as a professional programmer for a
couple of decades, specializing mostly in broadcast automation and
scheduling systems.  Also the national exit poll, and various machine
listening kinds of problems.

Eric Thorsen: At some point he started getting into Lisp, told me to
get the On Lisp book by Paul Graham, and I had actually thought at
that time -- I knew Rich probably for 15 years -- he sort of lost his
mind.  I mean, it is so far off of anything that is commercially
viable.  Why is he looking at that?

Rich Hickey: Yeah, at the time I was working on yield management
systems and other schedulers for music software.  It was much better
being able to be focusing on the problem and not trying to get the
language to do what I wanted.

[Time 0:04:33]

Coming up to 2005, I was working more and more as a consultant, and I
started to do some of the consulting work in Common Lisp.  It was so
easy to do.  The problem was, having written something in Common Lisp,
that my client, the radio software company, said, "We have no one who
knows Common Lisp, and we do not want any Common Lisp."

And I actually ended up taking this yield management system and having
the Common Lisp code generate SQL code, which they were familiar with,
and they were ready to run.

And I encountered that a few times on a project.  I would design
something in Common Lisp, and they would say, "Okay, that looks great.
Can you give it to us in C++, because that is what we know."  And so I
was rewriting things from Common Lisp into C++, and even though I was
an expert in C++ and sort of a newcomer to Common Lisp, it took me
longer to rewrite in C++ than it did to write it the first time in
Common Lisp.  And I said, "This is a definite problem."

Eric Thorsen: That friction between how easy it was to express what he
wanted to in Lisp, and how hard it was to do that in C++ at the time,
is part of what happened with Clojure.  He was solving a separate
problem, but he was so frustrated by that.  He is like, "I want to
have what I get from Lisp into something I can use commercially."

[Time 0:05:50]

[Clip from: Effective Programs - 10 Years of Clojure (Clojure Conj, 2017)]

Rich Hickey: When I started doing Clojure in 2005, I had already been
programming for 18 years.  So I had had it.  I was done.  I was tired
of it.

[End of clip]

Rich Hickey: So I had done a few projects to try to bridge the gap, to
make it so that I could use Common Lisp but somehow connect to
something my clients were willing to run.

One was DotLisp, which was a Lisp interpreter that targeted .NET,
because we were doing .NET development.  And then jFli was a way to
embed the Java Virtual Machine in Common Lisp.  And then Foil was a
way to have Common Lisp talk over a wire to Java, or to CLR, to the
.NET runtime.

Eric Thorsen: I did not know how he was going to make this work.  And
then when he started to tell me he was going to build these
translators, where he is going to have a Lisp dialect and then have it
generate Java code, and another one generate C# code.

Rich Hickey: These all let me write Common Lisp code and interact with
something that clients wanted.  But the clients still did not want
that.  And so I started thinking about, how could I maybe compile this
language into the JVM's bytecode, or into the CLR.  And that was the
initial impetus for, maybe I should write a programming language.

[Time 0:07:11]

[Clip from: Effective Programs - 10 Years of Clojure (Clojure Conj, 2017)]

Rich Hickey: There is no reason to write a new programming language
unless you are going to try to take on some problems.  You should look
at what the problems are.  I mean, why was I unhappy as a programmer
after 18 years and said, "If I can not switch to something like Common
Lisp, I am going to switch careers."  Why am I saying that?

Steph Hickey: I am Stephanie Hickey.  I am Rich's wife.  I have been
his partner for about 20 years.  My first impression of Rich was that
he was very sweet, with a super strong core of integrity, strength,
principle.  He is very smart, very thoughtful.  I would say
old-fashioned in the best way.

Rich Hickey: Having thought of maybe I should write a programming
language, I found myself possibly able to take some time to do that.
I have some money I could use for my retirement, or I could use to
sort of fund a sabbatical, a self-funded sabbatical, and I decided I
would.  I would take 2 years and work on whatever I thought made sense
to me.

[Time 0:08:11]

Steph Hickey: It was not a surprise to me.  It was very consistent
with who he was and what he aspired to, which is sort of to be a
serial inventor and to have the freedom to invent.  You really need to
be literally free to invent.  And just to have the head space to work
on whatever was compelling was really important.  At the same time,
you know, oh my God, that is a big leap of faith.

[Time 0:08:42]

Rich Hickey: So these are the papers that comprise the research for
Clojure.  I have divided them up into a few subject areas.  This whole
column is papers about Lisps and Lisp techniques, equality, binding,
arity, closures, a little Haskell and stream fusion.

This is a set of papers about other programming languages, Self and
Smalltalk, Lua, Scheme, Haskell, Erlang.

This set of papers is about the JVM and compiling to the JVM bytecode.
Also, other languages and how they did it and what their experience
was.

This, the biggest of all piles, is about dispatch, type classes,
dynamic dispatch, predicate dispatch, Common Lisp Object System.  And
what is interesting about this is that this was all in support of
something I decided not to do in the end, which was give Clojure an
object system.  But I read all this before I decided it was a bad
idea.

This set of papers is all about the persistent data structures, or
really about functional data structures.  And finally, the Phil
Bagwell paper, which was the inspiration for Clojure's persistent data
structures.

And finally, this whole column was research behind software
transactional memory.  And a lot, obviously, of Haskell papers on
that.  That was all things I read on the hammock.

[Time 0:10:20]

Working is about the thinking time, more so than the typing it in
time.  One of the great things about having taken a sabbatical was I
was able to say, I do not care about the outcome.  And not being
outcome oriented lets you examine everything, because you are not
prejudging it by its validity in terms of what it can mean to other
people.

Steph Hickey: For the whole development process of Clojure, we talked
so, so much.

Rich Hickey: What Steph did for me that was just the most valuable
gift possible was she was willing to listen to me go on and on.

Steph Hickey: It was a funny time, because if I said, "How are you?
What are you thinking about?  What did you do today?"  I mean, this is
what we talked about, at breakfast, at lunch, at dinner.

Rich Hickey: I needed that.  I needed to be able to talk about what I
was engaged with, and she was willing, which was a major gift.

[Time 0:11:25]

Steph Hickey: I got a master's degree at night, and it was moderately
helpful for my career, but I would say it was super helpful for my
marriage.

[Laughter]

And we had a joke, if you remember the old MasterCard commercials.
Master's degree, $30,000.  Understanding what your husband is talking
about, priceless.

What nobody else will ever see is that I probably have 25,000 hours
invested in Clojure without touching anything ever, just learning
enough that I could be, hopefully, a support and a sounding board.

[Time 0:11:57]

Rich Hickey: I knew the storytelling around Clojure had to be such
that, even though it was a functional language, it had to have a
credible story for doing mutation and the things programmers at the
end of the day need to do to get their jobs done.  So software
transactional memory seemed to be a thing that would cover their
needs.  It ends up that once you start programming in a functional
manner, you do not need it that much.  But at the time I could not
know that.

Whether or not it would work, you know, there is sort of two levels.
Does it work technically?  Does it do what it is supposed to do?  And
would anybody be interested in trying it?  The latter I was definitely
unsure of.  In fact, pretty sure it would be forever a very, very
small set of people, if any, that would try it.

[Time 0:12:57]

## New York, 2007

[Clip from: LispNYC, audio only]

Unidentified speaker: Well, guys, welcome to LispNYC.  Tonight we have
Rich Hickey, who is going to be talking about Clojure.

Alessandra Sierra: "A couple nights ago, I walked down to LispNYC in
the East Village to hear Rich Hickey talk about Clojure, his new
Lisp-like language.  To be honest, I was not expecting much.  Another
Lisp?  Ho hum.  I am sure it is very clever and cool and all, but not
something I can actually use.  Instead, I was blown away by Rich's
presentation.  Clojure might just be the Lisp I have been waiting
for."

[Clip from: LispNYC, audio only]

Rich Hickey: My name is Rich Hickey.  I am just a regular old software
developer.  I have been doing it for about 20 years.

[Time 0:13:35]

Alessandra Sierra: I am Alessandra Sierra.  I was an early participant
in the Clojure community, and I wrote some of the libraries that
eventually became part of the Clojure standard library.

LispNYC used to meet in a small church on the Lower East Side of
Manhattan, and a bunch of nerdy people would get together once a month
and talk about Lisp.

Rich Hickey: The nature of the meetup was Lisp programmers, and it was
actually quite common for people to come by and show their pet Lisp,
you know, their toy Lisp or something that they had built.

Alessandra Sierra: His talk was probably more polished and prepared
than a lot of the "Hey, look at my new language" talks that people
did.  And there was definitely a lot of interest and excitement in the
room.

Rich Hickey: There is a phrase called talk-driven development.  And
talk-driven development is when you agree to a speaking engagement,
and the thing you agree to speak about is not yet finished.  So it was
a very busy, you know, 6 weeks in there, or whatever it was, between
when I agreed and when I gave the talk.

[Time 0:14:40]

[Clip from: Expert to Expert: Rich Hickey and Brian Beckman - Inside Clojure]

Brian Beckman: Well, first, why do you not just tell me what Clojure
is?

Rich Hickey: Clojure is a dynamic language.  It is a dialect of Lisp,
and it is really founded on four ideas.

[Clip from: Clojure Concurrency (Western Mass. Developers Group)]

Rich Hickey: You know, if you are going to say Clojure has four legs,
it is functional programming, Lisp, being hosted on Java, and the
fourth is concurrency.

[Time 0:15:00]

Alex Miller: I am Alex Miller.  I have been on the Clojure core team
since 2013, and I work as the Clojure team lead at Nubank.  The first
time I saw or heard about Clojure was Stuart Halloway's blog series,
looking for the next Java, investigating different languages on the
JVM that were all sort of coming out at that time.

Stuart Halloway: My name is Stuart Halloway, and I am an architect in
Global Platforms at Nubank, and I have been working in Clojure since
2008.

In the mid-2000s, languages had kind of fragmented.  We had gone from
everybody must work in C or C++ and Java, to there were a lot of
things out there that were possible.  I had become aware of the
possibility of using a Lisp, reading Paul Graham.  I think a lot of
people read Paul Graham in those days, Beating the Averages and
Revenge of the Nerds, essays about, you know, what matters in a
programming language.

[Clip from: Dynamic Languages Wizards Series (2001)]

Unidentified speaker: People say that they do not like Lisp because it
does not talk to the operating system, or they can not hire people who
program in it.  Maybe it is just that they are terrified.  They look
at the program and they think, "Oh my God."  You know, I do not know.
I do not know.  And it really matters.  I am not sure what to do about
this.

[Time 0:16:07]

Chris Houser: I am Chris Houser, and I am co-author of Joy of Clojure,
and have been using Clojure since very nearly the beginning.  I have
always been hunting for a language that checked all the boxes, the
things that I wanted it to be able to do.  Paul Graham's On Lisp book
really convinced me that I wanted to use a Lisp, but Common Lisp did
not work well for me for the project I was trying to do.  It did not
have the libraries that I wanted, at least I could not find them.

Michael Fogus: My name is Mike Fogus.  I am a member of the core team,
working on Clojure on a daily basis.  I was looking to get into a
Lisp.  I was looking to discover that mystical side that Paul Graham
was talking about.

Stuart Halloway: And so I had looked at Common Lisp and was trying to
figure out, how do I actually take that and get it rolling somewhere.
And then I noticed on a mailing list or somewhere, I do not even
remember, somebody had created a Lisp that was targeting the Java
Virtual Machine.  And so now it is like you do not have to solve the
problem about, how do I run this?  Right?  In Java, everybody is a JAR
file.  It does not really matter, you know, where it came from.  So
that part of the question was solved.  And so I started looking at
Clojure.  And at the same time, I looked at other languages that were
offering more expressivity on the JVM.

[Time 0:17:24]

Alex Miller: Clojure and Groovy and Scala and Ruby were all coming
onto the scene, and people were like, maybe there is other ways to do
these things.  And I felt like all of it, just for a little bit, the
world just kind of opened up, and people were trying things.

[Clip from: Are We There Yet? (JVM Language Summit, 2009)]

Rich Hickey: So everybody has different languages, they have Groovy
and whatnot, and they love the differences between these languages.
And I want you to focus on the similarities between these languages,
which is they are all single-dispatch, stateful, object-oriented
languages.

Stuart Halloway: I did a series of blog posts called Java.next, where
I was trying out a bunch of different languages.  And I had originally
intended to do, I do not know, some arbitrarily large and lengthy
comparison, but by the time I got through the fourth blog post, I just
stopped thinking about the other languages and kind of committed
myself to Clojure.

[Time 0:18:08]

[Clip from: Stewardship Made Practical W/ Stuart Halloway (chadev)]

Stuart Halloway: If you rewind the software world to 2007, and say,
you know what?  I have a solution for you.  It is a dynamic,
functional, hosted Lisp.  Asked for?  No one, ever.  Nobody was
looking for that.

David Nolen: My name is David Nolen.  I am the lead developer of
ClojureScript.  What I liked about Clojure, especially the standard
library, is you sort of see the entire language being built up from a
very simple thing, and by the end, you get all the language features.
And then Clojure took that and added this innovation, which was very
nicely designed persistent data structures, to go along with all the
good ideas that Lisp already had.

[Clip from: Cascading and Cascalog a conversation with Backtype's Nathan Marz (O'Reilly)]

Nathan Marz: The cool thing about Clojure is that it fully integrates
with the Java programming language.  I think one of the problems with
Lisps in the past is the lack of library support.  But by being on top
of the JVM, that problem is solved in Clojure.  And Clojure definitely
has a lot of traction, and quite a strong, growing community.

[Time 0:19:07]

Eric Thorsen: There is a lot of parentheses in Lisp.  And part of what
was really nice about Clojure is there were far fewer parentheses and
more use of other symbols to make the code a lot easier to understand.
The other thing that was really exciting when I first started to use
Clojure is it always seemed to do what you wanted it to by default.

Alessandra Sierra: The core ideas are building everything out of a
small set of universal data structures.  List, vector, map, and set,
which covers a huge range of different kinds of things that you might
want to represent or work with.

Alex Miller: I was doing a lot of work with concurrency at the time.
We were getting these massively multi-core chips, and we were trying
to build programs that could leverage those things.  And I had done a
lot of concurrent programming in Java, and it is something that is
very error-prone.  You have to use a lot of locking and know about a
lot of techniques to make that safe.  And Clojure's approach was
really focus on immutable data, which meant that whole classes of
problems just did not exist anymore.

[Time 0:20:15]

[Clip from: Why Brian Goetz prefers Clojure over Scala and Kotlin (Fred Overflow, YouTube)]

Unidentified speaker: What is your favorite non-Java JVM language?

Brian Goetz: So that one is a pretty easy one, and that is Clojure.

[End of clip]

Brian Goetz: One of the things that Clojure forces you to think about
ahead of time is resilience.  You see that people are able to get a
lot of work done with a surprisingly small amount of code, but then
continue to evolve those systems as requirements and end goals change,
because of the focus that Clojure sort of pushes on you, of everything
is going to change around you, and you need to just accept that that
is going to happen.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: The biggest thing, I think, the most desirable thing, the
most esoteric -- this is tough to get, but boy, when you have it, your
life is completely, totally different -- thing is polymorphism a la
carte.  Right?  Clojure protocols and Haskell type classes and
constructs like that give you the ability to independently say, I have
data structures, I have definitions of sets of functions, and I can
connect them together, and those are three independent operations.  In
other words, the genericity is not tied to anything in particular.  It
is available a la carte.

[Time 0:21:27]

Alessandra Sierra: It also just seemed to be a practical language.  It
was designed for solving real problems.  It was not a toy or an
experiment.  It was a real working language for working programmers.

[Clip from: Clojure - A Dynamic Programming for the JVM (JVM Language Summit, 2008)]

Rich Hickey: Clojure is really fast.  There is 10 times as much to
Clojure as I have shown you, but it does fill a nice niche.  There is
no dynamic functional language on the JVM.  Now there is.  It is
Clojure.  And it has only been out for a little bit less than a year,
and uptake has been rapid.  Extremely rapid.

Chris Houser: So when I first joined the IRC channel on Freenode,
February 1st, 2008, besides Rich and myself, there was only one other
person there.

[Time 0:22:09]

Rich Hickey: So I continued to work on Clojure, and I would just have
the IRC open all the time, and whenever I was around, people could hop
in there and ask questions, and I would answer them, and there was a
lot of dialogue then with the very first few people who were there.

Michael Fogus: I found it very exciting that there was an avenue for
me to go and talk to the creator of the language and have an impact on
the way that the language was evolving.  Rich did take his time to sit
on the IRC channel and talk to people and explain why the language was
built the way that it was, what the value propositions were, and even
at the time would take recommendations for functions that people felt
were missing, or behaviors that they felt were not quite right.

Eric Thorsen: The Lisp community had kind of a reputation of being not
terribly welcoming.  It is probably the easiest way I could say that.
And I think he really wanted to make sure that this was nothing like
that.  Any question that came up, he was on top of it.  It seemed like
almost 24/7.  He was just monitoring the chats and making sure he was
supporting people all the way.

[Time 0:23:09]

Michael Fogus: Rich, in no uncertain terms, said that we were a
community about support, mutual respect, actionable criticism, and we
would not tolerate anything less than that.  Today, so many years
later, just seeing that that still continues through the community is
kind of amazing.  And through force of will Rich brought that about.
And I can not say the same about many other programming communities.

[Clip from: Stewardship Made Practical W/ Stuart Halloway (chadev)]

Stuart Halloway: Oracle and other people have adopted modified
versions of this post to a mailing list as standards for how to behave
in other communities.

David Nolen: So I joined the IRC channel, and it was kind of a great
environment.  All different types of programmers, whether it was Java
programmers, Python, Ruby programmers, C, C++, whatever.  It was just
an interesting group of people with lots of different backgrounds.
And we are all in this channel being like, "How do we use this
programming language?"  And functional programming, because to be
honest, I would say that not that many people that were trying Clojure
at the time were familiar with things like Haskell, which has a much
more rigorous approach to functional programming.

So the early days of the community were really cool.  There was a lot
of knowledge sharing about, "What is the best way to express this
pattern?"  Coming from imperative programming, there is just a lot of
things to unlearn.

[Time 0:24:21]

Rich Hickey: It is one of the anecdotes of Clojure that, you know, we
got to 100 people on the mailing list, which was a very high number.
I thought that would be the maximum number of people who would find
out about it and try it.  But when I saw it reach that in the time
frame it did, I said to Steph, "We might get to 500 people on this
list."

Steph Hickey: And he is like, "Oh, maybe we will get to 500.  Maybe we
will get to 1,000."  And I know I am supposed to be the supportive
wife, but I was very much like, "Do not count on it.  This is niche
software."  Yeah, do not count on it.

And of course he ended up at something like 30,000 followers, and,
yeah, a huge audience for his recorded talks.

[Time 0:25:09]

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: The other critical thing about simple, as we have just
described it, right?  Is that if something is interleaved or not, that
is sort of an objective thing.  You can probably go and look and see.
I do not see any connections.  I do not see anywhere where this twists
to something else.  So simple is actually an objective notion.  That
is also very important in deciding the difference between simple and
easy.

Stuart Halloway: Clojure popularity was really closely tied to Rich's
ability as a communicator, and his willingness to go and communicate
in a bunch of places.

Steph Hickey: He was talking at the time about the nature of time and
identity, and how software needs to reflect processes in the real
world, and what that means for identity and time and state.  And I
think that was an early, who is this guy and where did he come from,
moment.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: The work that we are in is conceptual work.  So when we
start talking about something being outside of our capability, well,
you know, it really starts trampling on our egos in a big way.

[Clip from: Hammock Driven Development (Clojure Conj, 2010)]

Rich Hickey: You do have to take your great ideas and figure out if
they are actually great.

[Clip from: The Value of Values (JaxConf, 2012)]

Rich Hickey: Unfortunately, I think we continue to use place-oriented
programming.  And the rationale is gone.  And the sadder thing is, we
continue to make new things that are like this.  Brand new programming
languages and brand new databases.

[End of clip]

[Time 0:26:34]

Rich Hickey: A big part of the adoption of Clojure were the sets of
talks that I had given.  And you know, that started with the first
LispNYC group.  But over the first year or so, I had about nine talks
that I was invited to give.  And then the talks became keynote talks
at various places, including Strange Loop and the Simple Made Easy
talk.

Alex Miller: I invited Rich to Strange Loop because I knew that he was
a great speaker, and that he had a vision that he was really trying to
bring to the world of programming.

David Nolen: I was there to see Simple Made Easy.  That was a huge,
huge talk.  I constantly come back to that.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: And the critical thing to distinguish it from simple is
that easy is relative.  Right?  Playing the violin and reading German
are really hard for me.  They are easy for other people, certain other
people.  So unlike simple, where we can go and look for interleavings,
look for braiding, easy is always going to be, you know, easy for
whom?  Or hard for whom?  It is a relative term.

[End of clip]

[Time 0:27:34]

Rich Hickey: Before I got on the plane to fly out to the conference, I
did not like it.  I do not really know why, because it ends up that I
did not change it much.

Steph Hickey: He is just like, it is not that strong, it is not that
insightful, it is not that technical.

Rich Hickey: So I was going to be the last talk of the conference.
And so for 3 days, I was holed up in my hotel room, missing the
conference, sort of finessing the talk, wondering if it made sense to
someone other than me.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: The user is not looking at our software, and they do not
actually care very much about how good a time we had when we were
writing it.  Right?  What they care about is what the program does.
And if it works well, it will be related to whether or not the output
of those constructs were simple.  In other words, what complexity do
they yield?

When there is complexity there, we are going to call that incidental
complexity.  Right?  It was not part of what the user asked us to do.
We chose the tool, it had some inherent complexity in it.  It is
incidental to the problem.  I did not put the definition in here, but
incidental is Latin for your fault.

[Time 0:28:44]

Alex Miller: The people that were there were looking for something.
They were seeking, you know, languages and ideas.  So it was just that
perfect confluence of the right speaker and the right audience at the
right time.

David Nolen: People watching, they really love it.  And I think that
people really feel it within themselves, that there is a lot of
complexity in software and we have a lot of trouble managing it.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: In particular, if you want everything to be familiar, you
will never learn anything new, because it can not be significantly
different from what you already know and not drift away from the
familiarity.

[End of clip]

[Time 0:29:16]

Rich Hickey: That talk is responsible for more people investigating
Clojure than any other.  It is certainly the most popular talk I have
given, by a lot.

[Clip from: Simple Made Easy - Prime Reacts (The PrimeTime, YouTube)]

Prime: I have never watched this presentation, and everybody has said
this is the greatest presentation of all time.  Simple Made Easy, Rich
Hickey, 2011.  I kind of feel like I have missed out on some lore
here.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: If you take away two things from this talk, one would be
the difference between the words simple and easy.  The other, I would
hope, would be the fact that we can create precisely the same programs
we are creating right now with these tools of complexity, with
dramatically, drastically simpler tools.

[End of clip]

[Time 0:29:59]

Rich Hickey: All of a sudden, I was a very in demand public speaker,
being asked to talk at all these conferences.

[Clip from: Simplicity Matters (Rails Conf, 2012)]

Rich Hickey: Thanks very much for inviting me.  I was told they always
like to have somebody who is really way outside of the community.  So
that would be me.

[End of clip]

Rich Hickey: It was exciting.  It was quite exhausting.  So I did it,
you know, very intensely probably for 5 years.  It was critical, I
think, to expose Clojure sideways.  The creator of Clojure was giving
this talk, so maybe you look at Clojure if the talk is interesting.

[Clip from: The Value of Values (JaxConf, 2012)]

Rich Hickey: There is a huge number of benefits to using values.  We
recognize them, right?  Look at our information systems that we use
for ourselves.  We are proving we already know this.  Right?  We do
not overwrite our logs.  We do not overwrite our source control.  We
are already in the space age for ourselves, but we need to be in the
space age for the businesses we are supporting.

[Time 0:30:49]

Eric Thorsen: And when you think about his talks, Clojure is in them
often, but that is not what the talk is about.  It is almost always
about the problem space he is discussing, and some often new approach
or perspective, and then he may introduce a feature of Clojure that
may address this, but it is often about the bigger problem.

Steph Hickey: Those early talks enabled people to engage with the set
of ideas, instead of just walking up to something that looked
different and trying to figure out why those differences would matter.

[Clip from: Simple Made Easy (Strange Loop, 2011)]

Rich Hickey: The bottom line is simplicity is a choice.  It is your
fault if you do not have a simple system.  And I think we have a
culture of complexity.  To the extent we all continue to use these
tools that have complex outputs, we are just in a rut.  We are just
self-reinforcing.

[Time 0:31:40]

Alessandra Sierra: Around the time of the 1.0 release, it was
definitely a big deal.  It was a major milestone.  Probably a lot of
us never even thought it would get that far, that there would be
something that we could call a stable production release.

Stuart Halloway: I met Rich Hickey at the JVM Language Summit, and I
had already been following the Clojure community, and Rich and I had
been exchanging emails.  So I definitely went with the intention of
meeting him and getting to know him better.  Which I did.

Rich Hickey: At some point Stu came up to me and said, "Hi, I am Stu
Halloway, and I want to write a book about Clojure."  And I said,
"Great."  He kept working on the book and running stuff by me and
trying things, and eventually, you know, he and the publisher said,
"Boy, it would be great if this book targeted a dot-o release version
of Clojure."

Stuart Halloway: I do not think it is necessarily critical that one
came first versus the other, but I think it is important that they
were reasonably close.  The reason is that having a book is kind of
like a small mark of validation for a programming language.

[Time 0:32:49]

[Clip from: Stuart Halloway Discussing Clojure and Agility (No Fluff Just Stuff, 2009)]

Unidentified speaker: We are back on the No Fluff, Just Stuff 2009
tour, and today I am with Stuart Halloway, and Stuart has a new book
just coming out.  Actually, it just came out, on Programming Clojure.
Stu, why do you not share with us where you see the value add with
Clojure within the JVM space?

Chris Houser: I went back and looked at the chat room logs around the
time of Clojure 1.0's release, and I had forgotten how much it was
sort of teased, and we were talking about it for months before Rich
decided we were there.  I think I remember him saying, maybe not in
the chat room, but talking about pouring concrete on it, right?  Like,
before 1.0, we were still sort of okay making breaking changes, but
after 1.0, we wanted to sort of lock it down, right?

Rich Hickey: So I released Clojure 1.0 May 4th, 2009, and announced it
on the Clojure blog.

Alessandra Sierra: It was the point that solidified the language.
Okay, this is what Clojure is.  And there were obviously changes after
that, and a lot of additions, but the core did not really change.
Again, Clojure code written for version 1.0 almost certainly should
still work today.

[Time 0:33:58]

Rich Hickey: Now, that 1.0 release was the last .0 release of Clojure,
because I am not actually a big fan of version numbers and what they
mean, but it did matter a lot to the community.  I think, again, when
you talk about barriers to adoption, if a language is not at 1.0,
people think it is unfinished.  I think the numbers are kind of
arbitrary, but anyway, it was a milestone, and we met it.  And yeah,
most of the code that he put in that book still works.

[Clip from: Clojure in Live Sports Television (Clojure Conj, 2024)]

Christoph Neumann: In 2011, I watched Simple Made Easy, and I thought,
well, this guy does not sound crazy.  He does not really sound like a
fanatic, except maybe for simplicity and practicality.  And, you know,
he is really not all that esoteric, except for maybe those Latin
definitions are a little esoteric.  But all the rest was intensely
practical.  And so I thought, I have to give this a try.  So over the
next couple of years, I was having fun playing around with Clojure,
but I was not really ready to commit.

[End of clip]

[Time 0:35:00]

Christoph Neumann: My name is Christoph Neumann, and I am the Clojure
Developer Advocate on the Clojure core team.  After several years of
my friend telling me about Clojure, finally I said, "Okay, I have to
make a project.  I have to try this."  So my very first serious
Clojure project was for an e-sports production with a hard deadline
and a lot of attention.

[Clip from: Clojure in Live Sports Television (Clojure Conj, 2024)]

Christoph Neumann: The project was for Heroes of the Storm, and I
needed to create a tool for that competition.

Michael Fogus: A lot of the people who were coming to Clojure were
people like myself, who had worked on these giant complicated systems
and were just tired of it.  And Clojure let them create systems in a
way that really did bring joy back to programming.

Eric Thorsen: I love to tell the story of when I first introduced
Clojure to my team.  Right, these are a bunch of senior software guys
who had done a ton of Java, C++, C#.  It was really fun to watch my
developers get wickedly excited about what they were able to express
in such a small amount of code, that they were sharing these little
puzzles.  Like, "Oh, look.  Look, you can do this.  Look at this.
Look at this."  It was like this fever that was going on in my
company, that people were like, "I want to use this.  Can we use this
thing?"  And of course this plugged into Java, so you can use it.

[Time 0:36:19]

Eric Normand: My name is Eric Normand.  I have been using Clojure
since 2008.

So I like to read old papers, like research papers, and very often you
will read something from the '70s that is like, "I built this little
thing and here is how it works."  And in something like Java, I could
not imagine writing it.  Like it is too big, too complicated.  I have
to make classes for this, classes for that.  But in Clojure, I can do
it in 100 lines and just try it out, right?  So it is like a language
that gets out of your way and lets you express things really
concisely.  It basically opens up this world that has been forgotten,
because we are just moving so fast into the future in our industry.

[Time 0:37:09]

Nathan Marz: My name is Nathan Marz.  I have been programming Clojure
primarily for 15 years.  The reason I just really enjoy using it on a
daily basis is that I feel like I am always working on impactful code,
as opposed to just code that just has to be there because of the
restrictions of the language.  If there is any sort of repetition in
anything you are doing, you can abstract that away.  Whether with a
function, right?  Or if you can not do it with a function, then you
should be able to do it with a macro.  Every line of code I write in
Clojure matters.

Christoph Neumann: So I was trying to learn new ways of solving
problems that I already knew how to solve, but the limitations of
Clojure, the intentional limitations of Clojure, made it so that those
solutions were not really available.  So I had to figure out new ways
of solving a problem, and I had to do that on a deadline.  And so some
of those coding sessions were very long and very late, but I got it
done.  I went to the event, and it was exhilarating.

[Time 0:38:06]

[Clip from: Clojure in Live Sports Television (Clojure Conj, 2024)]

Christoph Neumann: Fewer language constructs, fewer demands, less
hoops you have to jump through.  By separating time, state, and
behavior, you do not have to hold all that in your head, so it is a
low cognitive load.  The problem is central, not the language demands.

[Time 0:38:20]

## Durham, 2010

[Clip from: Clojure and the Current State of Languages on the JVM (O'Reilly, YouTube)]

Tim O'Brien: We are talking to Aaron Bedra, and he has a company
called Relevance.  Could you tell us a little bit about what your
company does?

Aaron Bedra: So Relevance is a software consultancy, started in 2003
by Stuart Halloway and Justin Gehtland.  It is a full-service software
shop, Ruby, Clojure, and actually all kinds of different languages.

Alessandra Sierra: I started at Relevance in 2010, and it was still a
small consulting company in North Carolina, still mostly doing Ruby on
Rails development to pay the bills.  Stuart Halloway was the main
driver toward really betting on Clojure.  He was the one who I think
really pushed to start hiring people from the Clojure community and
try to build up this Clojure development practice.

[Time 0:39:14]

[Clip from: Clojure in the Field (DEVNEXUS, 2013)]

Stuart Halloway: Hi, I am Stuart Halloway, and we are going to talk
about the Clojure programming language.

[End of clip]

Stuart Halloway: Justin and I at Relevance were looking for a way to
invest in building something more than a consultancy, and we had
actually been approached by venture capitalists saying, "Hey, you
should be the Ruby on Rails shop."  And our thought about that was,
you know, there is a Ruby on Rails shop.  DHH has a shop.  You should
go talk to him.  But meeting Rich was an opportunity to start at the
beginning with somebody who it was his thing.

Rich Hickey: And Stuart and Justin wanted to do something with me, and
we thought we would be talking about doing a Clojure consultancy or
Clojure core or something like that.

Steph Hickey: They were getting together, they had an agenda, and the
couple of days building up to it, Rich had been thinking about other
things, and he was like, "I am just going to, before we get to the
agenda, present them with this idea and see what they think."

[Time 0:40:11]

Stuart Halloway: Eventually he came to Durham, and we met a few blocks
from where we are sitting right now.

Rich Hickey: We are in the Relevance whiteboard room, which has a big
whiteboard all along one wall and all along this other wall.  And it
was early in the day, and I started up in one corner.  I said, "I have
this idea I want to run by you."  And I started writing on the board.

Stuart Halloway: And so then for like 2 hours he unrolls this
disquisition on databases and the history of databases, and how with a
Clojure mindset you could do something totally different.

The left-hand half of this yellow brick building is where we were when
Rich Hickey came to town, and Justin and Rich and I met to talk about
building a consultancy around Clojure, and he surprised us with this
idea about building a database that became Datomic.

[Clip from: Deconstructing the Database (JaxConf, 2012)]

Rich Hickey: I mean, how many people think dealing with databases is
easy and trouble-free?  Nice.  Most people do not.

[Time 0:41:07]

Stuart Halloway: As he talked our jaws just dropped and dropped and
dropped, and I do not think we took very long deciding that we would
build a database product using Clojure, and that that would be the
thing that we would make together.

Rich Hickey: But they got it, and they were interested in doing it.
So we put together a small company called Metadata Partners, which was
just sort of the first way we worked together.

[Clip from: Writing Datomic in Clojure (GOTO Copenhagen, 2012)]

Rich Hickey: Fundamentally Datomic is a database.  And the overarching
goal is to move away from a monolithic notion of what constitutes a
database to one where the facilities of a database are distributed,
and in particular substantial portions of the power normally
attributed to the server in the database are moved into your
application servers themselves.

[End of clip]

Rich Hickey: They knew Datomic was something bigger than I could
deliver by myself.

[Clip from: A History of Clojure by Rich Hickey (HOPL)]

Rich Hickey: So a lot of financial institutions, they liked the idea
of Datomic.  It has great auditability and tangible transactions, and
so you know how your database got to be in the state it is in, and you
have lost nothing, because it is append only, or sort of accrete only.

[Time 0:42:20]

Stuart Halloway: A significant portion of Datomic users chose the
database first and the language second.  Clojure was new and different
to people.  Datomic was even more new and different.  And so we came
to realize that we wanted to benefit from the connection between the
consultancy building Clojure and Datomic projects, and Datomic the
product.  And so that was how we decided to create Cognitect.

Rich Hickey: Metadata Partners and Relevance became Cognitect, and I
joined Cognitect.  And the mission there was to do both Datomic as a
product and Clojure consulting as a service.

Alex Miller: I could see that Clojure had grown to a point where they
needed somebody to really work on Clojure, and deal with managing the
infrastructure for builds, and the tickets for problems, and talk to
the community, and run the Conj, and I happen to have the skills to do
all of those different things.  So I reached out to them and said, "I
think you have a me-shaped hole in your organization, and you should
hire me to fill it."

[Time 0:43:20]

Rich Hickey: Because a big part of what Cognitect did through that
time, in addition to sort of building Datomic and having the
consultancy, was Cognitect was the sponsor of Clojure.  I mean,
basically Cognitect was paying my salary, and the salary of anyone
else who worked on Clojure, and also sponsoring, you know, development
in the community.  So we saw Alex's hire as an investment in the
community.  He was probably the first real Clojure team member that
was dedicated to Clojure at Cognitect.

Alessandra Sierra: I think it was around 2013-2014 when Clojure
started to feel like it had a lot more momentum behind it.  And there
was a very brief window of time when it seemed like it might have been
the next big thing.

[Clip from: The Joy of Flying Robots with Clojure by Carin Meier (OSCON, 2013)]

Carin Meier: Being a modern girl, I wanted a modern Lisp with all the
bells and whistles and power.  So I wanted to do it in Clojure.  And
Clojure has got a lot of nice features.

[Clip from: Clojure at Scale by Anthony Marcar (Clojure/West, 2015)]

Anthony Marcar: My name is Anthony Marcar.  I work at Walmart Labs as
a Clojure developer.  And I am going to talk a bit about Clojure at
scale.

[Time 0:44:28]

Rich Hickey: We did not see a path to VC money doing anything but
putting a fire under the pursuit of growth.  But then you have to
figure out how do you exit?  And that was not something we ever really
felt comfortable about doing.

Alessandra Sierra: We were often frustrated ourselves at what we were
unable to do.  We did not have the resources to devote to advertising
or big splashy conferences or something that you might expect from a
Silicon Valley startup.

Rich Hickey: I think we valued our independence over anything else.
And given the people we are, that makes sense.

[Time 0:45:09]

Alessandra Sierra: When you have an open source project, people arrive
with whatever expectations they have.  And if those expectations turn
out not to be what they get, they might be frustrated or unhappy.  The
people who were into Clojure because they thought it might be the next
big thing very quickly got disappointed, because it did not have the
same unbelievable pace of growth and development that viral projects
had.

I think some people learned how to deal with it, or sort of made their
peace with it, and found their way to continue working.  And some
people left.  And that was okay.

[Clip from: Stewardship Made Practical W/ Stuart Halloway (chadev)]

Stuart Halloway: You are going to probably have to interact with other
humans while you write software.  This is going to turn out to be more
challenging than your interactions with the computer.

[Time 0:46:00]

Chris Houser: I think the thing that has caused the most contention
within the Clojure community is how contributions are handled.

Eric Normand: A lot of people were submitting patches expecting them
to be approved and accepted, and they put a lot of work into those
patches, and then you do not even hear anything.  From a community
perspective, it looks like they do not care.

Alessandra Sierra: It meant that a lot of people had to accept that
their role in the development of Clojure might not be what they had
hoped it would be.

Eric Normand: A lot of people think open source means that it is a
community-run project, that if you meet some minimum bar of code
quality or something, that you can contribute and be a part of it,
make decisions, submit patches for code, fix bugs.  A lot of people
expect that from anything that calls itself open source.

[Time 0:47:01]

Alessandra Sierra: The hype around open source software at the time
had created this illusion that anyone could contribute at any time.
But obviously that does not work if you are trying to maintain a
coherent, stable piece of software.

[Clip from: I want to help! How to make your first contribution to open-source by Julie Pichon (EuroPython 2014)]

Julie Pichon: So let us clarify something very important first.
Everyone can contribute.  You do not need to be a genius to
contribute.

[Clip from: Great Hackers (O'Reilly Open Source Convention, 2004)]

Paul Graham: Great hackers also generally insist on working on open
source software, not just because it is better, but because it gives
them more control.

[Time 0:47:38]

Rich Hickey: To me, open source was about making, you know, Clojure in
this case, available to people in a way that maximizes their ability
to use it, to give it and share it with people.  And at the same time,
I think there was a lot of culture and social media around open source
being a collaborative endeavor.  I think that it can be, but I do
think that an open source project should be run in whatever way the
people responsible for it think is best.

[Clip from: The Hard Parts of Open Source by Evan Czaplicki (Strange Loop, 2018)]

Evan Czaplicki: And this is actually the title of a post that was sent
to the Clojure community, and the post started out, "F Clojure.
There, I said it.  And God, it feels good.  I say it with much
admiration and respect to all the community members."

[Time 0:48:32]

Rich Hickey: Yeah, so the Open Source is Not About You post was sort
of a way to be more explicit, quite explicit, about how I saw this
distinction between open sourcing something and making it available,
and the community development model that people had expected.

And I want to make it clear that when they expected, you know, a
certain kind of development model, they were making expectations of me
and the other people who are working on the project.  We are working
pretty hard on it.  It was certainly born of some frustration.

I think that people who have not run a large project with a lot of
users do not kind of understand the emotional toll of having all the
feedback funnel down to you, and especially the fact that negative
feedback has 10 times or more the impact of positive feedback in terms
of your emotional state.

[Time 0:49:27]

[Clip from: Open Source Is Not About YOU - Prime Reacts (The PrimeTime, YouTube)]

Prime: "I encourage everyone gnashing their teeth with negativity at
what they think they can not do, instead pick something positive they
can do and do it."  Beautiful line right there.  "Rich."

Unidentified speaker: Yeah.  Nice.

Prime: "P.S."  Good life advice.  This is, I mean, yeah, just do this
on Twitter.  Your life will become a lot better if you just do that.

Chris Houser: His reactions were kind of raw and emotional, which was
not usually how he communicated.

Rich Hickey: I knew I had to protect my own emotional state and my
creative process.  And so that post was a way to sort of articulate,
"This is how I see it working."  And I think, like all things I have
said, it had my name on it and it is still up.  And, you know, I said
it and I do not retract it.  But I was certainly hurting at the time
when I wrote it.

[Time 0:50:16]

David Nolen: Clojure in many ways is a personal project, right?  It
was Rich's personal project.  And in fact, he designed the project in
such a way that it could remain more or less a personal project.  It
is going to be one or two or three people that work on the language.

Michael Fogus: He was not working in that fully collaborative model
that I think a lot of people were expecting open source to be.

Stuart Halloway: A good cohesive open source project does a lot of
saying no.  There is the obvious saying no, which is, idea comes in
and it is bad, you say no.  And then there is the, what is surprising
to people who have not done it for a while, which is, an idea comes in
and it is good, you usually still say no, right?  Because if you do
not say no to most things, you get something that does not make sense
in combination.

[Clip from: A History of Clojure by Rich Hickey (HOPL)]

Rich Hickey: This is a code retention diagram, so it shows when code
has been introduced, colored by year, and then what happened to that
code over time.  So if the code got changed or removed, then you would
see that that band would diminish across time.  And you can see, I
think, what I would call a nice layer cake in Clojure, in that there
is a high degree of stability.

[Time 0:51:20]

Alex Miller: The internet is sort of tuned for a faster speed than we
typically work at.  So we have had challenges over the years with
trying to convey to people how we work and how we want to work with
community.

Rich Hickey: Early on, I do not think I could have argued, you know,
for the fact that, "Well, if you take this trade-off, and you allow
for a conservative process that does not say yes to everyone, what you
will get in the end is stability year on year."

Michael Fogus: Our users expect that the code that they wrote 10 years
ago runs for the next 10 years.  And it has, and it will, and that
purely fully collaborative open source model is not the way that you
get a language like that.

Alex Miller: I do not think we have made the best, you know, leverage
out of our community that we could.  I think there is a lot of smart
people with great ideas, and I would like to do more to let them
participate in the process.

[Time 0:52:24]

Rich Hickey: Now we are on the other side of, you know, 18 years, and
if you ask people, I think you will find that a lot of people value
the stability of Clojure quite highly.  And that is what makes it
something that you can use for professional development, because you
know it will continue to behave, and that the team that makes it is
super concerned about stability.  It is a trade-off, for sure, and we
took this path.

Early days, the biggest problem was getting other people to
understand, especially both of our parents.  Like my dad never got my
plan.  When I would explain, you know, what open source was, and what
a programming language was, and that I did not expect many people to
use it, and that I could never sell it, he just did not see how that
added up to anything viable.

[Time 0:53:16]

But actually, I think some of our biggest challenges were much later.
You know, we had been doing Cognitect for a while, and having, you
know, spent down retirement savings early on, we did not really know
how we would be able to retire.  Clojure was successful, and we were
comfortably making a living, but did not have a recipe for retiring.

Steph Hickey: Right, comfortably making a living, presuming we just
kept working forever.

Rich Hickey: Right.

Steph Hickey: But you had the reputation to do that, but yeah, there
was no not working.

Rich Hickey: Cognitect did not really have an exit strategy, so that
was something Stu and Justin and I were working on when we started
talking to Nubank.

[Time 0:54:07]

## São Paulo, Brazil

Ed Wible: My name is Edward Wible.  I was a co-founder of Nubank back
in 2013, and today I am a distinguished engineer at Nubank.  Nubank is
a greenfield startup financial institution.  It is a bank that started
in Brazil.

Lucas Cavalcanti: I am Lucas Cavalcanti.  I am a distinguished
software engineer at Nubank, and I am a senior architect as well.  We
started the company aiming at having 1 million customers in 5 years.
We ended up reaching that goal in like 18 months, and then we hit 10
million customers in another 2 years, and then we changed again to 100
million customers.  100 million is like half of Brazilian population.

[Clip from: Exploring the Hidden Superpowers of Datomic (Clojure Conj, 2014)]

Unidentified speaker: It is not clear that a legacy base of COBOL,
duct-taped together from decades of mergers and acquisitions, it is
not clear that that is the ideal platform to build a bank today, which
is frankly a mass consumer technology product.

[Time 0:55:04]

Ed Wible: We tried to think carefully about what we wanted to build
and how we wanted to build it before we launched into typing.

[Clip from: Exploring the Hidden Superpowers of Datomic (Clojure Conj, 2014)]

Unidentified speaker: We actually did not know about hammocks back
then.  We used chairs, and we sat down with a blank piece of paper and
said, "What is the ideal platform for a bank if we were going to make
a bank now?"

Ed Wible: And one of the things I did at that point in time was read
this Out of the Tar Pit paper by Ben Moseley and Peter Marks.  They
argue that mutable state is sort of the accidental complexity that
makes systems really monstrously complex and difficult to debug,
eventually.

[Clip from: Exploring the Hidden Superpowers of Datomic (Clojure Conj, 2014)]

Unidentified speaker: And that led us on a research project that
initially brought us to Datomic, ironically, and then Datomic brought
us to Clojure.

[Time 0:55:48]

Stuart Halloway: So Ed actually discovered Datomic and said, "Look,
this is a database that looks like a ledger.  Right?  It is a database
where all the facts are still there.  You can not throw things away.
This sounds like a great fit for a bank that does not want to be an
old-school dinosaur bank."

Ed Wible: You might think, "Why does that matter?  For a new startup,
it is going to be small at the beginning."  But the business strategy
of Nubank was to become a retail bank.  And there really are not any
successful tiny retail banks that reach the sort of scale that we were
aiming for.  So we were either going to get big or die trying.

[Clip from: Datomic at Nubank, Simplicity Scaled by Jordan Miller (reClojure, 2025)]

Jordan Miller: We have over 3,000 Datomic databases, some with over
100 billion datoms.  We have 4,000 microservices with Kubernetes.  We
process 72 billion daily events via Kafka.  And we routinely handle
millions of requests per second.

[Time 0:56:38]

Ed Wible: The scaling was, I would say, violent.  It was so fast, it
almost poured concrete over -- whatever we had started with in the
beginning had to be good enough, because there was no time to go
revisit that, so it just scaled up and up and up.

Rich Hickey: Nubank was a customer of Datomic like others.  You know,
we just started noticing, over time they grew and grew, and eventually
they needed more support from us than ordinary.

Stuart Halloway: We just realized that this level of involvement
needed something more.

Michael Fogus: The seeds of the acquisition were created when Stu went
down to Clojure South and met with the leadership at Nubank.  The
early idea of bringing the companies together were really sown during
that time.

Rich Hickey: Stu was going down there to act as a consultant, and we
started conversations about, you know, maybe we should join forces.

[Time 0:57:37]

Stuart Halloway: And their culture was built around trying to
understand and apply in their context, not just Clojure and Datomic,
but the values of the ecosystem.  I felt like after that meeting it
was kind of already a done deal.

[Clip from: Datomic at Nubank, Simplicity Scaled by Jordan Miller (reClojure, 2025)]

Jordan Miller: Acquisitions can carry some baggage.  Concerns about
control, direction, and values.  But in this case there was something
deeper.  There was actually alignment.  Nubank had this mission to
simplify banking for Brazilians, and that resonated with Datomic's
philosophy of simplicity in software.  It is a shared commitment to
reducing complexity that made the partnership not only workable, but
powerful and beneficial.

[Time 0:58:16]

Michael Fogus: With Nubank acquiring Cognitect, there is a lot of
uncertainty.  You never quite know what is going to happen, but there
was a real sense that they were in with both feet and willing to
support the language and the people who make the language.

Ed Wible: The riskiest part of it, I think, having an independent
company that is stewarding a community versus a bank that is
stewarding a community is two different things, and I think the bank
version of that is rare, right?  Maybe unheard of in the history of
technology.

[Clip from: Datomic at Nubank, Simplicity Scaled by Jordan Miller (reClojure, 2025)]

Jordan Miller: Millions of people trust us with their hard-earned
money.  And we are helping millions of people be empowered with their
money.  Nubank is the biggest independent bank in the world, and it
runs on Clojure and Datomic.

[Clip from: Nubank (NYSE: NU) Rings The Opening Bell (New York Stock Exchange, YouTube)]

Unidentified speaker: Please welcome Nubank in celebration of its
listing.  To honor the occasion they are ringing the opening bell of
the New York Stock Exchange.

[Applause and cheering]

[Time 0:59:12]

Alex Miller: My life really did not actually change much through the
acquisition.  I continued to work on the same things I was working on,
with the same people, in the same place, but we had more resources,
and over time we were able to grow the team with Nubank's support.  We
have been able to put hundreds of thousands of dollars into supporting
open source Clojure developers.

Michael Fogus: They are willing to really put monetary support into
Clojure community projects.  I think that that has been extremely
beneficial for the language.

Ed Wible: I think Rich's talks were really instrumental in attracting
people to Nubank, to be able to work with the concepts, and the way,
his clarity at laying out things like in Simple Made Easy.  It is
clear that he was distilling a massive amount of experience into a
very tiny subset of, these are the things that really work best.  And
I think that that sort of, let us do the best work of our lives, let
us reach for the absolute best tool for the job that we are doing,
that is still alive in the culture at Nubank today.  I think Rich has
a lot to do with that.

[Time 1:00:19]

Rich Hickey: So I retired in 2023, a couple years ago.  What I mean by
retirement is I no longer work for money.  But it does not mean I no
longer work.  And in particular, I am still actively working on
Clojure.  I work with the Clojure team.  I am designing features.

Alex Miller: We meet every morning at the same time in the same online
place, and he knows where that is.  And if he wants to join, he will
show up.  He is retired now.

Eric Thorsen: Except, you know, I had a conversation with Stephanie,
his wife.  She says, "You know, he kind of sits in the same place
around the same gear.  Kind of looks the same to me."  Which I thought
was a great comment.

Rich Hickey: So why would I do that?  Well, I think because I am able
to is one reason, but a much more important reason is I do want to get
back to that feeling I had when I gave myself that sabbatical.  The
feeling that I could, you know, pursue my ideas without concern for
the outcome.

[Time 1:01:17]

Eric Thorsen: He is likely going to be working on something else.
Again, something he is passionate about, something he is really
interested in, something he is going to do a lot of deep research on,
likely around music.  So if you talk about it that way, then no, I do
not think he is ever going to retire.

Chris Houser: I think it will be interesting to see when Rich chooses
to step down even more from his involvement in Clojure, presumably at
some point in the future.  I think we have people already in the
community who have the wisdom and bearing and interest to do a good
job continuing to shepherd it, and the language itself really does not
need to change that much for it to continue to be a platform for
vibrant exploration of computer science ideas and business ideas and
whatever other programming things you want to do.

[Time 1:02:08]

[Clip from: A Love Letter to Clojure by Gene Kim (QCon 2020)]

Gene Kim: Clojure really introduced the joy of programming back into
my life.

[Clip from: A Decade on Datomic by Davis Sheperd & Jonathan Indig (Clojure Conj, 2025)]

Unidentified speaker: We are software engineers at Netflix.  And today
we are going to talk about a system that we work on, built on Clojure
and --

Unidentified speaker: Datomic.

[Clip from: Twelve Years of Component (Clojure Conj, 2025)]

Alessandra Sierra: If you had told me in 2007 that nearly 20 years
later people would still be using Clojure, and that I would get to
travel all over the world talking about it and working with other
people, I would have thought you were absolutely out of your mind.

[Clip from: Clojure in Live Sports Television (Clojure Conj, 2024)]

Christoph Neumann: I have a personal mission.  I want to continue to
take Clojure outside the Clojure community.  I want developers to
learn about how Clojure loves the messy real world.  And I want them
to be able to make bulletproof software that is fun to maintain.

[Clip from: The Amazing Clojure (reClojure, 2022)]

Unidentified speaker: There are many, many people that make Clojure
great.  But I personally think Rich is one of the most important
computer scientists of the last 20 years, maybe ever.  And it is
really all about the way that he approaches problems and problem
solving, and making that the focus of everything.

[Time 1:03:10]

Steph Hickey: I think people underestimate, maybe, that the act of
creation is a deeply human act.  That it is not, I woke up one day and
typed some stuff in.  It is not that I happened on a thing.  It
involves a huge personal effort to explore the ideas, the problems
that you are looking to solve, the possible solutions.  It is a big
investment of self.

Particularly in this day and age where you can generate code, you can
generate a novel.  If you have something to say that another person,
an audience, a viewer, a user, is going to find impactful to them,
that something to say is human, and it is only human.  And that is a
view that I have on Clojure.  Is that this was one person's vision and
personal investment.  With all the vulnerability.  It is not a story
of a thing.  It is a story of a person.

[Time 1:04:15]

[Clip from: Hammock Driven Development (Clojure Conj, 2010)]

Rich Hickey: If I could advocate anything, do not be afraid.
Especially do not be afraid of being wrong.

[End of clip]

Rich Hickey: For my work, the most important thing is freedom.  You
know, sort of intellectual freedom.  And that is something you have to
give yourself.  I do not think many people will pay you to have
intellectual freedom.  And so I was very lucky to give myself that
opportunity once, and to now be at this end of my career and look at a
freedom all the way to the finish line.

[Time 1:04:59]

Clojure to me means a bunch of things.  It is a project and a product
and a tool.  It is something I made and something I created.  I think
it is a set of ideas which are bigger than it.  It is a continuity of
Lisp and Lisp tradition.

And it is a community I put together that is even more powerful, I
think.  It is not something I envisioned as a whole when I started.  I
was thinking more about the thing I was making, you know, the thing.
And the fact that the thing is now part of an ecosystem and a
community and a lineage --

Yeah.

And a set of ideas, you know, is big for me.  It is just all those
things holistically.
