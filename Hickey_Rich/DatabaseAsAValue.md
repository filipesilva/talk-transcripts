# The Database as a Value

* **Speaker: Rich Hickey**
* **Conference: [QCon NY 2012](https://web.archive.org/web/2012/https://qconnewyork.com/2012/) - June 2012**
* **Video: [https://www.infoq.com/presentations/Datomic-Database-Value/](https://www.infoq.com/presentations/Datomic-Database-Value/)**
* **Video 2: [https://www.youtube.com/watch?v=D6nYfttnVco](https://www.youtube.com/watch?v=D6nYfttnVco)**


[Time 0:00:00]

```
slide title: The Database as a Value

[ Image of the Datomic logo ]

Rich Hickey
```

I think it is very exciting to have this talk in this track, because
one of the things I think is interesting about thinking about
functional programming is thinking about the fact that most of our
programs, most of our systems, live outside the bounds of any process
we write in any particular programming language.

[Time 0:00:15]

```
slide title: Complexity

[ Image of six figures, showing four separate strands being braided
  together step by step ]

+ Out of the Tar Pit
  Moseley and Marks (2006)
+ Complexity caused by state and control
+ Close the loop - process
```
![0:00:15 Complexity](DatabaseAsAValue/complexity.jpg)

So if we think that we do functional programming in Haskell, or in
Scala, or in Clojure, or whatever, we do not, any more than we write
all of our programs in Java or C#, because most systems are composed
of a bunch of programs that are interacting together.

And one of those programs is usually a program you did not write,
which is a database that you are consuming.  And so it is interesting
to try to step back and say: when I am outside the bounds of what any
single language can do for me, can I get some of the benefits of
functional programming, when the Haskell type system is not helping me
out, because this part of the system is not in Haskell?  It is not
under its purview.

So I think it is important to think, before you do anything, about
what problem are you trying to solve, in other words.  So we are going
to talk about the database as a value, which I will describe in more
detail as we go.  Why bother even thinking about this?  Why pursue
functional programming at all?

We had an interesting talk at the beginning of this track about some
of the benefits of using Haskell, from a practitioner, which is really
great.  There was also this great paper
called ["Out of the Tar Pit"](http://curtclifton.net/papers/MoseleyMarks06a.pdf),
which was written by Moseley and Marks several years ago.  I had read
it after I had started building Clojure, and found it really
inspirational, because they were talking about all the same kinds of
things I was trying to work on.

And in particular, they were sort of addressing the problems of
complexity in programming, and espousing an approach to solving those
problems by adopting functional and declarative programming, as well as
adopting, in their case, in their example, a relational model for data
inside your program.  In particular because that model allowed you to
do a more declarative style of transformations than we can do even in
functional programming.

And so I found it really inspirational.  It was one of the things that
kept me on track for making Clojure a functional Lisp, because it was
kind of a crazy thing to do at the time.

But I was always bothered by one part of the paper, which was the fact
that they talked about using functional programming techniques, they
talked about having a relational model for data inside your process,
and using a declarative relational algebra to manipulate that model
inside of your process.  But, you know, everybody has seen the comic
where this guy has got like a million equations on the board, and then
there is this spot, and he says, "and then a miracle occurred", right?
And then there is the answer.

Well, there is this part of the paper that is like that, too, where
they are talking about how this relational model somehow gets updated.
Like, things happen, and somehow it is different.  And that was kind
of like: whatever that is, is scary, and it is going to be over there.
But then you will know it changed, and then things will be better.
And when you have some novelty, you can do something, and it will go
there, and it will be -- and things will be different.

And so I feel that this paper really punted on what I would call
process, right?  Everybody has talked about, "well, functional
programming, yeah, fine, but I know that there is some part of my
program that does not fit", right, where things are changing, or I
would like to say that they are changing.  And that is the process
part.

And so I always wondered about whether or not it would be possible to
close the loop and really build a model that modeled process.  That
means that your program is either going to encounter input from users,
or other systems, or events in the world that it is going to process,
that is going to have to maintain some record of that novelty.  In
addition, it is going to need to see changes from the outside world,
that either are incorporated in that, or are integrated from external
sides, and close the loop, right?

So a program that is running on an ongoing basis has got these
interactions with this thing, right, where novelty is accreted, and
that we usually call the database.  So how do we do that?  How do we
do that better?

[Time 0:04:40]

```
slide title: DB Complexity

+ Stateful, inextricably
+ Same query, different results
  + no basis
+ Over there
+ 'Update' poorly defined
  + Places
```

It is certainly, I think, quite easy to see the complexity we have
from interacting with databases.  All of us know this.  I mean, there
are lots of nuisances in the small, but in the large, we have a bunch
of problems.

The first is that they are stateful, right?  Of course they are
stateful.  Their job is to maintain state.  And state itself is
inherently complex, right, because it is going to combine values and
time.  And when you combine things, that is how you get complexity.

The big problem, though, with databases is that there is no way out.
There is no way to get away from the statefulness.  There is no way to
say, "OK, I understand your job is to maintain state, but can we stop
doing that now?  Can you give me something less variable to work with,
to think about?"  And it is the fact that the statefulness is
inextricable that is really the problem of databases.

We see that most simply by issuing the same query over and over again.
You issue the same query over and over again to a database, what do you
get?  Different answers, right?  Different stuff.  We just heard about
functions before, and how wonderful they were.  There is nothing like
that in the database world.  You keep asking the same question, you
keep getting different results.  And I am going to call that a problem
of a lack of a basis, that we can not obtain a basis from a database.
And I will explain that more in a minute.

Other sources of complexity with databases are the fact that they are
almost always remote, right?  The database servers are these other
processes.  They are over there.  They are across the wire.  You have
to talk to them with a special language.  And again, there is some
inherent complexity to the fact that you have two processes, right?
Again, because you are trying to accomplish one thing with two
processes, they are intertwined in some way.  That is, by definition,
complex.

But it is more complex than it needs to be, and we will see that that
is because the model that is used for databases is one that requires
coordination to a higher degree than is really necessary for the
problem databases are trying to solve.  And that means that the fact
that it is over there is more complex than it needs to be.

Another source of complexity with databases is the whole notion of
update.  You have relational databases, which at least have some
mathematical foundation, especially on the query side.  But on the
update side, again, it is another miracle-occurred kind of situation.
You have this relational model, and transactions happen, and somehow
the relational model has been changed.  And exactly what that means
can be very nebulous.

And then, of course, you get to non-relational databases, and it gets
weaker and weaker.  The actual notion of what it means to update
something gets incredibly weak.  But most of these systems share a
characteristic, which is that the notion of what is happening is based
around a place orientation for state, which is catastrophically bad.

It is kind of unfortunate, the order of talks this week, because I
have a keynote on Wednesday where I am going to talk quite a bit about
places and values, and a lot of that it would be great if you had
heard before this talk.  But you should not be lost without it.

[Time 0:07:51]

```
slide title: Basis

+ Calculation and decision making:
  may involve multiple components
  may visit a component more than once
+ Broken by simultaneous change
```

So I said databases do not provide a basis.  So what do I mean?  I
mean, we hear talks about functional programming, and they use phrases
like "referential transparency", and things like that.  But I do not
think you need to go there to understand this problem, right?

When you perform a calculation, or when you try to make a decision,
you may need to think about, or incorporate in the calculation, more
than one thing.  So you are going from thing to thing, right?  Or you
may need to revisit a component more than once.  I need the average of
these things, and later I need the total of those things, the same
things.  So I want to talk about those things twice.

And the problem is that if anything that you have referenced during
your decision-making process, or during your calculation, were to
change during the calculation -- like if you were to say, "let me get
the details for this thing, and then the master for this thing", and
somehow one or the other could change when you move from one to the
other.  But when you try to revisit that list of stuff you took an
average of before, and now you are trying to take a sum of later, your
calculations or your decisions are broken, right?

Because the basis for those decisions is the fact that the things upon
which they are operating are stable during the course of the
operation.

Now, we solve that in the small with locking, and things like that,
when we do not use functional languages.  But if we use functional
languages, we do not even have this problem.  But the fact is that
basis is broken by simultaneous change.  If while you are thinking, if
while you are making decisions, things change, you are in trouble.

And the problem you have now is, we said we are going to cross process
boundaries, and we are almost certainly going to cross time boundaries
as well.  Imagine trying to do a fairly involved processing or
decision-making job that required you to interact with the database
more than once, right?  What happens when you do that?  More than one
round trip to the database.  What happens to your answers, and your
totals, and your decisions?  They could be all corrupt, right?
Because each time you talk, the basis changes.

So it is an example of that.  In other words, the database is acting
as this giant global variable for your program.  And then I mentioned
before we have this update problem, right?

[Time 0:10:11]

```
slide title: Update

+ What does update mean?
+ Does the new replace the old?
+ New ?? replace the old ??
+ Visibility?
```

What does it even mean?  I think if you ask people, for any particular
database, "what does update actually mean?", you will almost never,
ever, ever get a completely correct answer.  Yet we happily use these
systems every single day for very critical things, and none of us know
what update means.

But one critical question I would like you to ask of any database
system you are using is: does the new stuff replace the old stuff?  I
do not care if it is a relational model, I do not care if it is a
document, or whatever.  When you put new stuff in, is the old stuff
still there, or is it gone, right?  That is a fundamental kind of
construct, replacement.

And then, what is the granularity?  New something replaces old
something.  Is it a new document replaces a document?  A row replaces
a row?  A table replaces a table?  A set replaces another set?  Some
combination of those things, in a shape dictated by the transaction
boundary?

And what is the relationship between that and things that are happening
at the same time?  In other words, what are the visibility properties
of change, right?  Chances are really good you can not answer these
questions for the databases you are using today.  And I do not care
how good a SQL practitioner you are.  It is very, very difficult,
right?  How many people have seen problems related to programmers
writing queries without the right, you know, read modified, read
committed settings, right?  Anybody who has ever used a relational
database has seen this go wrong.

So this is one of the problems that happens, right?  So what happens
to us because of this complexity, right?

[Time 0:11:51]

```
slide title: Manifestations

+ Wrong programs
+ Scaling problems
+ Round-trip fears
+ Fear of overloading server
+ Coupling, e.g. questions with reporting
```

If we say, "complexity is inherently bad", well, that does not really
mean anything.  How does it manifest itself?  It definitely manifests
itself in the fact that our programs are not correct.  We write
programs, and they just have these bugs, right?  Read committed bugs,
people relying on transactionality of statements in a batch, right?
It is a cause of a tremendous number of bugs.  People just do not even
understand the semantics of multiple independent operations in a batch
script.

We have scaling problems, right?  Again, this sort of is more subtle,
but it comes down to the fact that this place orientation of databases
requires a high coordination overhead, right?  Because the database is
a place, whenever you want to put something in it, you have to talk to
that place.  Whenever you want to ask a question, you have to talk to
the same place.  Well, as we try to scale our system, there becomes a
lot of pressure on that place.  And we need to figure out how to
reduce that pressure.

It seems like one of the answers right now is to have even less
ability to reason about our programs, you know, eventual consistency.
And I do not think that is a great answer, because there are better
answers, once you look carefully at the problem.

We have this fear of round trips, all right?  Everybody says, "well,
the problem with round trips is the overhead of, you know, the cost of
multiple conversations."  It actually is not, right?  Because there
are web pages, say, that are built with 500 conversations or 100
conversations per page.  You are not actually afraid of conversations.
You are afraid of the fact that if you talk to the same database twice
in a row, instead of trying to get everything in one conversation, you
are going to get a mismatch and have a broken program.  So we are
afraid of that.

We are afraid of overloading the server, because it is a unique
resource.  And this has all kinds of interesting problems, right, that
it manifests itself.  For instance, the fact that we commonly couple
trying to figure out the answer, you know, the set of entities for
which something is true, that we couple that with pulling out all
these fields that we need to paint the web screen, right?  We do that
all the time, right?

How many people issue a query to figure out the affected records, then
issue another query to pull the details for painting the screen?  Not
too often, right?  Sometimes you do, but a lot of times you will be
like, "oh, you can not do that, because of this synchrony problem."

But if you fail to do that, you have really introduced this coupling
in your system, because the two parts of the system, the one part that
has the business rules that say "these are the entities that need to
be displayed", and the other one that says "we have got a screen that
looks like this, and we show the pictures and the names", those are
two independent things.  But if you feel afraid to manipulate those
two parts of the system independently, especially when they talk to
the database, you have got coupling, right?  That is what the
definition of coupling is.

[Time 0:14:41]

```
slide title: The Choices

+ Coordination
  + how much, and where?
  + process requires it
  + perception shouldn't
+ Immutability
  + sine qua non
```

So we have a bunch of choices in how we deal with this.  One is open,
right?  There is a coordination choice, right?  How much coordination
is going to be required, right?  We are admitting a database is a
stateful thing, and we are admitting the process requires
coordination, right?

Two people can not park in the same parking spot just because you have
a database that has eventual consistency.  They can not, right?  There
is actually a parking spot, and you have to go there and coordinate.
"I am going to go in, and you are not."  Eventual consistency does not
make that possible suddenly.

So process requires coordination, but the critical thing is that
perception should not require coordination, and it does right now.  In
a database that is place-oriented, we end up with coordination just to
see things, because we have a problem seeing consistent things unless
we coordinate.  So that is one of the areas where we have a real
choice.

I think that there is no choice, in trying to solve these problems,
except to embrace immutability, and we will see how that comes into
play.

[Time 0:15:51]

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

So I want to do a couple of terms.  If you have seen me talk about
Clojure, or Clojure's STM, or process, or other things, you may have
seen this slide already, because this is the fact of it.  Whether we
apply it to programs in memory or to databases, these things do not
change, right?  These notions, these ideas do not change.  So we
should try to use them over again.

So one idea is the idea of a value, right?  We know what 42 is, a
value.  We do not expect 42 to change into 43.  We think they are two
different values.  You do not add one to 42 by changing it, right?  It
is an operation on two values that produces a third, right?

So in the small, I think we have a good grasp of values.  But that
notion of values should extend upwards to various sizes transparently.
In other words, a composite of values that is also immutable is itself
a value, right?  So we can think of collections in memory as being
values.  That is less common, but for functional programmers, we do
that all the time.  I think you can just keep going, right?  Why can
we not think of the entire database as a value?  It seems tricky,
maybe, but there is no good reason, theoretically, not to start
thinking that way.

Then we have the notion of an identity.  And this is where I think
everybody gets confused, right?  An identity is an idea in our head.
Usually it is associated with a name, but it is not the name.  That we
connect to a series of causally related things over time.

So we have, like, the Yankees, right?  The Yankees is an idea of a
team that plays in New York.  In any particular year, there is a
manifestation of the Yankees that includes certain players and not
others, but over time, it is a different team.  But they are still the
Yankees, just like, you know, there are rivers.  Same kind of idea,
right?

So there is this continuity notion, which is identity.  That is
independent of what I would call the value of an identity, which is
its state.  At any particular point in time, any identity has a
particular state.  The Yankees right now have a particular roster.  Do
not ask me what it is, because "Yankees" and "roster" is all I know
about baseball, the words.  I do not actually know anything else about
baseball.

But there is a value of the Yankees at any particular point in time,
which is the roster.  Which maybe later, if you talked about the
Yankees, you would be talking about a different thing.  Those values
are immutable themselves, right?  The identity of the Yankees is
applied to different values over time.

And time is just a relative ordering, right?  There is a notion of
causality to time, that this thing happened before that because it
caused it.  Other than that, it is all relative.  But there are
important words associated with time, like "before" and "after".

[Time 0:18:41]

```
slide title: Epochal Time Model

[ Image of four boxes in a row, v1, v2, v3 and v4, with a blue arrow
  from each to the next, all inside a dotted outline.  Above them are
  three ovals labeled F.  An arrow goes from each value up to an F,
  and from that F down to the next value.  Below are eye-like shapes,
  with dashed arrows to them from v2 and v3. ]

Labels:

+ F: Process events (pure functions)
+ v1 to v4: States (immutable values)
+ dotted outline: Identity (succession of states)
+ eye-like shapes: Observers/perception/memory
```
![0:18:41 Epochal Time Model](DatabaseAsAValue/epochal-time-model.jpg)

This leads to an idea for how to model state that I call the epochal
time model.  It is just a made-up thing.  It is not an official phrase
or anything.  But the idea is actually pretty simple.  Let me see if
this thing works from over here.  Ooh, OK.

We have a proper notion of the identity, which is the big box, right?
We are going to make a thing out of the identity.  That thing that
constitutes the identity is going to be different from its value,
right?  So if you are used to object-oriented programming, those two
things are smashed together in a way that is inextricable, and it is
why it is a mess.  I am not going to get into that today.

So we are going to reify identity.  There is going to be a thing that
represents identity, right?  And then over time, there will be the
different values that the identity takes on.  Those are the values, or
the identity state at any point in time.  To get from one value to
another, we are going to apply a function to one state and get the
next state.  That is a pure function.  It is just a function of one
piece of data to another piece of data.

So that is how process happens and time moves forward, is we take the
past, we apply a function to it, and we get the present.  And we apply
a function to that, and we get the future.  And stuff just moves
forward.

What is critical about this is that we have the separation between
identity and state.  The other thing is that the transformations act
on the values themselves.  You will notice these are not functions of
the box, of the identity.  They are functions of the values.

Similarly, there can be observers, right?  These are the thinkers.
These are the calculations and the decision-making parts of our
program.  They operate again also on the values, on the states, not on
the box, right?

When you adopt this model, and this model has plenty of realizations,
you can implement this model with compare and swap.  You can implement
it with STM.  You can implement it with actors, right?  There are a
bunch of manifestations of this model in memory, in programs, and even
across programs, when you get to actors.  But the important thing is
the separation of the value of an identity at a point in time and the
identity itself, and the fact that observers and transformations act
on values, not on identities.

OK, so this is what we want, right?  Clojure implements this three
different ways.  Scala has a way, Erlang has a way, Haskell has nice
ways to do this with references.  This is what we are shooting for,
because this is the path to sanity.

[Time 0:21:41]

```
slide title: Implementing Values

+ Persistent data structures
+ Trees
+ Structural sharing
```

When we do this in memory, I am not going to talk too much about this,
because it was mentioned in the prior talk, and people have seen talks
about functional languages that talk about it.  But just so you are
aware, as soon as people see value, a functional transformation,
another value, they are like, "oh my God, that seems expensive",
especially when you are talking about aggregates, right?  You are
talking about a whole collection has one thing added to it, and I get
a whole other collection.  Was that a whole copy?  That sounds
ridiculously expensive.  "And if you are going to tell me now you are
going to go from one value of a database to another value of a
database, you better have a fast way to do that, because otherwise I
am not buying any of this."

And there is a way, right?  In memory, it is called persistent data
structures.  And it is a very simple idea.  It is basically: you
represent everything as trees, and you use structural sharing, so that
a modified version of an immutable thing is actually another tree that
shares most of the leaves.

[Time 0:22:25]

```
slide title: Structural Sharing

[ Image of two trees.  The root on the left is labeled Past, the root
  on the right is labeled Next.  Next has its own copy of only the
  nodes on the path from its root to one new leaf.  Dashed arrows go
  from those nodes to all the other nodes, which it shares with
  Past. ]
```
![0:22:25 Structural Sharing](DatabaseAsAValue/structural-sharing.jpg)

And it looks like this.  If we take the tree on the left being the
past, you should just take my word for it, if you are not familiar
with it, that you can use trees like this to represent any data
structure.  You can represent vectors this way, and sets, and maps,
and all the things you are familiar with.  All the composites you are
familiar with can be implemented using trees.

When you do that, it means that making a new version of a data
structure means making a new tree, but you can share a whole lot.  So
here all we did was we added one leaf, or we modified one leaf of this
tree, and what had to happen was just the path from the root to that
leaf had to be copied, but not the rest of the tree.  So the new tree
shares a whole bunch of nodes.

Critical aspects of this, though, are: if you were looking at the
past, like if you had a reference to the root of this tree on the
left, and somebody built the new tree, do you care?  A, do you even
know it is happening?  No.  Does it impact you at all?  No.  Do not
care.

What happens to the past?  It depends, right?  It depends on if
someone is still looking at it.  In memory, right, if no one is
looking at that left root, it will eventually get garbage collected.
If someone is, it will be kept around until they do not care about it
anymore.  This garbage collection notion, and the notion of being able
to access roots, is important.  You want to remember this in a few
slides.

But if everybody gets the general idea, this is how you implement data
structures that can be immutable but efficiently "modified".  You
know, "modified" always comes in quotes.

So we know where we want to go.  We want to go here.  And we know
where we are, which is here, right?

[Time 0:24:21]

```
slide title: Place Model

[ Image of the Epochal Time Model diagram, but with one solid gray box
  labeled The Database Place in place of the values v1 to v4.  Arrows
  go from the three ovals labeled F into the box.  Dashed arrows go
  from the box to the eye-like shapes below. ]

Labels:

+ F: Transactions
+ gray box: DB Connection
+ eye-like shapes: Queries
```
![0:24:21 Place Model](DatabaseAsAValue/place-model.jpg)

This is what we actually have.  We have the database place.  Ooh, it
is like the oracle.  Ooh, what an interesting word, right?  It is this
place you go, and you beg it to please take my data, right?  That is
what happens up here when you have things.  And it says, OK.  What
actually happened?  That is up to the thing, right, the place.

And then what happens when we want to ask questions?  What are we
asking questions of?  The place, the box.  We are issuing
transformation requests to the box, and we are asking questions of the
box.  Now, encapsulation can be good, but this is not good.  This is
really bad, because the semantics of these operations are destroyed by
the fact that they are all unified in a place, right?

So we ended up with some form of identity, right?  In our programs,
this is usually the connection to the database, right?  You send
transaction, you know, strings to the connection, and stuff happens at
the place.  Or you send query strings to the connection, and you get
answers back from the place, right?  And so transactions are not
functions of anything, they are just requests of a place.  And queries
are not functions of anything, they are just requests of a place.  So
we are missing something really critical here.

But we should recognize this, because I could replace the database
place with something else, right?  I can replace it with the object in
your object-oriented programming language.  It is precisely the same
problem.  It is just on a bigger scale, with more than one process,
but it is the same problem.  It has the same characteristics, which is
it collapses identity and value into this box, and it destroys time.
It is just basically a time destroyer.  You know, what happened?  No
one knows.  It is gone.  It just eats it.  It is like a black hole.

[Time 0:26:02]

```
slide title: Epochal Time Model

[ Image of the same diagram as the first Epochal Time Model slide,
  with the labels changed ]

Labels:

+ F: Transactions
+ v1 to v4: DB Values
+ dotted outline: DB Connection
+ eye-like shapes: Queries
```
![0:26:02 Epochal Time Model](DatabaseAsAValue/epochal-time-model-2.jpg)

So this is not what we want, but this is what we have.  Critically,
the difference between that -- so this is the same time model with the
pieces labeled for databases, right?  We are going to have a
connection to the database.  That is an identity.  The database,
right, the thing we go back to over and over, over time, the database
that we think is changing, that is an identity.  It is like the
Yankees, the database, my company's database, right?

Inside, we really want proper notions of the value of the database at
any point in time.  We want transactions to be functions of the value,
and we want queries to be functions of the values.  So this piece here
is really what is critical.  We need to introduce values into our
databases.  Without them, we can not have a sane model of change,
right?  Because what happens inside the box between queries?  You do
not know.  What does a transaction actually do?  You are not sure.

OK, so that is what we are shooting for.  So the first question we
have to ask ourselves is: what is going to constitute this value?

[Time 0:27:32]

```
slide title: Database State

[ Image of tree rings, in the background ]

+ The database as an expanding value
  + An accretion of facts
  + The past doesn't change - immutable
+ Process requires new space
+ Fundamental move away from places
```
![0:27:32 Database State](DatabaseAsAValue/database-state.jpg)

If we are going to try to say a database is not this magical blob that
answers questions and accepts transaction requests, what is the value
of a database going to be?  Is it going to be a linked list?  Or a
snapshot of a referential model?  That would be a candidate, right?
You could definitely say that.  If we could do that, that might be
nice.

I am going to claim that a really good model for database state is an
accretion of facts.  And I will spell out "accretion of facts" more.
But the critical thing is that it is an accumulation, in particular
that the past does not change.  I do not know if you can see it that
well, but that is a picture of tree rings there.  It is the same kind
of idea, right?  The tree grows, and there is just more stuff, but the
inside does not change, right?

There are a couple of things that fall out of this idea.  And this is
not about how to implement it yet, and I will talk about that.  But
the first concept is that process, right, change, novelty, requires
new space.  We are not going to try to reuse space, just like the tree
does not, right?  It gets new space as it grows.

And fundamentally, this is a move away from places.  Moving to
accretion is the first step to moving away from places and moving
towards values.  So what do I mean by accretion, or how do we do
accretion?

[Time 0:29:07]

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

Well, if we go back now and remember that model for persistent data
structures, right?  We had a tree, which had a root, then we needed a
new value, so we found the parts of the tree that we wanted to keep,
and we allocated some new space, right?  There we used just memory
allocation to get the new nodes, and we made a new root.  And then we
just transitioned to using the new root.

That actually does not work for databases.  Like, we can not just take
that model and transliterate it over for databases.  And it is for
several reasons.  The first is that we are crossing process and
temporal boundaries.  In other words, we often will need the ability
to convey a root to somebody else, right?

Inside our program, inside our single programming language, I can have
a reference to the old database, you can have a reference to the new
database, you could pass me a reference to the database by passing me
what?  Whatever references are in our programming language.  A Java
reference, a pointer, an object, something, right?  You would have an
ability to do that.  Now we are crossing process boundaries, so we
have to find another way to do that.

The other thing is that we have a tendency in databases to be -- if I
were to convey, for instance, a root to you, it is going to escape the
process that is the database itself.  It is going to be on a wire
somewhere.  You are going to get it.  You are going to need to go
someplace where the database is being maintained, or places, with that
reference, and say, "give me this root."  Well, if it went away during
garbage collection, you would be toast, right?

In other words, because time passed between when the root was created
and maybe a new version of the database was made, you could not go
back with the information, or the value of a root, or the descriptor
of a root, and get it, unless it was kept somewhere.  And if you try
to keep all the roots, then you have to have a way to find all the
roots.  You end up with this meta layer above all the roots.  And then
how is that being maintained?  You end up with a circular problem of
stacking persistent data structures.

Other problems related to trying to mimic that model directly are the
fact that you can not do global garbage collection, because you do not
know all the extant processes that still care about parts of the
roots.

So what we are going to do instead is model that tree a lot more,
which is to say that newer values of the database include the past
inside themselves, just like the tree includes its old rings, right?
And that the past is just a sub-range of the present, that a database
will have its past inside of it.  And therefore, you can take any
database and say, "I would like to talk about some point in the past."
Just like you can talk about a sub-range of a vector, even though
things have been added later, you can still talk about the past of a
vector, right?  It is just: only up to here, I would like to talk
about that.

That seems pretty straightforward when you think about vectors, and it
should be equally straightforward with databases, as long as we are
doing this accretion model.

There are lots of other good reasons to do accretion, and I am going
to talk about them on Wednesday.  I think that if you really want to
have something you are going to call a proper information model, this
is essential.  If you do not do this, you are actually not doing
information modeling at all.  You are doing something else,
pretending.

[Time 0:32:42]

```
slide title: Facts

+ Remove structure
  + a la RDF
+ Atomic
  + Datom
  + Entity/Attribute/Value/Transaction
+ Must include time
```

OK, so I said we would accrete facts.  What do we mean by a fact?
Well, it is quite critical that we boil down novelty into something
minimal, as I will talk about in the next slide.  And so what we want
to do is try to come up with a representation for information that
eliminates, or reduces to as great an extent as possible, structure.
Structure is something we can superimpose later, but if we were to try
to implement change using structure, we would end up with a lot of
problems.

So we are looking for something atomic.  In Datomic we call it a
datom, but it is just a quad, right?  It is entity, attribute, value,
and in our case we use transaction.  But the critical part of putting
transaction there is that that is a path to time.  If you want to have
a fact, it must include time.  Without time it is not a fact, because
nothing is eternally true, and was eternally true in the past, and for
all the future.  Facts are temporal.  They are temporally qualified.
So that is going to be our primitive.

[Time 0:33:52]

```
slide title: Process

+ Reified
+ Primitive representation of novelty
  + Assertions and retractions of facts
  + Minimal
+ Other transformations expand into those
```

And what we are going to do is we are going to represent process by
reifying facts, by making them into something we can touch, right?
Because what actually is in a database right now, that you have issued
transactions to?  What went into it?  Where is the list of things that
went into your database?  Where is the list of activities against your
database?  Transaction log.  How many people can query their
transaction log?  Yeah.  How many people have an information model for
their transaction log?  No, you can not.

We heard a little bit about event sourcing, which is one small step on
the path to this.  But there is a lot of value to reifying the
process, to reifying what happened, to making a concrete thing out of
what happened, right?  Because what is a database otherwise?  It is
just the result of the effects of a whole bunch of operations.  It is
just the answer, and you do not even know what the question was, or
what the path was to obtaining it.  That is completely gone.

So on the other hand, if we really want to make a thing out of what we
are storing, a thing out of what happened, we need to make sure it is
primitive, right?  If we said, "every time you change a document, save
the entire document", is that what you did?  Is the entire document
what you did?  You know, you changed a typo, and there is an entire
new document.  Is that what happened?  No, that is what happened plus
the entire document that surrounded what happened, right?  That is not
going to work, right?  Trying to solve at a unit of granularity that
is bigger than the novelty is going to crush you, right?

[Time 0:35:32]

Because I am sure a few of you will be like, "accumulate everything
that ever happened into my database is going to be huge."  It is
actually not going to be huge.  You do not have as much novelty as you
think you have.  But if every piece of novelty is accompanied by the
entire document that was near it, or the entire record that surrounded
it, then you will drown, right?

So what we want to do is, we are going to say we are going to reify a
process by only maintaining the most primitive representation of what
actually occurred.  We can describe anything that actually occurred in
terms of assertions and retractions of those really tiny facts that we
had before.  And in that way, I think you can say that this
representation of process is minimal.  OK?

We can talk about event sourcing later, but that is not minimal,
right?  Because you are storing the verb, right?  And what actually is
the result of that verb is in some code somewhere, which is going to
change when you make the code better later.  And therefore, it is
gone.  So you can take any other transformation, and you can boil it
down in terms of this.  So that is the idea.

[Time 0:36:44]

```
slide title: Implementation
```

How do we do this?

[Time 0:36:52]

```
slide title: State

+ Must be organized to support query
+ Sorted set of facts
+ Maintaining sort live in storage - bad
  + BigTable - mem + storage merge
  + occasional merge into storage
  + persistent trees
```

The first thing is to go back again to this: how do we represent
state?  And I think it is also critical here to talk about what it
means to be a database, because I think this is another notion that we
have definitely compromised on substantially, right?

Databases are about leverage.  Anybody call their file system a
database?  Yeah?  People treat their file systems like databases, but
is it really a database, right?  But you will call a key value store a
database, though, which does less than your file system.  No problem,
that is a database, because it is new, right?

No, databases are about leverage, right?  We already had file systems
when we invented databases, right?  We already had file systems.  Then
there was databases, so there must be something more, right?  Why do we
have databases?  We have databases because they give us leverage.  In
particular, one of the key things databases do is they organize data
such that we have leverage when we try to answer questions, right?
Like, they have indexes.  They have query engines.  They are sorted,
probably.  They have a whole bunch of characteristics.  They may slice
things on attribute boundaries, or columnar boundaries, so that we can
quickly get at certain pieces, right?

If we are not getting any leverage, it is not a database.  It is just
a data store.  It is a place to put stuff.  It is like squirrels
hiding acorns in your backyard, you know?  That is not a database.

So if we are going to say we are going to accrete facts, one
representation of that that gives us leverage is to store the facts as
sorted sets.  So that is what we are going to try to do.  How do we
store our state as sorted sets of facts?

It ends up, for reasons I am not going to go into here, that it has
been discovered repeatedly that trying to maintain sorted, persistent
sets live on disk is a bad idea, right?  You just can not do it
efficiently and fast enough.  You consume way too much space.  We do
not mind in memory, because our reclamation time is really, really
fast, right?  When we move from the old to the new, and nobody
references the old, that garbage collection is extremely efficient.
On disk, we will have written everything that happens.

So we need to do it in a batch orientation.  And so Bigtable and many
other systems are examples of doing this.  What happens is, you are
going to accumulate novelty in memory, which is very fast.  And you
can keep it sorted there, and provide leverage there.  Then
periodically, you are going to take that memory and merge it with a
sorted version on disk, right?  You will log it in the meantime.  It
is not a durability question, right?  As data comes in, you will log
it.  But in order to get leverageable representation, you are going to
take a batch orientation.  You are going to accumulate change in
memory, and periodically merge it to disk.

Bigtable does this with a flat file structure.  They accumulate these
big, flat, sorted things in memory, and then they put them on disk,
and then they merge big, flat things on disk into bigger, flat, sorted
things on disk.  Because we are taking an immutable approach to this,
we are, of course, going to use trees, and we are going to use
persistent trees, the same kind of shape you saw before, but we are
going to do it on disk.

[Time 0:40:07]

```
slide title: Accumulate + Merge

[ Image of a box, DB Engine, and a second box, Storage.  In the DB
  Engine are Transaction Processing, Memory Indexes and Index Merge.
  In Storage are Log and Indexes. ]

Transaction Processing --> Log
Transaction Processing --> Memory Indexes --> Index Merge --> Indexes
```
![0:40:07 Accumulate + Merge](DatabaseAsAValue/accumulate-merge.jpg)

So this looks like this, just sort of generically.  This applies to
Bigtable, and applies to Datomic, and other systems, right?
Transaction processing, or the input to novelty, is going to both log
novelty, just so that it is not lost, but it will put it immediately
into a memory index, which is sorted.  And periodically some merging
process will take memory and merge it out onto durable storage.  So
then you have an index on durable storage, a new index on durable
storage.

And if at any point in time you want to leverage this, you are going
to have to combine two things, right?  The stuff on storage is as of
the last time it was merged, and the stuff in memory is since then,
right?  So every time you merge, you can drop everything you have in
memory, because at that point, everything is in storage.

[Time 0:40:57]

```
slide title: Datomic Architecture

[ Image of three boxes: App Process, Transactor and Storage Service ]

App Process
+ App
+ Peer Lib
  + Comm
  + Live Index
  + Cache
  + Query

Transactor
+ Transactions
+ Indexing

Storage Service
+ Segment storage

App --> Comm --> Transactions --> Live Index --> Query --> App
Transactions -- Data Segments --> Storage Service
Indexing --> Storage Service
Storage Service -- Data Segments --> Cache --> Query
```
![0:40:57 Datomic Architecture](DatabaseAsAValue/datomic-architecture.jpg)

So that looks like this in Datomic.  There is a whole bunch of other
things that are happening that I am not going to talk about, because I
am mostly talking about the idea of making databases into values, and
not the details of the architecture here.  But I will just point out a
couple of things.

The first thing that is interesting is: this is three separate
processes.  The whole notion of a monolithic database is something
that can go away, once you start having values, because we get some
independence of location.  But essentially, novelty will come into
something we call a transactor.  It will immediately be logged.  Then
it will be retransmitted out, like event sourcing style.  You can get
these event streams to anybody who cares.  And periodically, an
indexing job will transfer memory into storage.

And any query process that wants to get an answer that involves all
the data will do a live merge between the live index and whatever is
on storage, and that merged data will be able to answer questions.  So
it is the same kind of architecture as Bigtable, right?  It is just
accumulation of novelty, and periodic merging of that into a durable,
sorted version.  The net result is a leverageable, sorted view of the
data.

[Time 0:42:28]

```
slide title: Memory Index

+ Persistent sorted set
+ Large internal nodes
+ Pluggable comparators
+ 2 sorts always maintained
  + EAVT, AEVT
+ plus AVET, VAET
```

So let us talk a little bit about the memory index.  The memory index
is a persistent sorted set.  So it is exactly like the trees I showed
you before.  It is just another flavor of a persistent data structure.
The shape it has has particularly large internal nodes, so it is not
like a binary tree.  It is not like a red-black tree.  It has big
internal nodes with thousands of things inside, like a B-tree would
have, except it is a persistent data structure, so it is immutable.

Both the stuff on disk and the stuff in memory is immutable.  When I
say we merge onto disk, it means we are making a new set of index
nodes on disk in the same manner, right?  We will share some nodes
with the old index, and we will have some new nodes, all on disk.  It
means eventually we will have some garbage on disk that we will need
to get rid of.

So it has large internal nodes, you can plug in the comparators.  You
want to at least sort the data two ways.  You want to sort it with an
entity-first orientation, and this would support any entity or
object-like queries, or document style queries, right?  If you have a
sort led by entity then attribute, you can pull a document out of this
by just grabbing an entity and saying, "everything that you find by
following the tree down from this thing."  But you have not actually
stored a tree.  You have not stored anything structural.

Similarly, you want to at least sort it by attribute first, and that
will let you do analytic style queries, right, which are columnar,
which are often driven by: "I just want to see total sales, and so I
do not really care about whatever else was associated with those
entities.  I just want their prices, maybe, or their sale prices."
And optionally, you can get other sorts, driven by attribute then
value, or the reverse index, from entity to entity, is value first.

So when I talk about these indexes, both in memory and on disk, it is
important to note that these are covering indexes.  So a covering
index is an index that includes all the information.  So they are
really effectively sorts of the entire data set.  Like, in each index
is all of the information.  Each index has all four parts.  They are
not indexes in the sense of being pointers into something else.  They
are complete data sets, sorted different ways.

[Time 0:44:43]

```
slide title: Storage

+ Log of tx asserts/retracts (in tree)
+ Various covering indexes (trees)
+ Storage requirements
  + Data segment values (K->V)
  + atoms (consistent read)
  + pods (conditional put)
```

In storage, it is a similar kind of thing.  We do have logs, right?
So you are going to keep track of everything that happened.  It will
be a queryable thing that is concrete.  We will see the details of
what constitutes process, but it is those assertions and retractions
are logged.  And then the same thing.  It is these covering indexes.

What is sort of neat about breaking this apart like this is that you
start to have the notion of: there is a bunch of jobs a database does,
and one process does not need to do all those jobs.  Databases
traditionally handled transactions, and did indexing, and answered
queries, and managed storage.  There is really no reason for that.
That co-location is actually all a secondary effect of the fact that
they had a place orientation.  In other words, there was no place you
could go to get an answer to a question except the keeper of the
place, unless you went through elaborate mechanisms to make multiple
places, you know, replicas that actually did all the same work at the
same time.

So what we require of a storage subsystem is that it just be able to
store the data segments of the indexes.  And so you could use any key
value store as a storage for a database that is implemented this way.

In addition, there are a couple of trickier parts, right?  So for
instance, we saw on the first picture of the epochal time model, there
was identity and then values, right?  So those identities actually
transition from value to value.  They are in fact the only mutable
thing in a system that does this, right?  So Clojure has refs, Erlang
has actors, Haskell has refs also, right?  Those are the things that
can change.  What gets put in them are immutable, right, but they can
change.

So when you want to use a storage to do this job, you are going to be
putting index segments in.  They are immutable, but the storage itself
has to support conditional put, in order to make atomic transitions
from one state to the next, in other words, to do the identity part of
the job.

OK, now we can put this all together in the bigger picture.  So what
actually is a database?

[Time 0:46:58]

```
slide title: What's in a DB Value?

[ Image of a box, "db atom", that holds a table, "db value", whose
  rows point to other boxes.  The box is labeled Identity, and the
  table is labeled Value. ]

db atom
  db value
    live          --> Memory index (live window), a tree
    index         --> Storage-backed index
    history
    nextT
    asOfT
    sinceT
    Lucene index  --> Hierarchical Cache
    live Lucene

Storage-backed index
  EAVT   --> Roots --> Hierarchical Cache
  AEVT   --> Roots --> Hierarchical Cache
  VeAET  --> Roots --> Hierarchical Cache
  t

Storage --> Hierarchical Cache
```
![0:46:58 What's in a DB Value?](DatabaseAsAValue/whats-in-a-db-value.jpg)

What does a database value look like when you start doing this?
Datomic happens to be implemented in Clojure, but you can put in any
construct here that you want, right?  So it could be a Haskell ref.
This happens to be one of the Clojure reference types.  There is a
reference type that is the identity.  In other words, the database, as
of right now.  Inside it, this is a structure here, which is
immutable, which points to other things.  And that is the value,
right?

So this is immutable, and everything over here is immutable.  This box
that goes from one structure to the next to the next is the only
mutable thing in the entire system.  You can build an entire database
with one mutable ref.  One.

I mean, the point was made in the prior talk.  You do not need much
state.  Guess what?  You need a fantastically small amount of state,
really, mutable state.

So we have the structure.  I am not going to talk about all the
pieces, but here are the two segments, right?  There is this memory
index, which is a persistent tree in memory.  There are actually
several of them, one for each of those different sorts, right?  And
then there is a pointer to a communications infrastructure that lets
you interact with storage, where these index segments that are stored
durably are kept, and they are all immutable.

So there is a bunch of roots there, and there is a cache, right?  And
when you hit the cache and you get a cache failure, you are actually
going to get I/O.  So this is a really interesting thing, right?  We
have what feels to be an immutable value, that accessing it does I/O.
Hmm.  I mean, it definitely feels like a value to the program.  I will
leave it as an exercise to the type systems to find the monad that
will let this work, because I do not see it.

But in any case, what happens is, it feels like you have the entire
database in memory, but you do not.  What you have is a communications
path that will let you get any part of the database that you want.
But because the database has leverage, right, it is organized, it
itself is a tree, it means that you can efficiently grab anything that
you do not already have, because exponents are working on our behalf.

And so we can also do this caching, which is also critical, right?
Once your database segments are immutable, do you have to go to a
single canonic place for them?  No.  You can copy them around anywhere
you want.  That is a beautiful thing.  We already know it is a
beautiful thing.  Where do we do that all the time?  On the web.  That
is right.  We are way, way, way ahead of our databases here.  We need
to catch up.

[Time 0:49:48]

```
slide title: Index Storage

[ Image of a tree.  A table of roots points to an index root, which
  points to directories, which point to segments, which are kept in
  the storage service. ]

  T  | EAVT | AEVT | VeAET | AVET | Lucene
  42 |  |   |      |       |      |
        v
  Index Root of key->dir
        |
        v
  dirs
        |
        v
  segs (Sorted Datoms)
        |
        v
  Storage Service
```
![0:49:48 Index Storage](DatabaseAsAValue/index-storage.jpg)

So in storage, this is what any particular index looks like, right?
There is a set of roots to the various sorts.  Then any particular
index is just a three-level tree.  There is a root that points to a
bunch of directories, each of which have a bunch of segments that they
point to, and those segments just store datoms, sorted.

So it is a simple tree on disk.  When you merge indexes, some of these
leaves will become invalid, and there will be new replacement leaves.
Maybe there will be replacement directory entries, and there will
definitely be a replacement root.  So making a new index means keeping
all the stuff on disk, putting some new stuff on disk that points to a
lot of the old stuff.  And then the old stuff needs to get collected,
so you have to keep track of it.

Those segments are what gets put in storage.  So individual facts do
not get put in storage.  Entire segments get put in storage.  So this
system uses a key value store like a database uses a file system, to
store blocks of index structure, not individual facts.

[Time 0:50:53]

```
slide title: Process

+ Assert/retract can't express transformation
+ Transaction function:
  (f db & args) -> tx-data
+ tx-data: assert|retract|(tx-fn args...)
+ Expand/splice until all assert/retracts
```

I talked a little bit about process, right?  I said you could boil all
process down to assertions and retractions, but you know that is
insufficient, right?  I can not add $10 to your bank account by merely
asserting your bank account is bigger, right?  Because that would be
potentially a race condition, if somebody else was trying to do the
same thing at the same time.

So how do we do that?  It ends up that, well, one model for doing that
is something called a transaction function, which is a function of the
database itself and some arguments, that results in some transaction
data, where transaction data is either an assertion or assertions,
retractions, and other transaction functions.

With this, you can now build a model that can represent any process,
any process transformation.  You are either asserting something,
retracting something, or you are doing some composite operation, which
is a function of the database coming in, that returns new transaction
data on the way out.

So a transaction actually looks like: assert, assert, retract, assert,
call this transaction function, assert, retract, assert.  And what
happens is that these transaction functions will get called until they
no longer produce transaction functions.  In other words, so they
bottom out on assertions.

[Time 0:52:04]

```
slide title: Process Expansion

[ Image of three rows of boxes, where + is an assertion and - is a
  retraction.  Arrows go from foo to bar and baz, and from bar and baz
  to the assertions and retractions they produce. ]

| + | + | - | foo | - | + | + |

| + | + | - | bar | baz | - | + | + |

| + | + | - | + | + | + | - | + | - | + | + | ... |
```
![0:52:04 Process Expansion](DatabaseAsAValue/process-expansion.jpg)

And that looks like this.  So you may have a transaction with some
assertions, retractions, and a call to the transaction function foo.
During the transaction, foo will be called.  It will be passed the
database and whatever inputs it was given.  It may produce two new
transaction function calls.  They will in turn be called.  Eventually,
all transaction functions will bottom out in assertions and
retractions.  And this is what happened, right?  This is the process.

If you want to keep track of the high-level requests somewhere, you
could do that, but I think you should do that as independent data.  In
other words, "this was produced because somebody sold something", as
opposed to storing "somebody sold something" as the only thing in your
database.  Because what that means today and what it means next week
are different.

And the other nice thing about this is, you do not need to recreate a
point in time by replaying all of prior history.  You have every point
in time immediately accessible.

[Time 0:53:01]

```
slide title: Transactor

+ Accepts transactions
  + Expands, applies, logs, broadcasts
+ Periodic indexing, in background
+ Indexing creates garbage
  + Storage GC
```

So we saw a couple of other components there on the diagram.  The
transactor basically just applies the transactions, right?  It does
that expansion.  It puts it in the log, and it will broadcast that
change, right?  Because we have reified process, we can send process
as a message.  We can say, "this is what happened."  Anybody who
cares, this is what happened to the database.  Somebody just now did
this.

Because this is something we can talk about, as opposed to
"somebody just issued this transaction script".  Imagine if I sent you
that message.  What are you going to do with it?  "Somebody just
applied this script to the database."  I just sent it to you.  What
can you do with that?  Nothing, right?  You can not do anything with
it.  But if I said, "here are the new facts and retractions that
happened as a result of somebody doing something", you could say, "oh,
look, some of this matters to me", right?

Now, the transactor indexes in the background, and indexing itself
creates garbage, as I said.  So you do need some notion of storage
garbage collection, but it can not be root tracking based, right,
because we do not know what processes are using the past.  The good
thing, though, is the past is in the new present.  So at some point you can just say, "look, if you still want to consume the past,
you can do so, but you have to base it off the current root, because I
am going to get rid of the old roots once a week", say.

[Time 0:54:28]

```
slide title: Peers

+ Peers directly access storage service
+ Have own query engine
+ Have live mem index and merging
+ Two-tier cache
  + Segments (on/off heap)
  + Datoms w/object values (on heap)
```

You also saw the peer in the prior diagram.  Again, I am not really
talking about the architecture here, and more of the features, but
what is neat about it is that is an independent process that has its
own query engine, right?  Do we need to co-locate query with anybody
in particular?  No.  Everybody has access to the information.  It is
all immutable.  Anybody that wants to issue a query can issue a query,
if they have access to the storage.

So the critical thing is detaching storage so it is accessible from
third parties, and then you can have third parties that do their own
queries.  And they can do this job -- the only requirement is that
they have this live memory index, and the ability to merge that and
storage.  So the transactor will propagate to peers.  Peers keep their
own memory index.  They can access storage directly, which means they
have the recipe to merge those two things and answer questions.  They
also do extensive caching.

[Time 0:55:23]

```
slide title: DB Simplicity

+ Epochal state
  + Coordination only for process
+ Same query, same results
  + stable bases
+ Transactions well defined
  + Functional accretion
```

So, this model dramatically simplifies databases, right?  We now have
that epochal model that I showed you before.  We have reduced the
amount of coordination.  In the past, what did we have to coordinate?
We had to coordinate writes and reads, right?  You could not issue a
wild flying read on a database and have anything consistent happen,
which means there is coordination associated with that.  I do not care
if you are using MVCC or whatever inside to reduce the overhead of it,
it is still there.  It is still coordination.

And, you know, research has shown recently, the research behind Volt,
right, showed that that coordination has huge costs.  Huge costs.  You
are much better off serializing activity.  But if you had to do that
for reads, you would really be crippled.

Now we have the ability to get stable bases, right?  We can say, "I
want to manipulate this database", and as long as I have that value,
and as long as I have dereferenced that ref, and I have that value, I
can hang on to that all day.  I can issue 100 queries over 10 hours,
and nothing about my answers will change.  I have a stable basis.  The
same query, the same result.  All the benefits we heard about
functional programming start to apply to the database itself.

In addition, transactions are well-defined now.  We know what they
are.  They are a function of the database that causes it to accrete
novelty in the forms of facts.  You can say that in one sentence, and
there is nothing about it that is confusing.  I do not know, maybe it
is confusing.  But it would not be confusing if you kept saying it
over and over again.  It does not have a lot of related "oh, but"
stuff, right?  Like "read committed" does, and "serializable".  Very,
very difficult concepts, those are.

[Time 0:57:08]

```
slide title: Other Benefits

+ Communicable, recoverable basis
+ Freedom to relocate/scale storage, query
+ Time travel - db.asOf, db.since, db.asIf
  + Queries comparing times
+ Process events
```

Other benefits we get.  That basis that we can have, if we said,
"dereference the connection and give me the value".  That is great.
What if I want that same value next week?  You can get it.  What if I
want to tell you about that value?  "Ooh, I just issued this report,
and something seems screwy.  Go check it out."  I can now communicate
that to you.  I can say, "the database as of transaction 567 looked
messed up to me.  Can you please run your advanced analytics on it and
see what is wrong?"  And that is not going to disappear during that
conversation.  It is not going to disappear on you if you do not get
around to doing that analysis job until next week, right?  It is a
communicable, recoverable basis.  That is huge.

We also saw in the architecture diagram, we can now move stuff around,
right?  When you start programming with values, you get a high degree
of relocatability, which as an architectural premise is a big
advantage, right?  When you talk about scaling queries, you want to
add more things that issue queries.  Is that straightforward?  Sure,
definitely.  You want to make storage parallelizable, and use one of
these cool new distributed acorn-hiding key value stores.  You can do
that, right, as storage.  Because they work great for that.  They
really do have tremendous value in doing what they do, which is: given
a key, give me the stuff.  They can do that scalably, and they can do
that elastically.  So that is great.  We can leverage that.

You can do time travel.  I want to see the database as of last week,
as of last month, since last Tuesday.  Those are all incredibly
straightforward things to do.  Like, literally, you can say in
Datomic, `db.asOf` last Tuesday.  However you say "last Tuesday" as a
date in your language.  So that is a big deal.

In addition, querying the database, the same database, against itself
at a prior point in time.  How much of analytics, how much of business
decision-making process does that?  A huge amount.  But if you are
using a database that is a place, where everything that happened before
has been overwritten, you have to reimpose that, right?  You have to
manage time yourself.  You have to put all that stuff back in
yourself.

And you saw that we can get these events, this event style process,
triggers, automatically.  We can build it in.

[Time 0:59:29]

```
slide title: The Database as a Value

+ Dramatically less complex
+ More powerful
+ More scalable
+ Better information model
```

So I will contend that the database as a value is dramatically less
complex than any other approach, especially any approach that involves
places.  It is more powerful.  It is more scalable, because we can
relocate things and start leveraging scalability techniques we have in
those areas.  And as I will talk about on Wednesday, it is also the
source of a much better information model.

And thanks for your time.

[Time 0:59:54]

```
slide title: Thanks for Listening!

[ Image of the Datomic logo ]
```
