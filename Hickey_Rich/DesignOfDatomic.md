# The Design of Datomic

* **Speaker: Rich Hickey**
* **Conference: Clojure/West 2012 - March 2012**
* **Video: [https://www.infoq.com/presentations/The-Design-of-Datomic/](https://www.infoq.com/presentations/The-Design-of-Datomic/)**
* **Video 2: [https://www.youtube.com/watch?v=Pz_NvY1kw6I](https://www.youtube.com/watch?v=Pz_NvY1kw6I)**


[Time 0:00:00]

```
slide title: The Design of Datomic

Rich Hickey
```

Thanks, Alex, so much for putting this together.  It is great to be
here again and hear everybody's stories about using Clojure, and also
to tell my own.

I know everybody has got the same question, which is, "What is going
on with the hair?"

[Audience laughter]

So somebody told me if I grew my hair like this and got a phone booth,
something interesting would happen.

[Audience laughter]

I just have not found the phone booth.  No, seriously, I am trying to
get into the Foo Fighters, but they have not called me back.

So today I am going to talk about Datomic.  It is a database that we
built in Clojure.  And I really want to talk about the ideas inside
Datomic.  It is not really about showing code, or trying to sell it or
anything.

[Time 0:00:52]

```
slide title: Overview

+ Problems
+ Solutions
+ Implementation
+ Summary
```

And I am going to talk about it from three perspectives.  First, what
problems were we trying to solve?  The second, what are the solutions
to those problems, sort of in the abstract.  And third, a little bit
about how we implemented those.  And then a little summary.

[Time 0:01:12]

```
slide title: Problems
```

So in terms of problems, of course all the problems turn into the same
problem at some point, right?  Which is dealing with complexity.

[Time 0:01:15]

```
slide title: Complexity

+ Out of the Tar Pit
  Moseley and Marks (2006)
+ Complexity caused by state and control
+ Close the loop - process

[ Image of six figures showing the steps of braiding four strands ]
```
![0:01:15 Complexity](DesignOfDatomic/complexity.jpg)

And when I was first working on Clojure, my first year or second year
on Clojure, I found this paper, and it was very inspirational.  It is
called "Out of the Tar Pit".  And the authors had sort of pegged the
set of problems that I had also pegged.  We are dying with this
complexity, and most of the complexity is caused by state, and the way
we manage state, or fail to manage state.

And they also identified control as a source of complexity.  And by
that they meant sort of imperative programming, or even functional
programming, being too explicit about control.

And this paper was really inspiring.  It actually was the paper that
caused me to stick to my guns and make Clojure immutable by default,
and all the data structures immutable.  I mean, I had all kinds of
ideas in the air, and I was right on the edge.  But when I read this
paper, I am like, "Well, let me just do it."  And so I credit it as
very much an inspiration.

But there are a lot of challenges in the paper.  It is not a paper
with answers.  It is really a paper that poses a problem statement.
And they proposed functional programming and declarative programming,
and declarative programming as expressed by relational algebra, as
sort of a recipe for getting out of the tar pit.  Writing programs
that were easy to understand, that were fundamentally simple, that
were free of the complexity of both state and control.

But there is this problem with the paper.  It gets to this point where
they talk about, you know, there is this state which you are going to
interact with relationally, and then maybe your program gathers
information or produces information, and then it goes back.  And,
like, this state, it magically appears, and it magically can get
changed.  And the paper really does not address it at all.  It does
not even propose answers.  It is just like, "Somehow this could get
updated."

And for me, that is this throbbing problem, because this is really
where we end up.  If we adopt a functional programming language, or a
functional style of programming, we are still stuck with process,
right?  We have some constructs in Clojure for dealing with process,
but in the end, usually process produces information.  That
information has to go somewhere.  That somewhere is the database.  And
then the program has to get it back out of the database and start
dealing with it.  And that interaction of process outside the system
and back is really a problem.

It is, you know, everybody who is working in Clojure still knows how
nasty it is to try to deal with the database.  So Datomic is about
closing the loop, and solving the process problem.

[Time 0:04:00]

```
slide title: Declarative Programming

+ Better at data than OO et al
+ Over there - trapped in servers
+ What's the data basis?
```

Another problem we are trying to deal with is the lack of declarative
programming.  And we have already seen this situation improve now,
right?  We have Cascalog, we have core.logic.  That kind of stuff is
really important, because declarative programming and logic
programming, it is just another level up from functional programming.
It is another further abstraction away from how to do things, and a
concentration and focus on what you want to accomplish, what the
problem is.

And right now, most people, if they do declarative programming at all,
they only do it when they write SQL, right?  It is something that is
over there.  These servers know how to do this.  They have these
declarative languages, and they are very powerful.  They are much
better at manipulating data than our programming languages, including
languages like Clojure.  They are another level higher.

You do not typically write by hand a parallel hash join, but a
database server, when given some declarative commands, does it for you
all the time.  So there is a lot of value there.

But again, one of the problems with all logic languages traditionally
is they have this notion of an ambient basis.  In other words, I am
going to issue a query.  Against what?  Where is that stuff?  How did
it get there?  And when you look at it again, will it be different?
And how do you know when it is going to be different, and why?  And
can you go back to something?

Prolog, Datalog, all these languages did not really focus too much on
the data side.  They focused on the query side.  And even the query
languages we have, again, do not really focus on the data side.  So
how can we give this kind of programming a sound basis is one of the
problems we are trying to solve.

[Time 0:05:33]

```
slide title: Over There

+ Client-server limitations
+ No basis
+ Round-trip fears
+ Fear of overloading server
+ Coupling questions with reporting

[ Image of two tin cans connected by a string ]
```
![0:05:33 Over There](DesignOfDatomic/over-there.jpg)

In addition to the declarative programming being over there, we have a
general problem with stuff being over there at all.  Client-server
programming has a ton of built-in limitations that often you do not
really get to see.

The first is this basis problem, right?  If I issue two queries in a
row against a server, what has happened in the interim?  You have no
idea.  You have no way to recover the same basis for asking two
questions.  Which leads to all this fear, right?  You are afraid of
issuing multiple round trips, so you try to pile on everything you
might want to know into this request.

The other thing is, even to read anything, you have to send it over
there.  So you end up with very complex queries in order to, in one
shot, get everything you might need.  And those queries burden these
servers, so you are afraid also of overloading them.

And you see it in little ways you do not even recognize.  Like in SQL,
you will often ask a query, and part of the query is actually
answering your question: which records satisfy these constraints.  And
another big gob of your query is about pulling out the fields you want
for your reporting job, because you want to get it all done in one
round trip.  Those two things have nothing to do with each other.  You
have just glommed them all into a query because that is how
client-server works.

So can we do that better?

[Time 0:06:51]

```
slide title: Consistency and Scale

+ What's possible?
+ Distributed redundancy and consistency?
+ Elasticity
+ Inconsistency huge source of complexity

[ Image of nodes A to G on a ring, with an arrow labeled "Key K" pointing
  between A and B, and the note "Nodes B, C and D store keys in range (A,B)
  including K." ]
```
![0:06:51 Consistency and Scale](DesignOfDatomic/consistency-and-scale.jpg)

The other thing we are looking at trying to solve is, how do we
embrace some of the advances that have been made recently in making
scalable systems that are arbitrarily scalable and distributed?  And a
question I had was, what is possible?  How much of that, the goodness
of something like BigTable or Dynamo, can we leverage without giving
up consistency?

Because I think consistency is really important.  If you do not have
consistency, you have now taken on a huge boatload of additional
complexity.  There are definitely cases in which you have to make that
tradeoff.  You say, "I need arbitrary write scaling.  I am dealing
with huge data.  I am going to have to make this tradeoff."  And that
is why these systems were built.

But these systems are full of cool research and capabilities that do
not necessarily have to be applied to the problem that they were
designed around.  So can we get some of the best of both worlds?  Can
we get consistency?  And if we do, how much scalability can we get at
the same time?

Another advantage of these kinds of systems is their elasticity.
They, as a rule, tend to not be driven by pre-configuration, but they
are much more dynamic.  So that dynamic nature is something else we
would like to get.

[Time 0:08:09]

```
slide title: Flexibility

+ Sparse data, Irregular data, Hierarchy
+ Multi-valued attributes
+ Freedom from structural rigidity/pervasion

[ Image of a large database schema diagram, faded into the background, and
  a stack of documents ]
```
![0:08:09 Flexibility](DesignOfDatomic/flexibility.jpg)

I think everybody who pursues a database other than a SQL database
partially is looking for some more flexibility in data representation.
Everybody is tired of the rectangles, and the rigidity there.  People
want to do sparse data, they have irregular data, they have
hierarchical things, and so document stores have become popular for
doing that.  Multi-valued attributes are particularly nasty, and
everybody would like a nicer way to do that.

I think the biggest thing you want, though, in pursuit of flexibility,
is long-range flexibility.  All right?  Day one, flexibility is
straightforward.  "I use this document store, I can stick anything in
it."  OK, that is great, that seems flexible.  But flexibility is not,
you know, this is not flexibility.  Flexibility is moving, right?

So now time passes.  You have to remain flexible.  And that is where
you can trip up.  Because if you have encoded any structure at all,
and that could be a set of tables, or what you have chosen to put in a
document, you have now got this structure that your future changes
need to contend with.  And that structure is something that is
impeding your flexibility to change your system and to move it
forward.  So I call that pervasion of structural rigidity.  Does it
get into your program, and make your program harder to change?

[Time 0:09:26]

```
slide title: Time

+ Old-school memory and records
+ The kind you remember
  ... and keep
+ Auditing and more

[ Image of a clay tablet with cuneiform writing ]
```
![0:09:26 Time](DesignOfDatomic/time.jpg)

Another thing we would like to solve is the time problem.  In general,
I think databases do not actually deliver the words they claim to.
They claim to be storages of memory, and to have records.  But before
computers, these things had meaning that was a lot stronger than the
meaning we deliver typically, right?  When we remember things, we
actually remember them.  We do not replace our old phone number with
our new phone number in our head, in the phone number spot.  Memory is
something that you keep around, and records are something that you
keep as well.

Many, many systems have to do this.  Many systems that do not have to
do it would like to be able to do this, because it really gives you a
lot of power.  You can audit things.  You can potentially look at
different points in time.  You can really keep track of what has
happened.

I mean, how many people have ever worked in a system where it was not
really working that well, and then more data got into the database,
and it started working?  And no one could ever figure out why, and no
one ever bothered to go back, because they actually could not.  Hands.
Yeah.  I mean, this is what it is like.

So could this be better?  How can we leverage time and actually get it
right?

[Time 0:10:40]

```
slide title: Perception and Reaction

+ No polling
+ Consistent

[ Image of rays of light going from the sun to an object, and from the
  object to an eye ]
```
![0:10:40 Perception and Reaction](DesignOfDatomic/perception-and-reaction.jpg)

And finally, the last problem is, how do we incorporate perception and
reaction?  There was another big part of the tar pit paper, was
building systems that were reactive, that somehow knew when there was
novelty so they could act upon it, versus having to poll.

And this is something that is really difficult to do.  I mean, some
databases have stuff built in.  You can set up an event system, or a
queue system, alongside to sort of get events.  But in general, there
is this sort of inversion problem you have, where all you know about
change is that it is happening over there.  And if you really want to
know that change happened, you have to go look over there, and you
have to keep looking over there.  And so we would like to do that
without polling.

On the other hand, ideally, perception is a consistent thing, right?
When the light bounces off of you, barring some really nasty
interference, what you get is a pretty stable view of what happened.
And that stability, that consistency of perception, is another thing
that is really important if you want to build a decision making system
on the other end.

[Time 0:11:47]

```
slide title: Solutions
```

So we will just, again, sort of go through those same points and look
at how to do it.

[Time 0:11:52]

```
slide title: Model

[ Image of three boxes, each labeled "Peer App" and each containing four
  cells: React, Remember, Perceive, Decide.  Below them is a box labeled
  "Coordination Services: Process, Store, Communicate".  A solid arrow goes
  from the Decide cell of each peer app to the coordination services, and a
  dashed arrow goes from the coordination services to the Perceive cell of
  each peer app. ]
```
![0:11:52 Model](DesignOfDatomic/model.jpg)

This is what we are trying to get to.  We are trying to make
applications that are really empowered.  They are empowered to
perceive what is going on in the world.  They are empowered to react
to the things that are of interest to them.  They are empowered to
remember anything that is of interest to them, and to make their own
decisions.

And the idea behind Datomic is, can I design a system that does this,
and what do I need minimally under the hood to facilitate this?
Because it is pretty easy to understand what you would want in the
peers, but what do you need underneath that to make that go?  And that
is glommed together right here as something I am calling coordination
services, but I will split that out later.

[Time 0:12:38]

```
slide title: State

+ The database as an expanding value
  + The past doesn't change - immutable
+ Process requires new space
+ Fundamental move away from places

[ Image of tree rings, faded into the background ]
```
![0:12:38 State](DesignOfDatomic/state.jpg)

So the first thing we have to do is really get coherent about what we
mean when we say "state".  And this is the problem now.  We are trying
to incorporate process, and we know how to do state in a program,
right?  We have values, and value is great.  OK.  But then we know
time passes, and there is another value.  When you want to put that in
a database, what are you going to do?

Traditionally, databases have replaced things in place.  I am going to
call that place-oriented programming.  And there are a lot of negative
aspects to that.

We need a different idea.  We want to try to preserve the tenets of
functional programming, but what does it mean to have a value that
changes?  Well, one way to think about it is if it only changes by
expansion, or accretion, like these, can you see the tree rings back
there?  I was not sure how subtle.  Those are tree rings.

So tree rings, right?  They just keep going out, right?  The inside,
it is still there, right?  It is like a value that gets bigger, but it
never actually changes in place.

So there is this in-between world, right?  There is stuff, and then I
change the stuff.  That is update in place.  And, like, what happened?
Who knows, it was all over itself.  And then there is stuff, more
stuff.  That is actually pretty easy to understand, because if I knew
this and then you said that, it is like, "OK, this plus that."  I can
get a grip on that as a value.

There is a more complex way to talk about this, which is the value
extends over time, and you are just discovering it as time passes.  It
is like, was it StarCraft?  Like, you move and then you see more of
the map.  You just run your business more and you see more of your
database.  It is a way of thinking about it.  Although my wife warned
me about the determinism problem of saying that, and now I have said
it.

But the fundamental idea is that the past does not change.  That gives
us something we can hook onto and build on top of.  It is not exactly
a value.  It is not like 42.  I mean, 42 does not get a little bit
bigger.  But it is a new notion of a value, where the core of it
remains intact, and all you can ever do is sort of grow it.

[Time 0:14:49]

When you think about it this way, you realize a few things right away.
Which is that process, and process is what I mean by either genuine
novelty, there is new information in the world, or what we would
consider updates, right?  The word "update" is kind of bizarre, right?
If you have a new phone number, you did not actually go to your other
phone number and change some of the numbers, right?  It is not really
update.  We think of it as update because we are associating with the
same attribute of the same entity.  But it is actually novelty.  So
process is about novelty.

When you take this idea of state, you realize the first implication is
new state means new space.  We have to get new space.  Now, I do not
think anybody with a tree in their backyard is worried about the trunk
size of the tree overrunning their house, right?  There is actually
not that much novelty in the world relative to whatever is already
there.  No one is growing their business at 10x per year or anything
like that for an indefinite amount of time.  So we are going to accept
that.  Process requires new space.  It is a given.

It is like when Clojure, when I said I want persistent data
structures.  That requires garbage collection.  You have to sort of
make that decision and say, "OK, I am going to accept that as a
given", and then design a system from there.

The other thing that is fundamental is we have to move away from
places.  Places destroy this entire idea.  There is no way to have
places and this idea of a value.

[Time 0:16:23]

```
slide title: Process

+ Reified
+ Primitive representation of novelty
  + Assertions and retractions
+ Other transformations expand into those
```

So let us talk about process now.  So process is about novelty.  There
is either new information or information has "changed", right?  This
is the way you say "changed".  It requires four fingers.  It is the
same thing, change, right?

The first thing you need to do with process to build this system is to
reify it, right?  You need to make a thing out of it.  What happens in
an update-in-place system, right?  You look at the world, and it is
like this, and you look at it later, and it is like that.  What
happened?  Where is what happened?  It is gone.  It is just the effect
of a bunch of independent things.  It never really had a life of its
own.

And so what we want is we want to reify process.  We want to make it
something that we could hold on to, touch, pass around.  There is
tremendous value in making novelty concrete.  And so we are going to
do that.

The other answer to the process thing is that you need to find some
representation for novelty.  When people hear about new information
requires new space, they are like, "Oh my God, if I change your email,
you are going to save the whole document again?"

Well, that statement has a ton of presumption in it, right?  It
presumes that the only way you could possibly change somebody's email
address is to store their entire document again.  Who says that?  It
is not written down anywhere.  It does not have to be that way.

So one of the things we want to make sure is, when we grow our value
and we represent the process, which is what is new, that that process
is minimal, that our representation of novelty is minimal.  It is as
small as it can be.

And one way to do it, I am not saying this is the only way, but one
way to represent novelty is to say, we are only going to represent
data as facts, and the only way we are going to represent process is
as the assertion or retraction of a fact.  And we will talk a little
bit more about facts later.

And anything else that might happen in the world, we can boil down
into that.  We can represent that way.  And that becomes really small.
"I now assert your email address is this."  I do not care about your
document.  There is no document.  And there is no more space required
to say that than the amount of novelty.

[Time 0:18:40]

```
slide title: Declarative Programming

+ Move query into applications - Datalog
+ Make queries work on anything
+ Extend to user code
```

For declarative programming, I think this is actually the easiest
part.  We have already seen this get added to Clojure and other
languages, languages like Datalog.  We are particularly going to
choose Datalog, but there is nothing that says you can not have other
or more query languages.

The important thing, though, is we want this in the application.  We
want to move this declarative power inside the application.  We also
want it to be integrated with the rest of the application, as opposed
to being sort of a dedicated system that only works about itself.

We want to extend this programming so that it can apply to the data
structures you have in memory in the rest of your program.  So you
want to make queries work on anything.  And you want it to be
extensible to user code.  So this is the way it really becomes part of
your application, so that it can call your code and vice versa.

[Time 0:19:32]

```
slide title: Over There

+ Move the data
  + to storage service
+ No privileged access
+ No dedicated accessors/compute
+ Applications are peers
```

To solve the "over there" problem, we have to move the data to neutral
territory, right?  One of the problems of client-server is it is based
upon a model of hardware that is disappearing on us, right?  There
were these servers, they were really expensive.  It was expensive to
get a machine with big processors, and big memory, and big disks, so
it became a really important and rare thing.  So sending the stuff
over to the server made sense.

Now, with SSDs and fast networks, the privilege of data access that
was possessed by that server is no longer unique to it.  It can be
possessed by any machines.  And therefore, moving the data out of the
privileged control of a single machine becomes a critical underpinning
to building a system where you have peers, and you actually can spread
around your computational load and your data access.  So we want no
privileged access.

This idea begs the question of, so what is storage?  I mean, it is not
actually a disk.  There are not a lot of disks that you can connect
multiple processes to.  Now, there are SANs and things like that, and
there are systems built around that, and that is a flavor of this
idea, moving the data to neutral territory.

But you can encapsulate the idea of a SAN, and all of these concepts
of data being over there and universally accessible, in the idea of a
storage service, right?  There is some service that has the storage.
I do not know if it is one machine, or 10 machines, or 100 machines.
I do not know where it is.  I do not want to know anything.  I just
want to say, "Give me this block of information", and it says, "Here
you go."  And those services exist, and some of them are very capable.
So you want to take advantage of these services.

No dedicated machines, no special accessors.  We can always
superimpose that, right?  If for some reason, for working set
coherence, we want to have one machine only does the A's and one only
does the B's, so we get more scalability, you can always do that over
the data.  You do not have to make an A machine and a B machine, with
the A disk and the B disk, right?  You can make an A working set and a
B working set, and a storage service that everybody can access.  You
will still get those benefits of locality.

So you want to separate.  And this is the same thing, right?  This is
the same thing we saw in Clojure.  Most design is taking stuff apart.

And we are going to call the applications peers.  At the point in time
that they have as good access to data as any server ever had, they are
peers in the system.  And the notion of a privileged server for this
purpose goes away.

[Time 0:22:09]

```
slide title: Consistency and Scale

+ Separate reads and writes
+ Turn consistency/scale tradeoff into two
  + with different answers
+ Transactions for writes
+ Immutability for reads
```

So how can we take advantage of these scalable storage systems, and
redundant storage systems?  The key is to actually separate reads and
writes, right?  As long as you are doing update in place, there is a
place.  You are putting stuff there.  If someone wants to see what has
happened, they have to go there.  If they want to see something
consistent, they not only have to go there, they have to go there and
stop everybody else, right?

Again, this place orientation is a killer architecturally.  It just
stops everything.  You can not do much better than that.  There are
very complicated systems that try to pretend everybody has a writable
database locally that is updated in place, but they are very
expensive, and very, very complex, and not really delivering a lot of
these benefits.

So we want to separate these two things.  When you separate them, when
you say writing happens over here, reading happens over there, you now
can make independent decisions about the availability, consistency,
scalability tradeoff.

And that is what Datomic does.  It says, "You know what, I am happy
with traditional scalability of consistent systems."  In other words,
I like transactional systems.  I like transactional servers.  I have
yet to build a system that soaked the server.  I know plenty of other
people who are in the same boat, right?  The only way they soak
servers is with queries, almost never with writes.  So if you had a
server that only handled writes, you would be able to accommodate a
lot of business and other problems.

So we segregate writes, and we use transactions for writes, and we do
only that there.  And then what we do is we have the output and the
results of transactions be immutable.  By making it immutable, we have
solved the place problem, right?  If I want to see something
immutable, do I have to go where it was first made?  Could I go to a
copy?  Sure.  A copy is just as good as the original place.  So we
write our stuff someplace where we can make many copies.  These
storage services generally are highly redundant.  They keep three or
more copies.

And then we can read that a la carte, from anywhere, at any time.  So
now the consistency problem, you do not need transactions to deliver
consistency for reads.  You only need that because you were doing
place-oriented programming.  When you pull those two ideas apart, you
can make a different decision.  So anybody who says, "Oh, you have to
do blah", you say, "Are you talking about place-oriented programming?
Because that is not the only kind of thing there is, or could be."

[Time 0:24:39]

Once you have immutable data, you can move it around.  Which means
also, once you have read something from somewhere, could you remember
it?  Sure.  Are you going to worry about that?  "Ooh, I wonder if this
is still good."  No, you do not have to worry about it.  As soon as
somebody has told you it is immutable, you can cache it relentlessly,
as many places as you want, as often as you want, wherever it makes
sense.

So in this way we get sort of both worlds, with different tradeoffs.
We have consistency, which means yeah, we would have availability
limited to availability for single server solutions, which can have
hot standbys and the various traditional solutions.  Then we can have
real cool, modern, distributed storage for our reads.  A little bit of
both gives you an interesting system that is consistent, and scalable
on the read side, and on the query side.

[Time 0:25:37]

```
slide title: Flexibility

+ Remove structure
  + a la RDF
+ Atomic facts
  + Datom E/A/V/Tx
+ Must include time
```

For the flexibility, we are just going to remove the structure, right?
A good example of this is RDF, right?  RDF said we can represent
anything in the universe with subject, predicate, object.  And they
are almost right.  That is almost right.

But just build it up, right?  What is a fact?  "Sally".  Not doing it,
right?  "Sally likes".  Still not really a fact.  "Sally likes pizza".
Sounds like a fact.  It is like, "Oh, that is good.  That is a fact."

Has she always liked pizza?  Will she always like pizza?  Now we are
sort of seeing that is not actually a whole fact, is it?  Maybe she
was allergic to dairy, and then she figured out how to deal with that,
and now she likes pizza.  She started liking pizza at a certain point
in time.  Then maybe she becomes allergic to tomatoes, and she stops
liking pizza.  Facts have time.

So we have to become atomic, but we have to make sure we are complete.
So we have our notion of this, we just call it a datom.  Mostly
because the plural of "datum", with a "u", is "data", and that is just
a generic term that means nothing now.  So we can have "datoms" if we
spell it this way.  It also makes for a cool trademarkable name.

[Audience laughter]

Which will consist of entities, attributes, values, and some
representation of time, which I will talk about on the next slide.
But the fundamental thing is, if it does not have time, it is not a
fact.  It is as incomplete a fact as "Sally".  There is something not
there.

[Time 0:27:16]

```
slide title: Time

+ Transactions are serialized
  + Datoms include tx
+ Make transactions first-class
  + thus time is attribute, et al
+ db values at points in time
  + vs time parameters
```

OK, so how do we deal with time?  Well, one way would just be to put
like a time of day timestamp on every fact.  But it ends up that, as
you will see in the rest of the system, because transactions are
serialized, they are as good a universal timeline as anything else.
And so we can instead put on the datoms, instead of putting the time
of day, we can put the transaction they were part of, and associate
the time of day with the transaction.

As soon as you do that, you are like, "If I could associate the time
of day with the transaction, I might want to associate who did it, or
what process did it, or where did we get this information from, with
the transaction."  You say, "You know what?  There is not a good
reason for transactions not to be first-class entities."  So do it.
Transactions are first-class.  And time is just an attribute of the
transaction, as could be other things.

And then you get to sort of the critical point, right?  We talked a
couple of times about basis.  You now have a notion of a basis for
computations, which is the database value at a point in time.  If we
can figure out how to deliver that, we really can deliver the time
promise.

And it was an objective of mine in this design, because I have made a
lot of systems in the past that had to manipulate time.  They had to
keep everything, they had to keep the time of everything.  Anybody
ever write a system like that, right?  You start adding timestamps or
whatever.  How is that query for finding the latest value now?  You
like that query?  How does that perform?  How many people have tuned
that query?  Yeah.  That is hard.  That is really hard.

[Time 0:28:52]

And then, once you have built a system that has this, what do you end
up with often, right?  So much of your system needs "now", right?  So
you build a whole bunch of your system that is "now", right?  Because
"now" is, like, you can not say what now is.  You are just sort of
like, "I want to ask a query.  I want the freshest answer."  So now
you have processes, and methods in your program, or functions, and you
have stored procedures, right?  They are all like the "now" ones.

And then somebody says, "OK, well, we stored all those timestamps so
that we could do historical work and auditing.  I want to ask those
same questions as of last week."  And you are like, "Now I need
another version of all of that, parameterized by time.  And I have to
go into all my joins, right, and flow around that time basis."  I have
done that.  I think that is incredibly difficult to get right, and
does not perform well.

So the idea is, instead of saying, "Make time a parameter of
everything", if instead you could say, "Look, just give me the value
of the database as of last week."  If there was some way to do that,
then the same queries and the same programs could just be handed last
week's database, and would work the same.

And that problem about that bug we had before we had a certain amount
of data?  We could go back and look at it.  When was that happening?
It was happening at 11 o'clock.  Give me the database as of 11
o'clock.  Let us see it.  Oh, look, there is a problem.  Here is the
problem in our code.  It is fixed.  The next time, that will not
happen to us.  So we are going to shoot for that.

[Time 0:30:17]

```
slide title: Perception and Reaction

+ Push process
+ Query process
+ Before/after db values
```

As far as perception and reaction, the idea is we have reified
process, right?  However we are going to represent change, we are
going to be able to push it around.  And that is all we are going to
do.  It is going to be data, and we are going to push it, right?

Once I have pushed you some data, you have got a query engine that can
query arbitrary data.  If you want to react to specific things, what
do you do?  You just query the novelty, and you can do that.

It ends up that the novelty alone is not enough to answer all the
kinds of reactions you want to have.  Like you might want to see, this
stuff was new, and what was the basis for it?  Or this stuff was new,
and where did it take us?  So it would be nice if we could get the
values of the database before and after the process event.

[Time 0:31:02]

```
slide title: Implementation
```

So that all sounds good.  How do we do this?

[Time 0:31:10]

```
slide title: Architecture

[ Image of three connected boxes:

  App Process
    App
    Peer Lib: Comm, Live Index, Cache, Query

  Transactor AMI
    Indexing, Transactions

  Storage Service (Dynamo DB)
    Redundant segment storage, on SSDs

  App -> Comm -> Transactions
  Transactions -> Live Index
  Transactions, Indexing -- Data Segments --> Storage Service
  Storage Service -- Data Segments --> Cache
  Live Index, Cache -> Query -> App ]
```
![0:31:10 Architecture](DesignOfDatomic/architecture.jpg)

This is the overview of the architecture, and this is the full
production system.  You can actually, because it is all defined in
terms of protocols and whatnot, you can fold this up and run it in a
tiny in-memory thing.  But the logical model is this.

Your application is a process.  It is going to incorporate a library,
which is going to empower it to be a peer.  That library is going to
have some communications bits, obviously, because it has got to talk
to the service parts of the system.  It is going to have a query
engine.  I will talk a little bit more about the live index and
caching.  But that goes in your application.

Then there is this dedicated machine, or it could be a set of machines
acting in standby for each other, called the transactor, whose job is
only to handle transactions and writes.  All right?  So we are going
to split reads and writes apart.  And we want a consistent world, so
we want transactions.

So essentially what a transactor is, it is like a database server.
You took away their query.  You took away their, well, they can do
internal query, but you took away their serving queries for others.
You took away their serving reads for others.  You took away their
having to manage storage explicitly.  And what they were left with is
handling transactions, and some occasional background indexing.  And
so that is all the transactor does.  It just coordinates transactions.
It accepts all the transaction requests, serializes them, and puts
them in storage.

And finally, you have this storage service.  DynamoDB is the first one
we support, but it is an example of a storage service.  You can look
at a lot of things.  There are the Riak guys out there.  I hope
someday we can work on top of them.  They have a really good storage
service, right?  It is a service.  It runs as a cluster.  It is
redundant.  It is distributed.  It has all those great properties of
Dynamo.

The idea here is if you build it on a service model, the interface to
the service, as I will talk about, is actually pretty small.  You can
make independent choices.  Again, you are moving away from something
monolithic.  You are going to end up with more choice.  Choice about
location, choice about scale, choice about price.  But Dynamo is an
example of a storage service.  And we put off all the actually
sticking bits on disks on this service.

And the peer, as you can see, can directly read back from the service.
So the transactor will put stuff in storage.  The peers will read it
right directly from storage.  They do not read it back from the
transactor.

The only interesting thing the transactor also does is you will see
this line back from the transactions to the peers.  It also reflects
the process.  It reflects the change back to any connected peers.  And
we will see how that works in a second.  So that is the overview of
the architecture.

[Time 0:33:50]

```
slide title: State

+ Immutable expanding value?
+ Must be organized to support query
+ Sorted set of facts
+ Maintaining sort live in storage - bad
  + BigTable - mem + storage merge
  + occasional merge into storage
  + persistent trees
```

So the first problem we encounter in trying to represent this is, how
do we represent this immutable expanding value?  What is the data
structure for an immutable expanding value?  It is tricky, right?

The first thing is it has to be organized, right?  I think a database,
you know, why is a file system not a database?  Or is it a database?
I know most people, when they buy databases, they are not like, "Oh,
now I can replace XFS with this database", or vice versa.  Usually the
database adds some more value to "give me whatever is stored at key or
file name X".  It is organized.  It is organized in such a way that it
can help you leverage the information you have.  One way to leverage
the information you have is to support queries, for instance.

So we want organized state, and we want it to be expanding.  So one
representation of that is, a sorted set of facts meets this criteria,
right?  Your email was this.  Your email is now that.  Because those
have times, we can just add more facts, right?  You change emails, you
like new foods, just add.  So we have the additive process.  Because
facts have timestamps, they are going to be different from each other.
But they have to be sorted in order to support query.

[Time 0:35:08]

What everybody has discovered in the past, and BigTable is an example
of a solution to this, is that sorting live into storage is a bad
idea.  It is too expensive, has tremendous overhead for the actual
write volume, the coordination, and everything else.  And it is like
place-oriented programming at its worst, is actually maintaining a
sorted index live on disk.

So BigTable, the design is really simple.  It says you should have a
bifurcated system.  You should accumulate novelty in memory, and
periodically merge it to disk, and then you can keep a sorted version
of things on disk.  And BigTable does this with big flat files.  And
what they say is, in order to see a sorted view of the world at any
point in time, you are going to have to merge.  You are going to merge
your memory view with your periodically created storage-based view, in
order to get a coherent view of now.  So this merging is an efficient
way to do this, and BigTable is a great example, and was an
influential paper for this design.

So you want to accumulate novelty in memory.  You want to occasionally
merge it into storage in a sorted manner.  The difference between what
Datomic does and what BigTable does is Datomic uses trees,
unsurprisingly.  Because what we want in memory is not some mutable
thing.  We want an immutable thing.  We know the right way to
represent that is with a tree.

Similarly, in order to get the caching and addressable characteristics
you want from putting your data on storage that the peers can access,
you really do not want gigantic flat files, right?  It is hard to say,
"I have cached this portion of this flat file."  And it is hard to do
multiple indexing jobs and have any portion of that caching you did
still be valid, because the files sort of slid around.  If instead you
store a tree of nodes in storage, then I could remember this node, and
if that node has not changed in the new indexing job, I can still
remember it.

So we use persistent trees in memory, and persistent persistent, or
durable persistent, trees in storage, and basically implement the same
idea.  Accumulate in memory, periodically merge into storage.

[Time 0:37:22]

```
slide title: Storage

+ Log of tx asserts/retracts (in tree)
+ Various covering indexes (trees)
+ Storage requirements
  + Data segment values (K->V)
  + atoms (consistent read)
  + pods (conditional put)
```

So what goes in storage?  Obviously novelty comes in.  That has to be
recorded right away if you want to meet ACID.  It has to be durable
before the transaction returns.  So there is a log created of just the
asserts and retracts.  It is, again, unlike traditional logs in that
it is not one contiguous file.  Again, that whole idea of one
contiguous file, that is super oriented around spinning disks on one
machine.  That is ending.  It is just over.  So there is no reason to
do that.  A better representation is a tree, again, for the same
reasons.  Caching, locatability, and things like that.  So we log
directly into storage.

The other thing that is in storage are these index trees.  And they
are covering.  In other words, each datom is entity, attribute, value,
and transaction.  Every index is a sorted view of all of that.  So it
is not really an index like an index that points at something else.  A
covering index has all the data you need inside it.  So it is
basically multiple sorted sets of the data, sorted in different ways,
as trees.

Because we want this to work with services, you want to minimize the
footprint of an API you use to talk to storage.  And so in our case,
what we are fundamentally based around is a storage that essentially
implements key value, right?  We are not going to use the values to
store, you know, pizza, all right?  That is too tiny.  We are going to
use the values to store entire segments of our index trees.  So
essentially we are using it as keys to blobs of index storage, much
the same way that a traditional database would store blocks of its
B-tree on the file system as blocks.  We store blocks in the key value
store.

[Time 0:39:11]

But it ends up that fully implementing the state model requires
something a little bit more than just "give me what is at this key and
value", potentially inconsistently, which is the way a lot of these
key value stores work.  In order to emulate atoms, which is part of
the model, we need consistent read, optionally, from these storage
services.  We need to be able, when required, to ask for something and
make sure we get a consistent value back.  And a lot of the systems
can do that.  You can just, you know, by turning up the number of
reads you issue on a request, you can ensure that what you get back is
consistent.

The trickier thing, which is less readily available in key value
stores right now, is conditional put.  And this is used by the Datomic
storage engine for the moral equivalent of pods, which I am so
reluctant to say that word, but effectively that is what Datomic has
inside of it.  In order to accumulate log, you need something that
allows you to build up the tail of what is going to become the new
part of the tree.

If you look at the inside of Clojure's arrays, vectors, that is how
they work, right?  They build up a tail, and only when the tail is
full do they pay the cost of merging it into the tree.  So you need
something like that.  And in order to do that potentially safely, from
dealing with multiple transactors succeeding each other, you need
conditional put.  This is something that DynamoDB has.  It is
something I am looking forward to being present in more of the key
value stores, so that we can work on top of more of those.

[Time 0:40:36]

```
slide title: Index Storage

[ Image of a tree:

  a row of roots
    T: 42 | EAVT | AEVT | VeAET | AVET | Lucene

  EAVT points to an "Index Root of key->dir"
  the index root points to directories, labeled "dirs"
  the directories point to segments, labeled "segs", of "Sorted Datoms"
  the segments are stored in the nodes of a "Storage Service" ]
```
![0:40:36 Index Storage](DesignOfDatomic/index-storage.jpg)

So index stores look something like this.  You do not have to read the
details, but it is a tree, right?  Up at the top, there is a root that
has the datoms sorted by entity, then attribute, then value, then
time.  Then the same datoms sorted by attribute, then entity, then
value, then time.  Potentially a reverse index for any reference-based
attributes.  We also do Lucene, we keep in the same way.

And then there is a three-level tree: a root, an intermediate set of
directories, and a set of data segments.  Inside each data segment are
sorted datoms.  And it is those segments, and those tree segments,
that we put into storage, entire blocks like that.  That is the
granularity of what gets stored.

[Time 0:41:19]

```
slide title: What's in a DB Value?

[ Image of a "db atom" pointing at a db value, which is a table with the
  rows:

  live            -> Memory index (live window), a tree
  being-indexed
  index           -> Storage-backed index
  history
  keys            id->key
  ids             key->id
  asOfT
  sinceT
  Lucene index    -> Hierarchical Cache
  live Lucene

  The storage-backed index has the rows EAVT, AEVT, VeAET and t.  The first
  three point to Roots, which point to the Hierarchical Cache.  Storage also
  points to the Hierarchical Cache. ]
```
![0:41:19 What's in a DB Value?](DesignOfDatomic/whats-in-a-db-value.jpg)

A database value is essentially a pointer to a couple of things.  It
is a pointer to the live tree in memory, which represents everything
that has happened since the index on disk was made.  So you have a
persistent in-memory sorted set that you merge with the one off disk.
So you have a pointer to the memory one, and a pointer to the disk
one.  There are a lot of other subtleties in there with history and
things like that.

But the fact is, the disk-based one is lazy, right?  Obviously, you
are not going to pull the entire universe of storage into your process
if you do not care about it.  So effectively, you have a proxy for the
storage engine sitting there saying, "If you ask me for something I do
not have, I will go get it.  I will pull it into cache", and then
manage your working set in cache.  And the cache is hierarchical.  I
will talk about that, I think, in a second.

[Time 0:42:09]

```
slide title: Process

+ Assert/retract can't express transformation
+ Data function: (f db & args) -> tx-data
+ tx-data: assert|retract|(datafn args...)
+ Expand/splice until all assert/retracts
```

Well, how do we do process itself?  Well, one of the things is asserts
and retracts can not actually express everything, right?  I can not
increment with assert.  If it was 42 and I want to make it 43, I could
do the calculation somewhere, but I can not express the calculation by
saying 43.

So we have another notion of what constitutes part of the input to a
transaction.  It is called a data function.  It is actually a function
of the entire database inside the transaction, plus any arguments, and
what it outputs is another transaction segment.  So a transaction can
consist of assertions, retractions, and data function calls.  And data
function calls in turn will be passed the database, and can return
assertions, retractions, and data functions.  And we expand and splice
in the results until it is all asserts and retracts.

[Time 0:43:03]

```
slide title: Process Expansion

[ Image of a transaction expanding in two steps:

  + | + | - | foo | - | + | +

  foo expands to bar and baz

  + | + | - | bar | baz | - | + | +

  bar and baz each expand to assertions and retractions

  + | + | - | + | + | + | - | + | - | + | + | ... ]
```
![0:43:03 Process Expansion](DesignOfDatomic/process-expansion.jpg)

So it looks like this, right?  You can have a transaction that was
assert, assert, retract, a call to the data function foo, retract,
assert, assert.  And then foo could have expanded into calls to data
functions bar and baz.  And bar and baz could then in turn expand
eventually into assertions and retractions.

What does this look like?  Macro expansion.  That is right.  This is
the process version of macro expansion.

But it is really cool, because you end up with these primitives.  You
do end up with a primitive representation of process, on which you can
build something that allows you to do transformational updates.

[Time 0:43:44]

```
slide title: Transactor

+ Accepts transactions
  + Expands, applies, logs, broadcasts
+ Periodic indexing, in background
+ Indexing creates garbage
  + Storage GC
```

We talked about the transactor, right?  It has a couple of jobs.  It
accepts transactions.  Those transactions look like what I just showed
you.  It does the job of expanding them.  It will apply them to the
in-memory version of the database.  If nothing bad has happened, then
that is a successful transformation of the database, at which point in
time it will log it to storage, and broadcast it back out to the other
peers saying, "This happened."

What gets broadcast are the final assertions and retractions.  So the
peers do not have to do all the transformations again.  They just get
the answers sent to them.

And periodically, the same transactor will do indexing.  That is
something we could move to another machine, but right now the
transactors do it.  An interesting thing about this system, though,
again, you are seeing parallels, I would hope, constantly to the
memory version, is that indexing, right, is going to create at least a
new root, probably some new directory nodes, and definitely a whole
bunch of new data segments.

What about the old ones?  They are not getting updated, right?  So
where are they?  They are still sitting there.  They are now garbage.
So you now have garbage collection in storage.  It should not be
surprising you have analogous things happening in storage that you had
happening in memory.  And there is no problem with that.  So there is
garbage, and there is garbage GC, storage-based GC, that cleans it up
later.  When no one ever cares about that root anymore, it can go
away, or on a time basis.

[Time 0:45:08]

```
slide title: Declarative Programming

+ Embedded Datalog
+ Takes data sources and rule sets as args
+ Extended to work with scalars/collections
+ Expression clauses call your code
```

Declarative programming we do by embedding Datalog.  A couple of
things about doing Datalog well for this purpose, especially for
having a different basis.  It is typical of languages like Datalog and
Prolog that the database is kind of ambient.  Like you are just
writing these things, and it is as if the database is always there.
But that is essentially like global, which means you have no way to
talk about, "I want to issue this query on this data."

So we have to make sure that both the data sources for queries, and
the rule sets that are used in queries, are arguments to queries.
They are not ambient and not global, right?  When you ask a query of
SQL, do you get to say on what version of the data do you run?  No, it
is like, whatever is happening right then.  Your query runs right then
in the middle of the server, whatever is happening.  It is always now.
So if you want it to be other than now, it has to be an argument.  So
they are arguments.

We have extended Datalog so it can work with scalar values, and
collections in memory, and things like that.  And you can extend it
with your own code.

[Time 0:46:04]

```
slide title: Over Here

+ Peers directly access storage service
+ Have own query engine
+ Have live mem index and merging
+ Two-tier cache
  + Segments (on/off heap)
  + Datoms w/object values (on heap)
```

So now we do not have the "over there" problem.  Now we have "over
here", right?  We can directly access storage.  We have our own query
engine.  We have this live index, right?  When the transactor pushes
process back out to us, we update our own in-memory index.

So just like the transactor is accumulating an in-memory index, and
then eventually it merges it with the storage one, a peer is
accumulating the same in-memory index, and referencing the same stored
one, until the transactor says, "I have made a new stored one, and you
can drop what you have been accumulating in memory, and move over to
that as your stored one, and we start from scratch here."  Just build
up a window of stuff, merge it, then drop it, build up a new window of
stuff, merge it, and then drop it.  That is how it works.

Inside the peers, there is a two-tier cache, right?  Eventually, you
end up with a ton of datoms, and you can really overwhelm your Java
heap by having like a gazillion objects as your cache.  So we instead
have a two-tier cache, where stuff we have already pulled from
storage, we actually keep in the lowest tier of the cache as
compressed index segments, that look to the Java heap as if they were
just byte arrays.  And only in a higher level of the cache do we turn
them into thousands of objects.

So there is a level that is thousands of objects, or millions of
objects, and then a level which is compressed, indexed, not yet
expanded guys.  It is faster to just expand them than to go across the
network to recover them.  So you have these two tiers.  One is on
heap, and one is potentially off, but at least it is not high
pressure.

[Time 0:47:37]

```
slide title: Consistency and Scale

+ Process/writes go through transactor
  + traditional server scaling/availability
+ Immutability supports consistent reads
  + without transactions
  + scale reads turning knobs on storage
+ Query scales with peers
  + dynamic e.g. auto-scaling
```

So we are now starting to get the consistency and scale stuff we were
looking for.  The writes go through the transactor.  It has a
traditional model of scalability, right?  You can scale as big as one
machine can scale.  But that server is no longer burdened with any
query load or read load.  It is not indexing live on the same cores
that it is using to serve transactions.

And it has a traditional availability model.  You run hot standbys,
and they are easy to run because their reference data is not like a
live connection from the other server.  It is the storage.  So it is
very easy to transition from one to the other, and you do not have to
have these complicated shoot-the-other-guy-in-the-head relationships
between streaming servers.

The immutability is all we need to support consistent read.  So we get
consistent read, but we also get scalable consistent read, because we
can now use these highly scalable, redundant storage services, which
is really a great combination.  That is sort of what Datomic is about,
is getting this combination of features.  If you do not need
transactions, it may not be the right thing.  But if you do, it is an
interesting combination.

And query scales with peers, right?  Your computational load is now in
a peer.  If you want to run a long-running query, and you have your
own box, OK.  That computation is not interfering with other
computations.  So having a set of peers that just do analytics is not
really in anybody else's way, which is part of the objective.

[Time 0:49:04]

```
slide title: Flexibility

+ Attributes are only schema
  + name
  + cardinality
  + component
  + unique
  + ident
+ Multimaps
```

In terms of the flexibility side, what do we have for schema?  Well,
we boil it down.  We said all we are going to store are these little
facts, and in fact that is the end of the representational structure.
There are no other structural things.  There are datoms, that is what
we store.

So the only thing you do have to encode are your attributes, and it is
important that you do this, right?  There are systems that say, "Just
stick in whatever you want.  Just put any text, we will just take all
your text."  And they redundantly store all the text, they take all
your typos, they do not understand the types of things.  It is not
really that great as a database.  It is worth spending this much
effort to say, "You know what, the name attribute is a string, and the
time of day attribute is a date, and the other thing is a time."  And
so you have to tell us the name.  I did not even put type on here.
Name and type.

And then cardinality.  Cardinality is a really interesting problem,
right?  Think about your typical database.  How much different is it
to say, "Fred has a new email", and "Fred has a new friend"?  It is
different, right?  Why is it different?  I do not know.  I do not
think it is a good idea that it should be different.  I think it
should be the same.

So that is what we support.  You tell us what the cardinality is, and
if you tell us email is cardinality one, when you say, "Fred has a new
email", that is the email we are going to return when you ask.  If you
say, "Fred has a new friend", that friend will be included in the set
of friends we return when you ask.  And that is how I think it should
work.

Think about a relational database.  What happens with those two
things?  Well, email may go right in a record, but friend definitely
has to go in a different table, right?  Even in a document store, same
kind of problem, right?  Email is directly in the attribute.  A friend
is in what?  I do not know.  If it is JSON, it is in a list, right?
Which means that making that change to add a new friend means changing
that list.  That can become precarious.  And that is why things like
Redis have smarter primitives for that, because that is ugly if you do
not do that better.

[Time 0:50:58]

Another notion of an attribute is whether or not it is a component,
right?  Your arm, if it was in a separate entity, is a component of
you.  Your grandmother is not.  So both are entities, possibly,
depending on what you are doing.  But one is definitely part of you.
If you were to go away, your arm would go away, too.  And the other is
a relationship.  So we want to know that.

We deal with uniqueness.  We also have a way to talk about things by
name, which matters.  Effectively, it gives you multimaps.

[Time 0:51:26]

```
slide title: Time

+ DB values
  + Multi-db queries
+ asOf, since
+ with
+ Retracted past moves to separate index
```

So for time, we talked about this a bunch of times, but the database
ends up being a value.  You can issue queries across multiple
databases, a database from the past and a database from now.  But the
critical thing is you can take a database and say, "Given this
database, I would like to see this database as of two weeks ago."
Once you do that, you have another database value you can place into a
query, and get answers as of two weeks ago.  Similarly, you can do
since a point in time.

The other thing we can do is we can do "as if", right?  You can ask
for this database with this transaction applied, not going through the
transactor.  It is just a value transformation.  What would this
database look like if I issued this transaction on it?  It lets you do
what-if stuff without interacting with the rest of the universe, or
interfering with it, which is really a big deal.

And there is also an efficiency thing here in how we deal with time,
in that we move the past, any retracted past, into a separate index,
so it is not in your way.

[Time 0:52:18]

```
slide title: Perception and Reaction

+ You can tap into live index feed
+ Get a queue of tx events
+ tx-data, db-before, db-after
+ Feed to query to filter for interests
```

Finally, for perception and reaction, this is actually straightforward
now, right?  We saw there is already a live feed of process from the
transactor to the peers.  You can basically just tap into that in your
program and say, "I would like a queue of those process events", and
then you can take them.  What we pass, actually, is the process event,
the database before it, and the database afterwards.  And you can
issue any queries you want in order to trigger any activity you find
interesting.

[Time 0:52:46]

```
slide title: Summary

+ State/identity/time model + process
+ Dynamic merge essential
  + Can't do persistent data structures live
+ Immutability
  + Necessary for time
  + Just do it
```

So, to summarize, I think the state, time, identity model should be
familiar to this audience.  It really, I did not set out to make it
the same.  I wanted to make sure that I just answered these questions.
It ended up being the same, which I think is great.

But obviously, state, time, identity is not enough to solve the
database problem.  You need this process, and so that is really what
you add.  You add a reification of process, an ability to manipulate
it, an ability to get values of databases.

From a technical standpoint, that dynamic merge thing that BigTable
does, it is essential.  You can not store persistent data structures
on disk live.  You can try it.  I mean, you can technically do it.  It
will always perform terribly, and use up a ton of space.  So it is a
good idea that we copied.

The other thing is just, again, how many times did I say immutability
in this talk?  Immutability rocks.  One of the things that is very
interesting about it is you can not represent change without it.  You
can not correctly represent change without immutability.  It is a
profound idea.  It is not my idea.  I think it is just some essential
characteristic of the universe.  But it really needs to be recognized
in our architectures.

And so if I had any recommendation to you at all, it is just, if you
think about designing a system and you are not sure you can answer all
these questions in the forward direction, choose immutability.  You
could almost back into a little bit more than 50% of this design just
by having taken immutability as a constraint, and saying, "Oh my God,
now what am I going to do?  I am not allowed to change this.  I better
do this."  It will keep forcing you into good answers.

So if I had any sort of architectural guidance from this, it is: just
do it.  Choose immutability, and see where it takes you.

[Time 0:54:36]

```
slide title: Thanks for Listening!
```

So that is it.

[Audience applause]
