# Datomic

* **Speaker: Rich Hickey**
* **Conference: [JVM Language Summit 2012](http://openjdk.java.net/projects/mlvm/jvmlangsummit/) - July 2012**
* **Video: [https://www.youtube.com/watch?v=9TYfcyvSpEQ](https://www.youtube.com/watch?v=9TYfcyvSpEQ)**


[Time 0:00:00]

```
slide title: Datomic

[ Image of Datomic logo ]

Rich Hickey
```

[Time 0:00:02]

```
slide title: What is Datomic?

+ A new database
+ Bringing data power _into_ the application
+ A sound model of information, with time
+ Enabled by architectural and capacity advances
```

Datomic is a database for the JVM.  It is written in Clojure.  It is a
JVM app, and in particular, it is designed to be used by JVM
applications.

So there is really two fundamental ideas.  One is to bring more data
and declarative power into applications themselves, as opposed to sort
of the remote client server thing we are used to doing, akin to what
Cliff was just talking about.

The other is to bring a different model for information into database
architecture, in particular to include time.

And both these things have been enabled by the fact that computers
have changed an awful lot since we designed the databases that we tend
to use with them today.

I do not have enough time today to do a full rationalization or
overview of Datomic, because I am trying to do something somewhat
technical.  So I will have a little bit of an overview, but I am going
to focus on the data model a little bit, on how to implement a
database as a value, sort of a functional database, and finally,
Datalog, which is the language component of this application.

[Time 0:01:13]

```
slide title: Complexity

+ Out of the Tar Pit
  Moseley and Marks (2006)
+ Complexity caused by state and control
+ Close the loop - process

[ Image of six numbered figures showing how to braid four strands ]
```
![0:01:13 Complexity](Datomic/complexity.jpg)

So the fundamental thing we are trying to deal with in taking on
another database design is complexity.  And I do not know how many
people have read this paper, "Out of the Tar Pit".  Wow.  This is a
great paper.  I definitely recommend it.  It is not a paper talking
about something that was done, it is a paper talking about a problem.

And the problem that they were identifying was complexity in software.
And in particular, the way they characterized it was, you know,
statefulness is the big source of complexity.  And also control, which
is an interesting aspect.

And what they advocate as a solution to this, as a theoretical
solution to this, is more functional programming, more declarative
programming, and in their case, a relational model for data being
moved into the application.

And they had pretty concrete stuff to say about functional
programming.  They had semi-concrete stuff to say about declarative
programming.  In particular, they were talking about bringing
relational algebra into programs.

But the notion of this relational database, or this relational data
model, getting updated was magic.  It was like, you know, you have
seen the classic comic where there is all this arithmetic on the
blackboard, and then there is like, "and then a miracle occurs".  And
then a miracle occurs, and then magically your data has been updated
by the outside world.

So one of the points of Datomic is to close the loop on this, to
actually make a database that behaves in the way that that paper talks
about, and solves all the problems associated with that.  Because
databases are shared things, right?  They have to behave as values to
applications, but they are actually a piece of shared stuff.

[Time 0:02:59]

```
slide title: DB Complexity

+ Stateful, inextricably
+ Same query, different results
  + no basis
+ Over there
+ 'Update' poorly defined
  + Places
```

So there is a lot of complexity associated with databases.  They are
inherently stateful, and state is inherently complex.  So there is
nothing to avoid about that.  But there are a bunch of other
complexities we associate with databases that we have added because of
the way that we do them.

In particular, we talk to databases, we send queries over, and every
time you send the same query over, of course you get what?  The same
answer, right?  No, we do not.  We do not have any notion of a basis
to our queries.  Databases just do not have this kind of stuff.

The other problem we have with databases is that they are over there,
and there are very concrete problems with databases being over there
that have come up into the surface of programming against them.

Another problem with databases is that the whole notion of updating
things is poorly defined.  Relational algebra is beautiful because it
says, start with this immutable thing, and then all this algebra works
against it.  But update is not properly part of relational algebra,
except as a global, "the whole world magically is different".  And,
you know, how do you make that happen?

[Time 0:04:02]

```
slide title: Basis

+ Calculation and decision making:
  may involve multiple components
  may visit a component more than once
+ Broken by simultaneous change
```

So I will talk often today about basis, and I just want to talk a
little bit about what I mean.  In particular, what I mean is that when
we make decisions, right, we have some basis for making them.  We have
something we consider to be stable that we are going to go and look
at, right, with our mind or with our decision-making apparatus.

And it may involve multiple looks, right?  We may look at different
parts and compare different parts.  And we may visit even the same
part more than once.  I looked at this, then I looked at that, and I
thought about this, and I am like, "Ooh, I found out this new thing.
Is that the same as what I looked at before?"

As soon as we try to make that decision-making process cross time, we
get into a ton of trouble, right?  Because we do not have a basis.

The other problem with basis is that if we have simultaneous actors
changing the underlying structure underneath what we are trying to
understand, what we are trying to think about, it does not work,
right?  If you try to think about something and you say, "I had this
list of things, and I wonder if I can get them all for less than
whatever", and blah, blah, blah, "and oh, I can only fit so many
things in my truck.  Let me go look at the list of things."  And if
when you went back to the list of things, it was a different list of
things, you would have this infinite, circular, pointless
decision-making process, right?  There is no basis for it.

The ingredients for your decisions change as you are trying to cook an
answer, and you can not think.

[Time 0:05:29]

```
slide title: Update

+ What does update mean?
+ Does the new replace the old?
+ Granularity? new ___ replace the old ___
+ Visibility?
```

Another problem we have with databases is just the whole notion of what
update means is poorly defined.  One of the characteristic things I
think is true of most databases is that update means new stuff
replaces the old stuff.  And I am going to label that "place-oriented
programming", and databases that work that way as "place-oriented
databases".

There is a reason why databases work this way, right?  There is a
reason why our programming languages work this way, right?  Because our
first computers were really small, right?  They had tiny bits of
memory, really small disks, and it cost a fortune.  So we had to reuse
the memory, we had to reuse the disk.

You know, Cliff just said, disks are cheap, disks are plentiful.
Should we maintain the same approach to using them that we did when
they were small and really expensive?  I do not think so.

The other problem with updates is, what is the granularity of an
update?  What constitutes a unit of change?  Is it a record?  Is it a
document?  Is it a fact?  Is it a cell?  Is it a key?  Is it a value
under a key?

And finally, the visibility thing, again, part of Cliff's talk.  How
do you talk about the visibility of change?  What can people's
expectations be about what they see?  These are all things that are
very difficult.

[Time 0:06:41]

```
slide title: Manifestations

+ Wrong programs
+ Scaling problems
+ Round-trip fears
+ Fear of overloading server
+ Coupling, e.g. questions with reporting
```

There are plenty of manifestations of how our decisions about these
things affect our programs.  In particular, they make our programs
incorrect.  I mean, how many people have ever dealt with a program
where some programmer did not understand "read committed" and the
implications of that, or the fact that multiple reads in separate
transactions in the same script did not actually have the same basis?
Everybody, right?  It is a mess.  It is a complete mess.

The other problem we have is scaling, right?  As soon as you say
update in place, replace something, you now have this locus of change
that is forcing everybody to go there.  And there is two sides to it.
One is actually enacting change.  We actually do not do as much of
that as you might think.  But the other is trying to see consistency,
where putting everything in one place means having to coordinate
access to it.

And so that leads us to a bunch of fear, right?  Everybody is afraid
of talking to the database, talking to the database twice to make a
decision.  So you pile on a ton of logical activity in order to send
it to the database, so that maybe you have a chance of that activity
having a consistent basis.

And the problem is it makes for programs that are not modular, right?
A modular program would have one piece of logic that says, "these are
the good customers who want to be listed on our good customer page".
And a separate piece of program should say, "the good customers, we
should show their faces and their last date" and whatever.  In other
words, the display portion and the decision-making portion should be
different, but they are not, right?

What do we do?  We say, "Well, I have got to go to the database once.
I am going to glom together those two pieces of logic, because while I
am getting the good customers, I also have to get their names and
their email addresses and their image URLs."  So we are coupling
decision-making with reporting, because we are afraid of making round
trips, because we have no basis for doing that.

[Time 0:08:27]

```
slide title: The Choices

+ Coordination
  + how much, and where?
  + process requires it
  + perception shouldn't
+ Immutability
  + sine qua non
```

So I think that fundamentally this comes down to a coordination
problem, right?  We have to decide how much coordination do we want to
have, where do we want to do it, and when must we have it, and when do
we not require it, and can we get rid of it, right?

Right now, we tend to have a ton of coordination, right?  Your
traditional relational database has a ton of coordination, and is very
consistent while you are there.  And we have the new breed of
key-value stores, which are eventually consistent, as if that really
meant something that was useful for a decision-making process, because
it does not.

But if we disentangle that stuff, we can see that process, that
effecting change, right, that is saying, "I want something to move
from some value to another", requires coordination.  Requires some
sort of coordination to make sure we are not on top of each other,
trying to park two cars in the same parking spot.  But perception
should not require coordination, but in fact does in a lot of the
designs we have seen so far.

And it ends up, as we keep finding out over and over, and, you know,
we just had yet another talk about a completely new system, you know,
what did Cliff say?  Write once, read only.  Immutability is the
critical thing to bring about new designs, and it really does yield
new designs.

[Time 0:09:56]

```
slide title: Coming to Terms

Value

  + An _immutable_ magnitude, quantity, number... or immutable
    composite thereof

Identity

  + A putative entity we associate with a series of causally related
    values (states) over time

State

  + Value of an identity at a moment in time

Time

  + Relative before/after ordering of causal values
```

So I do not know how many people were here three years ago or whatever,
and saw me give, saw this slide and others like it.  Okay, not too
many.

So I am going to be using terms, potentially, not much in this talk,
that I just want to be really clear about.  In particular, I want to
be clear about the notion of a value.  A value is something that could
constitute a basis for a decision-making process, right?  A value
never changes, right?  And we understand values in the small as like,
42 being a value.  And we also understand more composite things now,
as, you know, strings are values, suddenly.  And even slightly bigger
things, you know, if you use Joda-Time, then dates become values.

You can scale it all the way up.  Composite collections can be values.
And it is the premise of Datomic in this talk to show you that an
entire database can become a value to your program, can be as useful
and as reliable as a basis for decision making as an immutable string
is right now.

So if we are going to say values are immutable, then we are going to
have things like, you know, Sally, and we are going to have a database
that is going to have facts about Sally.  Sally is an identity, right?
Sally is something that we would traditionally think changed over
time, but did not necessarily change in place, right?

When Sally's email address changed, there was not a place in the
universe where Sally's email address lived, and we went and we erased
it, and we put Sally's new email address there.  Similarly, in your
memory of Sally's email address, you know her old email address and
her new email address.  There are not places for facts.

But we do gather up a set of facts about a thing, and label the thing.
The label is not the identity, but the thing is the identity.  The
thing that circles around a set of attributes that you collect over
time is an identity, and it is a conceptual thing.

And state, we will say, is the value of an identity at a point in
time.  And time is just relative.

[Time 0:11:53]

```
slide title: Epochal Time Model

                 F                 F                 F  <-- Process events
                ^ \               ^ \               ^ \     (pure functions)
               /   v             /   v             /   v
  ..............................................................
  :        v1  ==>  v2         ==>        v3     ==>     v4    :
  ..............................................................
     ^               :                  :  :  :           ^
     |               :                  :  :  :           |
  Identity           v                  v  v  v         States
  (succession of   Observers/perception/memory          (immutable values)
  states)
```
![0:11:53 Epochal Time Model](Datomic/epochal-time-model.jpg)

So this is a fancy word for that model, right?  Where we want to say
entities change over time by taking on new values, right?  So there is
an identity that is associated with a set of values that is different
over time.  The values themselves do not change, right?

Process is applying functions to one value and getting another value,
not changing things in place.

And in this model, observation is a matter of observing values.  So it
is not impeded by the processing part, and it does not require
coordination.

So I showed this slide a couple years ago as a way to break out of
some of the limitations of the object-oriented programming model.

[Time 0:12:42]

```
slide title: Implementing Values

+ Persistent data structures
+ Trees
+ Structural sharing
```

And we know how to do this.  We know how to do this in memory, with
persistent data structures and trees and structural sharing.

[Time 0:12:50]

```
slide title: Structural Sharing

[ Image of two trees, with roots labeled "Past" and "Next".  "Next"
  has new nodes only on the path from its root to one new leaf.
  Everything else it points to is shared with the tree of "Past". ]
```
![0:12:50 Structural Sharing](Datomic/structural-sharing.jpg)

How many people are familiar with structural sharing for a way of
making immutable data structures?  Right.  So it just scales up from
linked lists to trees.  And once you have trees, you can pretty much
implement anything else.  Sets and maps and everything else can be
implemented this way.

But the fundamental idea here is that everything is immutable, and
when you want something new, you know, a new composite thing, you are
going to share as much structure with the old one as required.  Then
generally you are going to copy a path to the root to get the next
value.

This is what we do in memory, and it is important that you understand
it, because I am going to talk about how we can not do this on disk.

[Time 0:13:25]

```
slide title: Place Model

                F           F           F  <------ Transactions
                 \          |          /
                  v         v         v
           .......................................
           :         The Database Place          :
           .......................................
              ^          :     :  :  :
              |          :     :  :  :
        DB Connection    v     v  v  v

                            Queries
```
![0:13:25 Place Model](Datomic/place-model.jpg)

So just like back then I showed you object-oriented programming as a
violation of that epochal time model, a database slots right in here.
It has exactly, precisely the same problems, the traditional
update-in-place database, right?

We program against connections.  That is sort of the living
interaction point with the database.  There is this thing over there.
You want to interact with it.  You have a connection to it.  And you
are going to do what?  You are going to either send transaction
requests over there, in which case your transaction is a function of
what?  It is a function of the connection, really.  You are going to
hit some random state of the current value of the database when the
transaction arrives, and do some job.

But what it encounters there is up to you, right?  It depends on how
your transaction was written.  Was it written in one piece?  And
again, a relational database will do a much better job of providing a
consistent view when it arrives over there than sending off queries
to, for instance, multiple documents in a document, a key-value store,
where basically you have got no basis at all.

Queries similarly go to this black box.  They go to the place.  It is
like an oracle.  And it tells you the answer.

And again, a relational database does a decent job, if you understand
the serialization models and how to use them, of providing some
integrity to the single question you ask, at the point in time it is
asked.  But a lot of other models do not.

[Time 0:15:06]

But fundamentally, I think we are suffering from the fact that if you
went back, right, and tried to ask that question again, you would have
no possible way to make a reproducible decision.  You would have no
way to communicate a basis for a decision.  "I just looked at the
database and I think something is screwy.  Could you go look?"  What
is going to happen?  Who can go and look at what you saw?  No one,
right?  There is nothing there.

So we should recognize this is the same problems that object
orientation has.  It conflates identity and value together, right?
The database is a place.  Records are places.  Documents are places.
We modify.

And it collapses time, right?  You do not know anything except now.
You do not know what happened before.  And this is really inadequate.
We know it is inadequate, right?

How many people use file system for your source code control?
Directory.  You just put your stuff in a directory.  Wow.  So most of
you do not.  For good reasons, right?  And the thing you put your
stuff in, does it just wipe out the old values of your source code
with the new values?  No.  Does it have timestamps on things?  Of
course, right?  You keep everything.

We are keeping everything now.  All over the place we are seeing we
are keeping everything.  But we are still using databases that only
remember the last thing they were told.  Imagine if you tried to make
decisions knowing only the present value of everything, but no
historical values.  How good a decision maker would you be?  You would
be terrible.

So this time collapsing is something that we can avoid, because we
have a lot of disk space now.  We do not need to do this anymore.

[Time 0:16:51]

```
slide title: Epochal Time Model

                 F                 F                 F  <-- Transactions
                ^ \               ^ \               ^ \
               /   v             /   v             /   v
  ..............................................................
  :        v1  ==>  v2         ==>        v3     ==>     v4    :
  ..............................................................
     ^               :                  :  :  :           ^
     |               :                  :  :  :           |
  DB Connection      v                  v  v  v        DB Values

                              Queries
```
![0:16:51 Epochal Time Model](Datomic/epochal-time-model-2.jpg)

So we can plug in the same model, right?  We can change what we do in
memory and programming using this model.  The idea behind Datomic is we
can do the same thing with a database.

And what is different here are two things.  One, we have introduced
something we did not have before.  We had a connection before, we had
queries, we had transactions, but now we have database values.
Somehow we are going to try to make a system that can give you the
database as a value, and you can program against it.

The other thing we are going to see here is the lines now, they do not
stop at the identity, right?  You are not asking queries of the
connection, right?  Your queries are going to hit database values.
You are going to be able to query a concrete value.

The other thing is your transactions are going to be functions of
database values to values.  They are no longer functions of
connections.

[Time 0:17:43]

```
slide title: Database State

[ Background image of tree rings ]

+ The database as an expanding value
  + An accretion of facts
  + The past doesn't change - immutable
+ Process requires new space
+ Fundamental move away from places
```

So how do we do this?  The first thing is, what does it mean for an
entire database to be a value?  Because we know databases change,
right?  There is new stuff.  And the first thing to understand is that
new stuff is new stuff.  It is not modifications of old stuff.

If you consider a database to be a value that only expands, it does
not change in place, it only expands, then that actually satisfies
many of the requirements of a value.  One of the particular
requirements of a value is, if I look at it again, it is the same.

And if you imagine, I do not know if you can see too well, if you
think about the rings of a tree, right?  If you looked at a tree when
it was this big, and, you know, it grew later, if you went back and
looked at the inner part, it would be the same forever and ever and
ever.  In other words, if you think about an accretion, you can think
about a subset as being permanently immutable.

And that is the way to think about a database.  Now you can get
change.  It is accretion.  It is not update in place.  And you can
look at the past at any point in time, forever and ever and ever, and
keep going back to it.  You will never see something different.

So we accrete facts.  The past does not change.  The fundamental
problem here is, obviously, new facts need new space.  That is okay.
Your average business, if it has this much data this year, is going to
have how much percent more next year?  Not a tremendous amount, unless
they start doing something completely different than they did this
year.

[Time 0:19:11]

Yes?

[Audience member: At a physical, or at some level, yes, I can see this
accretion, but at the same time, logically, things do change, in the
sense of my address changes.]

No, absolutely not.  They do not.  Because --

[Audience member: Or an error, like collecting a data value.  So the
point is that there is a different sense of what you mean by ...]

So we want to be more clear about what changes.  So the key word here
is "fact".  And I am going to talk about facts in two minutes, and if
that does not satisfy, we can talk later about it.  But no, I would
say facts do not change.  That is the nature of a fact.

[Audience member: What if they were not facts?  What if they were
just ...]

Well, so that is this -- no, so this is what this model is.  This
model is, we are going to model a database as a value that is an
accretion of facts.  There are other possible models.

But fundamentally, the idea is we move away from places, right?  We do
not change someone's email by going to the email slot in a record, or
in a document, and erasing it and writing something new in the place.

[Time 0:20:12]

```
slide title: Accretion

+ Root per transaction doesn't work
  + Crossing processes and time
  + Can't convey/find/maintain roots
  + Can't do global GC
+ Instead, latest values include past as well
  + The past is sub-range
+ Important for information model
```

So how do we do accretion?  This is one of the tricky parts of this
problem, right?  The model I just showed before, the one we use in
memory, which is the succession of roots, right, every new value of
the database has a new root, is something that is unsustainable.  It
is untenable on disk, although there are databases that try to do
that.  Because you can not afford to rewrite the path from the root to
a node every tiny change.

The other problem with a root per change is that, unlike in process
where, you know, if you lose track of a root, it gets garbage
collected, you do not care.  No part of your program could ever
possibly have a path to finding it.  In a database, you will want a
path to finding some older thing, which means you would have to
maintain all these roots, which we can not do.  We can not maintain
and convey roots.  You also can not do the global GC.

So we are going to have to do something different, something like that
persistent data structure thing, but different in that we do not try
to maintain a gazillion roots, or a root per change.

So the first thing we are going to do is make sure that the very
latest value includes all the past, right?  Any value of the database
includes all prior values of the database.  You do not have
independent snapshots that you are trying to keep track of.  The
latest version of the database is the whole database, including all
time you care to keep.

Now, forgetting is a different operation than updating in place.  You
can forget stuff if you want.  That is a separate problem.

So the past is a sub-range of the present.  And we will see that is
important for the information model.

[Time 0:21:50]

```
slide title: Facts

+ Remove structure
  + a la RDF
+ Atomic
  + Datom
  + Entity/Attribute/Value/Transaction
+ Must include time
```

So let us talk a little bit about facts.  It ends up this slide does
not say as much as I would like to say about facts.  So here is the
facts about facts, right?  The word "fact" comes from the Latin
"factum".  It means something that happened.  Happened.  It is
actually derived from the past participle.  It really, really is quite
critically important.

A fact has time on it.  There is no such thing as a fact without time.
It is just something said in the air, right?  If I say, "Bill Clinton
is president", right, that is not an eternal fact.  He became
president at a certain point in time.  He stopped being president at
another point in time.  Those two things are facts.  They have time
and everything else.  If I leave time out, I am not dealing with
facts.

As soon as you are dealing with facts, you realize you do not change
facts, right?  The fact that Bill Clinton became president on a
particular date is not changed by the fact that he stopped being
president on a particular date.  It is another fact that was added to
the set of facts in the universe.

You can go look at the universe at any point in time and say, what was
true as of, you know, whenever Bill Clinton was president?  Well, he
was president.  Was he president in 1960?  No.  Is he president now?
No.  There is not a president slot in the universe we keep updating
with new presidents.  So that is how you think about it.  Facts have
time associated with them.

[Time 0:23:10]

And we want to use facts for a couple of reasons.  One is they allow
us to remove structure.  I am not going to talk a lot about those
kinds of problems which are solved by this, but structure ends up
being a challenge, right?  I talked about granularity earlier.  What
is the granularity of change?  If you had a whole record or an entire
document, and you just kept a last updated date on the document, well,
how do you know what was updated on the last updated date?  You do not
know.  You have associated the time with this giant aggregate.

And it ends up that the giant aggregates do not exist.  The giant
aggregates are derived.  All the information a business maintains
about a supplier, or a product, or a person's interaction with the
website, is an aggregation of facts.  There is not a bag for each of
those things.

So talking about facts allows you to remove structure, which makes it
easier to get other parts right, like accretion, and where do you put
the time.

The other thing is that it allows us to get a universal schema, right,
which is the datom, we call it the datom, which is this entity,
attribute, value, and transaction, which is a path to time.  But the
other cool thing about reifying a transaction is you can keep other
things on the transaction, like who said it, or was it approved.  But
the critical thing is, the facts have to include time.

[Time 0:24:31]

```
slide title: Process

+ Reified
+ Primitive representation of novelty
  + Assertions and retractions of facts
  + Minimal
+ Other transformations expand into those
```

The other thing you want to do in trying to solve this problem, right,
this is the round-trip problem of: I have a program, I would like it
to be mostly functional, I would like to have a clear basis for
decision making, I would like the database to be a value, right, is
that, what is going to be what you call change, right?  Is it a
request?  I mean, if you have interacted with a database over time,
where are your interactions?  Can you touch them?  Can you see them?
Can you get a stream of them?  Are you going to send the SQL strings
around?  "These are the SQL strings I sent to the database."  If you
look at a database, can you tell what happened to it?  How it got to
be what it is, right?

Can we reify process?  And I think it is quite important to do that.
And we have already seen, this is not new, nothing I am talking about
is new stuff, right?  We have seen this, right?  There is event stream
processing, and CQRS, and a bunch of techniques people use to try to
keep track of what happened.

So we want to reify process.  We want to try to find some
representation of it, that is, what is new.  There was, you know, the
database we had, then stuff happened in the universe we decided was
important to our business, and we wanted to record it.  What is that,
that thing, the difference between what was and now, is what I will
call process, that you want to reify and have be something you can
touch.

It ends up that you can construct a minimal representation of process
as just a set of assertions and retractions.  That is the minimal set.
It ends up it is insufficiently expressive, but it is minimal for
conveyance.  And I will talk about how you make it more expressive
with transformations in a minute.

[Time 0:26:09]

```
slide title: Implementation
```

So how do we do this?

[Time 0:26:11]

```
slide title: Deconstruction

     +-- Server ----------------------------------+
     |                                            |
     |      Indexing <---- Transactions           |
     |            \         /                     |
     |             v       v                      |
     |   Query <---- I/O <-----> Disk             |
     |                                            |
     +--------------------------------------------+

+ Process                      + Perception/Reaction
  + Transactions                 + Query
  + Indexing?                    + Indexing?
  + O                            + I
```
![0:26:11 Deconstruction](Datomic/deconstruction.jpg)

And the first thing to do is look at what we have, okay?  So there is
two aspects, more than two aspects, but there is two aspects to
Datomic.  One is sort of the architectural deconstruction of things,
and the other is the data model and the functional model and Datalog.

From the architectural side, I think what you want to do always is
look at what you have, and see if you can take it apart, and build
what you have out of simpler parts.

And so when I look at a traditional database server, you have
transactions coming in, you have an I/O subsystem there.  It is
usually in charge of a disk.  It is also handling queries, and it has
to maintain indexing.

But there is one way to split this apart, and it is important for that
coordination thing I talked about before, is process versus
perception.  When you look at it from that perspective, you see the
transactions are plainly in the process category.  Indexing is a
question mark about when that happens.  And process is the output,
right?  Process is how you put stuff into storage, right?

Perception is the other side.  Perception is: can I see stuff, can I
make decisions?  Certainly query goes on the perception side.  And it
is the read, right?  It is how you bring stuff into this
decision-making process.

So we want to pull these pieces apart.

[Time 0:27:21]

```
slide title: State

+ Must be organized to support query
+ Sorted set of facts
+ Maintaining sort live in storage - bad
  + BigTable - mem + storage merge
  + occasional merge into storage
  + persistent trees
```

We can talk now a little bit about how to solve that problem of how do
we represent that accretion.  The critical thing, I think, for
databases, if you want something more than key-value stores, which
really do not give you a lot of leverage, and closer to relational
databases, which give you a ton of leverage, right?  That relational
database gets the name "database" for a good reason.  It provides way
more leverage than a file system, way more leverage than a key-value
store, right?  And it gets that leverage from organizing the
information, right?

There are jobs, there are kinds of data, it is just piles of
undifferentiated stuff, and we are going to have to use MapReduce to
deal with it.  But a lot of business data is not like that.  And the
way we get leverage over the data is to organize it, and we organize
it by sorting it, right?  It is that simple.

So what we want to do is we want to have a representation for the
state of a database of facts, that means a sorted set of facts, but we
can not do live indexing.

And BigTable -- I keep banging something, sorry.  BigTable, Google's
BigTable, is a good example of one way to solve this problem.  How
many people know how BigTable works?  Some.

So the idea behind BigTable is that you have a server.  It is in
charge of a set of data.  In general, it has a model that is based
upon this.  On disk, there is this giant, big, flat file, sorted.  And
then novelty comes in, and the same server accumulates novelty in
memory, and it keeps it sorted in memory.  It will also log it to
disk, but the logged version to disk has no leverage, right?  It is
just as stuff came in.

When you ask a question of a BigTable server, it goes and does a live
merge join between what is accumulating in memory and what has already
been sorted on disk.  And then it gives you the answer back, which
looks like one sorted result.

And then periodically, it goes and incurs the cost of merging what it
accumulated in memory into a new, different file on disk.  It does not
update in place.  All the files are immutable.  A new one on disk that
is sorted, that includes the data in memory.  And then what can it do
with the memory?  Can reuse it, right?  Now it is committed.  It is
not not durable in the meantime, right?  It has been logging what came
in.  So at any point in time it could restart, load the log back up
into memory, and continue to merge.  But you periodically merge, and
that amortizes the cost of the sort and of the merge, because you
batch the job.

So we want to do the same thing.  And effectively what we are going to
do is exactly what you saw before, which is the persistent trees,
right?  Except you are going to make a new persistent tree only every
now and then, instead of every change.  And you are going to keep
those trees in storage.

[Time 0:30:19]

```
slide title: Transactions and Indexing

                         Transactions
                         /          \
                Novelty /            \ Log Data Segments
                       v              v
               Live Index           Storage
                       \              ^
                        \            / Index Data Segments
                         v          v
                         Index Merging
```

So it looks like this.  Transactions come in, the data gets logged
somewhere.  Again, there is no leverage to the log.  It is just to
make your system durable, and something to recover from.  But the
novelty gets accumulated in memory, in an index that is sorted.  And
then periodically an index merge job will come that will take what is
in memory, and take what has already been organized on disk, and make
a new tree on disk.  And then that is the new basis, and you can drop
your live index.

[Time 0:30:52]

```
slide title: Perception

                          (query)
                         ^       ^
                Novelty /         \ Index Data Segments
                       /           \
               Live Index         Storage
```

In the meantime, parts of your program are going to be trying to make
decisions.  In order to make a decision, you need access to storage
and access to the live index.  You are going to do a live merge join,
just like BigTable did, and be able to answer questions with leverage.

The cool thing about this is, how much coordination is required for
this?  When I am trying to read these two things, who do I need to get
to help me and participate?  Do I need to stop people writing?  Stop
transactions from happening?  No.  Not at all.  This is completely
free of coordination.  The way perception really is in real life.

But it does beg the question as to how does the live index get
updated.

[Time 0:31:38]

```
slide title: Datomic Architecture

  +-- App Process ---------------------------------------+
  |                                                      |
  |             +-- Peer Lib --------------------------+ |
  |   App <-----|---------------- Query                | |
  |      \      |                ^     ^               | |
  |       \     |               /       \              | |
  |        `----|-> Comm   Live Index   Cache          | |
  |             +----|---------^----------^------------+ |
  +------------------|---------|----------|--------------+
                     |         |          |
                     |         |          | Data Segments
                     v         |          |
  +-- Transactor ----------------+    +-- Storage Service --+
  |  Indexing       Transactions | -> |                     |
  |      \                       |    |   Segment storage   |
  |       `----------------------|--> |                     |
  +------------------------------+    +---------------------+
                          Data Segments
```
![0:31:38 Datomic Architecture](Datomic/datomic-architecture.jpg)

So this is a simplified view of the architecture of Datomic, where we
have taken apart the database and put it into pieces.

The core of it is actually up at the application level, and you can
consider this to be like an application server.  What we are trying to
do is empower those servers to have decision-making capability
locally.  So every application server includes a library that includes
a query engine.

We take storage out of the database and we put it somewhere else.
Storage is considered commoditized by Datomic.  So any kind of thing
can stand in as the storage service.  We can use DynamoDB.  We can use
any relational database.  We can use Infinispan, or whatever you want.
Any key-value store with certain capabilities is good enough to be our
storage, because storage is treated as file system is by a regular
database.  We just store blocks of indexes in it.

So a peer application has a query engine.  It has local caching.  It
also has a live index we just talked about, which has to get updated,
I will talk about that in a second.  And it has access to this
storage, whatever the storage is.  So it is completely independently
capable of making decisions and answering queries.  And it is also
horizontally scalable, right?  You want more query power?  Just add
more application servers, right?  And of course you can readily find
storage services that have arbitrary scalability.

So the read side of the system is completely arbitrarily scalable, and
the query side is arbitrarily scalable.  And those are real queries,
that have sorted data that can, you know, give you algebraic kind of
query capability.

[Time 0:33:25]

Then on the lower left, we see the final component, which is
transaction coordination.  So we took query and moved that out.  We
took storage and we moved that out.  And we are left with a server
that has a traditional availability and scalability model to an
ordinary database, right?

So what we are doing is we are making two independent decisions,
because we separated process and perception.  We can make a highly
available, highly redundant decision about reads, and make a more
traditional, availability done via, you know, hot standby decision for
writes.

But the notable thing is that that write server has nothing else to
do.  It does not process any queries.  It is not getting any query
load.  It is only getting write load.

In this diagram, indexing is done on the same box, because for a lot
of people, that box has got plenty of time to do that, but you could
move that onto a different box.

So that is the general model, and we can dig in a little bit.  The
memory index is precisely what I showed you before.  It is a
traditional, persistent, sorted set.  It is a tree.  It has large
internal nodes.  It can store any Java data, has pluggable
comparators.  There are two sorts that are always maintained.  One is
primary by entity, and the other is primary by attribute, which means
it has both the characteristics of a document store and a column
store, via those two things.  And then optionally, you can get
attribute value indexing.  And automatically, if you are building
reference to reference relationships, you will get value to attribute
mapping.  So that is what happens in memory.

[Time 0:35:06]

Oh wait, I forgot one critical thing.  The other thing the transactor
does, this line here -- does this thing work?  I am probably blinding
Brian over there.  Oh, there it is, okay.  The other thing the
transactor does is it receives transactions, it logs them to storage,
and it also reflects them back to peers.  So all the peers are
maintaining the same live index.  And all the peers will drop their
live index every time an indexing job runs.

[Time 0:35:32]

```
slide title: Memory Index

+ Persistent sorted set
+ Large internal nodes
+ Pluggable comparators
+ 2 sorts always maintained
  + EAVT, AEVT
+ plus AVET, VAET
```

So that is the memory index.

[Time 0:35:34]

```
slide title: Storage

+ Log of tx asserts/retracts (in tree)
+ Various covering indexes (trees)
+ Storage requirements
  + Data segment values (K->V)
  + atoms (consistent read)
  + pods (conditional put)
```

There are two things kept in storage.  One is a log, right?  So
everything, it is a durable system, everything that comes in gets
logged.  Again, that log is a low leverage thing.  It is just as it
arrived.  So there is not a lot of leverage in the log, but it is
there for durability purposes.

And then there are a bunch of indexes, and these indexes are fully
covering indexes.  In other words, they contain all of the data of
datoms.  They are not pointers into other things, right?  So they are
fully covering indexes.  They have all four fields of a datom in every
index.  And that is what is kept in storage.

So, as I said before, the Datomic system treats storage the same way a
database treats a file system.  So the storage does not have
individual facts stored in it.  It has big chunks of segments of a
tree, of an index tree.  And we store them in key-value manner in any
of those data storages.

So all we require is key-value store.  We require two other
capabilities of a key-value store.  One is consistent read.
Occasionally, we need consistent read.  And finally, we need
conditional put for the log, which is probably the highest difficulty
constraint on the storage system.  Obviously, any SQL database can
satisfy these requirements, and so we run on top of any SQL database.
But DynamoDB also satisfies these requirements, which is an example of
a cloud database that is fully distributed, and redundant, and SSD
backed, and everything else.

[Time 0:37:01]

```
slide title: What's in a DB Value?

  db atom  <-- Identity
  +--------------+
  | db value     |  <-- Value
  | live         | ---> Memory index (live window)
  | index        | ---> Storage-backed index
  | history      |
  | nextT        |
  | asOfT        |
  | sinceT       |
  | Lucene index | ---> Hierarchical Cache
  | live Lucene  |
  +--------------+

  Storage-backed index

            Roots
    EAVT  -> [ ] ---\
    AEVT  -> [ ] ----+--> Hierarchical Cache <--- Storage
    VeAET -> [ ] ---/
    t
```
![0:37:01 What's in a DB Value?](Datomic/whats-in-a-db-value.jpg)

In memory, a database looks like this.  And I do not really want to
dig into this too much, right?  You can see, though, there is the
memory, and then a path to the subsystem that is backed by storage.
It is another tree with a bunch of local cache.  And then finally, a
lazy load from storage.

So if you get a local cache failure, you will try storage.  And
actually, we allow memcached to sit in between there, and
automatically manage that.  So it is what I would call "caching under"
instead of "caching over", which we typically do with databases.  So
you can pervasively cache the stuff, because it is all immutable.

And the final part of the memory model is, there is some structure
which is going to be updated every time you get a new set of process
coming across.  But that just sits inside a Clojure atom in this case.
But you can think of that whole thing as CAS.  CAS is fast enough to
do all the changes that happen to a database.  You do not need
anything fancier than that.  So there is actually one mutable thing in
this whole thing on the client side.  One.  It is all you need.  The
rest of this is all immutable.

So that implements the model I showed before.

[Time 0:38:11]

```
slide title: Index Storage

  +----+------+------+-------+------+--------+
  | T  | EAVT | AEVT | VeAET | AVET | Lucene |
  +----+------+------+-------+------+--------+
  | 42 |  |   |      |       |      |        |
  +----+--|---+------+-------+------+--------+
          v
      Index Root
      of key->dir       [ | | | | | | ]
                          /         \
                         v           v
  dirs          [ | | | | | ]    [ | | | | | ]
                  /   |   \        /   |   \
                 v    v    v      v    v    v
  segs    Sorted    [  ]  [  ]  [  ]  [  ]  [  ]
          Datoms
            :                     :
            v                     v
                 Storage Service
```
![0:38:11 Index Storage](Datomic/index-storage.jpg)

In storage, it is what you expect, right?  It is another tree.  It is
actually a set of trees, one for each sort.  And then there is just
high branching factor, large.  It is like a B-tree, except you are not
saving space, and you are not, you know, changing stuff in place.  But
at the bottom, at the leaf level, are just blocks of sorted datoms.
That is the way the index works in storage.

[Time 0:38:38]

```
slide title: Process

+ Assert/retract can't express transformation
+ Transaction function:
  f(db, args...) -> tx-data
+ tx-data: assert|retract|tx-fn(args...)
+ Expand/splice until all assert/retracts
```

As I said before, process is represented by assertions and
retractions, but they are insufficient.  Obviously, you can not
increment somebody's salary by asserting a new salary, right?  That is
racy.  You really want to be able to say, "this change I want to make
is a function of the current value".

And so we have something called transaction functions, which you can
send across to the transactor and get run inside the transaction on
the value of the database.  They actually get passed the database as a
value, as an argument, not a connection.  The database as a value, the
picture I just showed, is passed as an argument to your transaction.
You can go look up whatever you want.  You know it is completely
stable, and you can think about it as long as you want, and figure out
what you want to do.

And then the process happens through a technique we call expansion.
So a database function takes the database, and maybe some arguments,
and it returns more transaction data.  So transaction data is
assertions, retractions, and calls to database functions.  Every call
to a database function is going to be called, and it is going to yield
assertions, retractions, and maybe more calls to database functions,
until there are no more calls to database functions.  And then we have
assertions and retractions, and that represents the factual change we
are trying to encode by the transaction.

[Time 0:40:01]

```
slide title: Process Expansion

        | + | + | - |   foo   | - | + | + |
                       /   \
                      v     v
     | + | + | - |  bar  |  baz  | - | + | + |
                   /  |     |  \
                  v   v     v   v
  | + | + | - | + | + | + | - | + | - | + | + | ...
```

So we keep splicing until it bottoms out, and that looks like this.
So foo might turn into calls to two other database functions, which
might turn into sets of assertions and retractions.  By the time we
get to the bottom here, that is what is going to end up in the
database, those assertions and retractions.  And that is what is going
to get reflected out to the peers.

[Time 0:40:19]

```
slide title: Transactor

+ Accepts transactions
  + Expands, applies, logs, broadcasts
+ Periodic indexing, in background
+ Indexing creates garbage
  + Storage GC
```

So we have a couple of named pieces to this.  The transactor, as I
said, it accepts transactions.  It does that expansion process.  It
applies the change to the database value.  It logs it to storage.
Only then will it acknowledge it.  So it is a fully synchronously
durable system.  Then it will broadcast that to connected peers.  An
unconnected peer, or a peer that loses connectivity, can always
restore its live index from the log, directly from storage, because
peers can read storage.

Currently, the transactor also does this indexing in the background.
Indexing creates garbage, right?  We see -- and the whole model, it is
just so funny to hear, you know, the Java memory model being, you
know, distributed.  And now the same GC problems, and, you know, this
acquisition of new memory, right, and then reuse by garbage
collection.  It is the same model we use in memory.  We are going to
start using on disk, and we should.  We have giant, gigantic disks
now.  So indexing creates garbage, and we have GC to clean that up.

[Time 0:41:18]

```
slide title: Peers

+ Peers directly access storage service
+ Have own query engine
+ Have live mem index and merging
+ Two-tier cache
  + Segments (off-heap/memcached)
  + Datoms w/object values (on heap)
```

The critical thing here is all the peers have direct access to
storage.  So they have their own query engine.  They can do this merge
themselves.

And then there is this caching.  So there is a cache in memory with
objects already fully expanded.  That is on heap.  And then there is
this cache of segments, which are highly compressed, which are kept
either off heap or in memcached.  And memcached is particularly cool,
because that is also distributed and shared.

[Time 0:41:46]

```
slide title: Declarative Programming

+ Embedded Datalog
+ Subset of Prolog
+ Set oriented, guaranteed termination
+ db(s) + rules + queries
```

So now we get to the language part of the talk.  There is programming
aspect to this.  The query language I chose for this is another old
thing called Datalog.  It was heavily researched, and was a precursor
to a lot of the work that ended up being the optimizers inside the big
relational databases.  In fact, when those guys got hired, suddenly no
more papers were written about Datalog.  It is quite stunning, in the
mid 90s, it just vanished.  But they all got good jobs at Oracle and
IBM, and probably still have them.

So we embed Datalog.  Again, this is going to run in every application
server.  It is a subset of Prolog.  It has a logic-oriented flavor,
but what is cool about it is it has a set orientation, unlike Prolog,
which is tuple at a time.  And it has guaranteed termination.  Prolog
has all kinds of funkiness around clause order that way.

And so a Datalog program consists of a database itself, in our case
more than one potentially, a set of rules, which you can map to views
in your mind, and queries.

[Time 0:42:53]

```
slide title: Datomic Datalog

+ Takes data sources and rule sets as args
+ Extended to work with scalars/collections
+ Expression clauses call your code
+ interface is data structures (maps and lists)
  joins are implicit
```

The Datalog that we have in particular fully reifies everything.  So a
lot, like when you write a SQL query, what is the database?  It is
kind of implicit, right?  You never talk about it.  It is sort of an
ambient property.  And it ends up that databases, and table names, and
column names are not first class.

Everything is first class in Datomic Datalog.  You pass databases
specifically, which means you can pass more than one database, and you
can write queries that operate on more than one database.  You can
also pass, because the query engine is in memory, you can pass
collections that you have in memory to the Datalog, and any
combination thereof.  So you can do joins between an in-memory
collection and your database.  No problem.  It has been extended in
that way.  You can call your own code with expression clauses, as I
will show you in a second.

The other thing is the interface to Datalog is completely data-driven.
So you will see some syntax, but the fundamental interface is
java.util.List and java.util.Map, not strings.

[Time 0:43:57]

```
slide title: Datomic Datalog

connection.q(query, db1, db2, otherInputs ...);

{:find [?customer ?product]
 :where [[?customer :shipAddress ?addr]
         [?addr :zip ?zip]
         [?product :product/weight ?weight]
         [?product :product/price ?price]
         [(Shipping/estimate ?zip ?weight) ?shipCost]
         [(<= ?price ?shipCost)]]}
```

And if we look at a little bit of Datalog, the first line here is just
what a call looks like from Java.  You say connection.q, which is
query.  You pass the query, which is just a data structure.  And
whatever data sources you have, could be databases, could be stuff in
memory, could be scalars as, you know, just argument values or
constraints.

And then a query looks like this latter block here, which is, this is
just the syntax that we have for the data structures, but you can read
this as a map, where each key maps to a list.  And so we are saying,
finding the customer and product, and we are grabbing a shipping
address and zip code and everything else.

And you will see there is no joins here.  All the joins are implicit.
So it is very pattern-y.  If anyone has ever looked at SPARQL, the RDF
query language that has this pattern thing, or any kind of pattern
matching in programming languages has the same kind of thing.  And
unification unifies all the values of customer to be the same
customer, or product, be the same product, I guess, as the join.  So
the joins are implicit, and the order does not matter.

And then the shipping estimate is a call to a Java static method.  So
you can call your own code.  And, you know, this is now what I talked
about, bringing data-driven programming completely up into the
application space.

[Time 0:45:11]

```
slide title: JVM Integration

+ Transactor, peers are JVM processes
+ DB engine, cache, Datalog
  delivered as Java Library
+ Written in Clojure
```

So to wrap up, I just want to talk a little bit about the experience
dealing with JVM here.  This is a JVM app.  The transactor is a JVM
process.  The peers are JVM processes, and the query engine and
everything else is delivered as a Java library.  It is definitely a
Java program.  It is written in Clojure, but the APIs are all Java,
and even the Clojure API is written in terms of the Java API.
Fundamental API is Java.

There is really not a lot of news here, right?  GC pauses are killers,
and we desperately need pauseless GC, like everybody does.

But the other thing that really hurts Datalog for us is boxed numbers.
We really would like tagged numbers.  Writing a database engine that
uniformly can treat all data structures, including, you know, strings
and dates and numbers, is really what you want.  But numbers just have
such overhead.

And of course we have to do the normal tricks people do because of
lack of structural types.  I am actually, I do not care about this,
but we do do structs of arrays instead of arrays of structs, and
things like that.

[Time 0:46:25]

```
slide title: JVM Issues

+ GC pauses kill latency
+ Huge inefficiencies for boxed numbers
  tagged numbers desperately needed
+ structs of arrays etc
```

On the interop side, I think we have encountered a bunch of things I
think matter for Java, and matter for interaction.  We have talked a
lot about how do we get JVM languages to talk to each other and call
each other.  Here, what we have done is we have written an API in
terms of fundamental Java collection types.

Now, I like the fact that there are fundamental collection types, and
Clojure in particular unifies all of its collection types with the
Java interfaces.  And I think we can derive a lot of value for that,
but we have already seen some languages walk away from that.  And I
think it is for a number of reasons, but one of the reasons, one of
the pain points I found, was that the interfaces to these data
structures is way too huge, right?

If you want to say, "I have this new thing, and it is associative",
there is no way to say that.  You have to take on all of
java.util.Map, which is enormous.  Similarly, if you just want to say,
"this thing is indexed by integers", you can not say that.  There are
no interfaces.  But you could easily superimpose them on top of what
you have got.  And if you did, you would have a lot easier time making
Java data structures a lingua franca for data amongst languages.  And
I think we really need it.

The other thing is, just as a consumer of an API written in Java, in
terms of Java's own collection types, it is incredibly difficult to
use them from Java.  There is no literals, no accessors.  I mean, it
is so much easier to do this stuff from any other language, any other
JVM language, than it is from Java.

Another thing is that there is no symbolic type, but I have no hope
for that.

[Time 0:48:03]

```
slide title: DB Simplicity

+ Epochal state
  + Coordination only for process
+ Same query, same results
  + stable bases
+ Transactions well defined
  + Functional accretion
```

So to wrap it up, this model overall, there is a lot more to it I am
not talking about today, models that epochal state I showed you
before.  This coordination is used only for process.  It is only for
novelty coordination.

You have stable basis.  Same query, same results.  If I see something
funky, I can convey to you, with a long, the basis of the time at
which I saw it.  And you can go back next week and see precisely what
I saw and say, "Oh yeah, you are right.  We had a bug in our program,
we should fix that.  Or, you know, we need to issue a credit to that
customer, because that was wrong."  So we have stable basis.

The idea of a transaction is well defined, right?  A transaction is a
function of a database to a new database.  These things matter
tremendously to making programs that just are correct.

[Time 0:48:54]

```
slide title: Other Benefits

+ Communicable, recoverable basis
+ Freedom to relocate/scale storage, query
+ Time travel - db.asOf, db.since, db.asIf
  + Queries comparing times
+ Process events
```

Other things, well, I talked about the communicable basis.  You can
freely change where your storage is, or what your storage is.  You
can, in Datomic, you can start with, you know, an embedded H2 thing.
You can say back up to an S3 bucket, and you can restore into
DynamoDB.  You just do not care about that.  It has become completely
orthogonal.  The kind of storage, where you put it, how you talk to
it, is completely orthogonal, by taking it out.

Another very cool thing, which I did not even get to show you, but
sort of implied by keeping everything, is the fact that you can go to
the database as of any point in time.  You can say, "I have a database
value you just gave me.  I want to see that as of last month."  Once
you have done that, you have another database value in hand you can
pass to the same queries.

How many people maintain time themselves in databases now?  Yeah.  And
when you want to ask a question about last month, what do you have to
pass to every query and every sub-query?  Last month.  It is all over
everywhere.  And it is a nightmare to do that.  Plus, those queries,
are they fast?  No, they are terrible.  I mean, they are really,
really difficult to make fast.

So it is very easy to do that.  You can issue a query against the
database as of right now, and joining it to the database from last
month.  No problem.

The other thing about reifying process is, you know, we saw that the
process gets pushed from the transactor to the peers.  That turns into
an event stream at the peers.  You can just say, "I want to listen to
that, and I want to bind a query to it, and every time that query
returns something, I want something to happen."  All the stuff you
would have to build, inverting control, you do not have to do that
anymore, because process has become first class, and process
transmission has become first class.

[Time 0:50:48]

```
slide title: The Database as a Value

+ Dramatically less complex
+ More powerful
+ More scalable
+ Better information model
```

So I think that the biggest value proposition in the end is making the
database a value itself, right?  This just completely changes the
integrity of the kinds of programs you write against databases.  They
are a lot less complex.  You have a lot more power in terms of doing
more with less work.  The system is much more scalable, because you
have taken the reads completely out of it.  And the information model
is a true information model.  It is an information model that
incorporates time, and incorporates facts.

And that is what I have got for today.

[Time 0:51:18]

```
slide:

[ Image of Datomic logo ]

Thanks for Listening!
```
