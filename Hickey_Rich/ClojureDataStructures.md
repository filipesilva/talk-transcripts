# Clojure Data Structures

* **Speaker: Rich Hickey**
* **Date: 2008**
* **Video: Part 1: [https://www.youtube.com/watch?v=ketJlzX-254](https://www.youtube.com/watch?v=ketJlzX-254) Part 2: [https://www.youtube.com/watch?v=sp2Zv7KFQQ0](https://www.youtube.com/watch?v=sp2Zv7KFQQ0)**


[Time 0:00:00]

Okay.  So I am going to talk about the very basics, which can be
subtly not basic when you look at the details behind them.  But I am
really going to try to presume nothing, and talk about first
principles.  You may know a lot of it, or you may be surprised that
some of the things you presumed were not true.

[Time 0:00:30]

Before I dig in.  So we are going to talk about data structures today,
and the core data structures built into Clojure.  But the first step
prior to data structures is just to understand the reader a little
bit.

[Time 0:00:43]
```
user=> 1
1
user=> 42
42
user=> "fred"
"fred"
user=> \2
\2
user=> \a
\a
user=> :kw
:kw
```

Everybody, I think, has heard the term REPL, right?  You are used to
typing in things like 1, and you get back 1.  And 42, you get 42.  And
we can type in strings.  And what is happening at the REPL is what the
acronym stands for: Read, Eval, Print.  The first part of which is
read.  And the critical part of Clojure is that the reader can process
text, and returns data structures.

The next step in the REPL is the E, which is Eval, which is the
compiler kicking in, and evaluating whatever that data structure was.
But the key point to remember is that the reader is an independent
thing that reads data structures in.  When you say: give me the next
thing from read, you are going to get a data structure back.  You are
not going to get characters, or a line, or a string, or anything like
that.  You are going to get the next object read.

[Time 0:01:43]

So there are certain kinds of objects the reader knows how to read.
We have seen a number here, and a string.  This last guy is a
character.  That is the character a.  And there is a couple of other
atomic things like that, like symbols, keywords.  So that is a
keyword.  It begins with the colon.  So those things are all atomic.

And for the most part, the ones I just showed you there -- numbers,
strings, characters, and keywords -- they all evaluate to themselves.
So the difference between read and eval you do not see, because what
the reader read in is what the evaluator returns.  So they are the
same.  But there are things that the evaluator tries to interpret.
One of those things is a symbol.

[Time 0:02:39]
```
user=> a
java.lang.Exception: Unable to resolve symbol: a in this context
```

So if I just type in a here, we get an error, because symbols, and
lists in particular, are treated specially by the evaluator.  And so
one of the things the evaluator does with a is it tries to figure out
what a stands for.  In other words, it treats symbols as the names of
things, and it tries to find out what they name.

[Time 0:03:05]
```
user=> [1 2 3]
[1 2 3]
```

Similarly, there are some composite literals, like vectors.  So if we
use square brackets, and type something in square brackets, we get a
vector, which is a little bit like an adjustable length array.  Or
most similar, I would say, to an array list, but very much not exactly
the same.  And we will talk in more detail about that.

[Time 0:03:36]
```
user=> (1 2 3)
java.lang.ClassCastException: clojure.lang.FixNum
```

But the thing I want to point out here is that if I say 1, 2, 3 in
parentheses, that denotes a list.  And lists are treated specially
also by the evaluator.  In fact, when it sees a list, it thinks: this
is something I am going to call.

Okay, so what was read by the reader was a list of the numbers 1, 2,
and 3.  And when the evaluator sees the list, it tries to call it.
And so in this case, it is trying to call 1.  And 1 is not a function,
and it is not a functional thing.  So that is yielding an error.

[Time 0:04:12]
```
user=> {:a 1 :b 2}
{:a 1, :b 2}
```

The third kind of thing, or another kind of thing, the third kind of
composite thing the reader knows how to read, is a map.  And
particularly, this is a literal hash map.  This goes in the curly
braces, and it consists of key value, key value pairs.  When the
compiler reads the curly braces, it reads in a literal map.  Map is
kind of an abstraction.  Again, I am going to dig into these types in
a second.  But the kind of map you get from a literal is a hash map.

[Audience member: Rich, you are going to elaborate later on on the
keywords also?]

[Time 0:05:00]

Totally.  I am going to go into depth.  I just want to make sure we
all understand what is happening in the reader.  So when I read this
literal map, the compiler saw the keyword a, the number 1, the keyword
b, the number 2, and said: I will make a hash table, essentially, a
hash map, where a will map to 1, and b will map to 2.  The keywords.

[Time 0:05:24]
```
user=> {a 1 b 2}
java.lang.Exception: Unable to resolve symbol: a in this context
```

However, the same evaluation rules apply.  So if I say a 1 b 2, now it
is a map of what?  It is a map of symbols to numbers.  Okay, but we
know something about symbols, right?  What does the evaluator try to
do with symbols?  It is going to try to figure out what they denotate,
right?  And we have not set up a and b to mean anything yet.  So this
will also fail.  In other words, it is trying to read a as, well, I do
not want to say variable, but as the name of something, and figure out
what it names.  And it does not name anything yet.

[Time 0:06:03]
```
user=> [a b c]
java.lang.Exception: Unable to resolve symbol: a in this context
```

So that will evaluate similarly if I try to make a list of, I mean, a
vector of a, b, and c.  While they are read in as a vector of three
symbols, the evaluator then tries to make a vector of what those three
symbols mean.  And since they do not mean anything yet, we get this
problem.

[Time 0:06:24]
```
user=> (def a 1)
#<Var: user/a>
user=> (def b 2)
#<Var: user/b>
user=> (def c 3)
#<Var: user/c>
user=> [a b c]
[1 2 3]
```

If we were to define some meanings, to assign some values to these
names, like this -- and we will talk about `def` in a little while --
we have now set up meanings for a, b, and c.  So now when the
evaluator tries to evaluate this list of three symbols, it is going to
have things that those symbols mean.  And it will actually return a
vector of the three things, the three values.

So that is the difference between reading and evaluation.  Okay?  What
was read in was a vector of three symbols.  What the evaluation of
that produced was a vector of, in this case, three numbers, because
that is what those symbols stood for.

[Time 0:07:11]

So a key thing to remember, distinguishing keywords and symbols, is
that symbols get evaluated, and keywords always stand for themselves.

Everybody okay so far?

It is a very important part of Clojure that it uses a reader, that the
language is not defined in terms of some grammar, and that there is a
lexer that interprets characters and they mean special things.  The
evaluator evaluates data structures, and the reader reads data
structures.  You can use the reader a la carte in your own program to
read data in, just like you would use an XML parser.  But the
beautiful thing about the reader reading Clojure data structures is
you get that for free.  And it ends up you can build a language like
Clojure that is defined in terms of data structures, and not in terms
of character strings and character interpretation.

[Time 0:08:15]

So let us talk a little bit more about those data structures.  In lieu
of having any kind of slides prepared, I figured what I would do would
be go through the site as just a launch off point for topics, the data
structures part, and sort of fill in the blanks, because this is very
terse.

[Time 0:08:28]
```
web page title: Data Structures | Clojure
http://clojure.sourceforge.net/reference/data_structures.html

Data Structures

Clojure has a rich set of data structures. They share a set of
properties:

+ They are immutable
+ They are read-able
+ They support proper value equality semantics in their
  implementation of equals
+ In addition, the collections:
  + Are manipulated via interfaces.
  + Support sequencing
  + Support persistent manipulation.
  + Support metadata
  + Implement java.lang.Iterable
  + Implement the non-optional (read-only) portion of
    java.util.Collection
```

It is a reference.  Things are said, I would hope, with a lot of
precision, but often not with a lot of prose and supportive
description.  So what I hope to do today is describe some things, and
answer any questions you might have.

So Clojure is built on a pretty rich set of data structures.
Certainly compared to Lisps traditionally, it is a lot richer.  I
think that Python and Ruby have brought the notion of in-language data
structures to the forefront.  Probably JavaScript started that trend.

[Time 0:09:13]

But Clojure's data structures are pretty unique, particularly on point
one, which is that they are immutable.  You know, I said a vector is
sort of like an extensible array.  It is, except for the fact that no
particular vector can ever be changed.  Similarly, no symbol can be
changed, no keyword can be changed, no number can be changed, no list
can be changed, no map can be changed.  None of the core Clojure data
structures can be changed.  Now, there are lots of contexts in which
it may feel like you are changing things.  But that is never true of
Clojure data structures.  So they are immutable.

[Time 0:10:00]

As we just saw, a bunch of them are readable.  That means that the
reader has direct support for interpreting a set of characters as a
data structure, and yielding that data structure.

Because they are immutable, the Clojure data structures support what I
would call proper equality semantics.  And by proper equality, I mean
if you want to compare if two numbers are equal, like say you had two
variables in a traditional language, A and B, and you asked if they
were equal, and they both had the number 42 in them, you would say 42
is equal to 42 is definitely true.  And you would never be worried,
for instance, that 42 could be changed, and that for some reason it
could no longer be equal to another 42 somewhere, because the number
itself changed.  Numbers do not change.  You think of numbers as
values.

[Time 0:10:58]

Similarly, in Java at least, strings are immutable.  So you treat
strings like values, even though they are a reference type.  They do
not change.  And if you compare any two strings, they are going to
compare either equal or unequal, forever and ever, based upon their
values.

And it ends up that there is a proper way to think about equality.
And that is, if things are values that can not change, they can be
compared by value.  And the results of the comparison can never
differ.  But if things are mutable, then they should never be compared
by value.  Because if you were to compare two things that were
mutable, let us say a poorly written date object in some language,
where you could change parts of the date object, you really can not
treat date objects in a language like that as values.  Because you
could compare two date objects at one point in your program and get a
certain result, and compare those same two date objects in another
part of your program and get a different result, because they could be
changed.

[Time 0:12:03]

So proper equality means, if it is a reference type that is mutable,
equality should be based around: is it identity?  Are they the same
object?  If they are, they are equal.  If they are not, they should
never be considered equal.  But a lot of libraries and a lot of
languages do not do that well.  They allow you to define equality for
your own types.  You can make mutable objects that have defined equals
as a value comparison.  And that is, in my opinion, broken.

Proper equality means you compare the values only on immutable things.
But because even these rich data structures like vectors and maps are
immutable in Clojure, you can compare them by value.  And all the
comparisons done in Clojure are by value.

[Time 0:12:49]

They are also very optimized.  So you may be concerned: whoa, what
happens if I have two huge things, and I see if they are equals?  That
is an optimized thing.  The hash values are cached, and various tricks
are used to make sure that that is really efficient.

Under the hood, there is a bunch of things about the data structures
that I think are important.  One is that they are manipulated via
interfaces, which means that even though you see literals for maps and
vectors, they represent particular instances of logical abstractions.
There is a logical abstraction that corresponds to map, which is
basically an associative data structure, mapping keys to values.

[Time 0:13:35]

Now, there is lots of ways to implement map.  You can implement map as
a hash table.  You can implement map as a red black tree, right?  You
can implement map kind of naively, just using an array of key value,
key value, which would not have good performance, but it could still
behave like a map.

When you see the functions that manipulate these data structures, you
have to remember that they can manipulate the abstractions, and they
are defined in terms of the abstractions, not the concrete data
structure types.  So anything that manipulates any map manipulates all
maps.  Anything that manipulates any vector type manipulates all
vector types.  And we will see that as we move forward.

[Time 0:14:20]

The other thing about the data structures is they support sequencing.
A huge part of the Clojure library is the sequence set of functions,
which manipulate logical sequences of items.  And it ends up you can
take most data structures, and figure out a way to represent what is
in them as a sequence of things.  And all the composite Clojure data
structures support sequencing.  You can walk through the values in a
list.  Of course, that is pretty straightforward, because a list
really is a sequence.  But you can walk through the values in a
vector.  You can also walk through the values in a map, where each
value will be a key value pair.  And you have seen iterators, which
are a little bit similar, in other languages perhaps.  But the
sequencing abstraction is much stronger than the iterator abstraction,
as we will see later.

[Time 0:15:21]

They support metadata, which we probably will not get into today too
much, depending on how fast I can start moving.

They are all iterable.  That is a means of getting back to Java,
right?  There are some Java APIs that would like to see iterable
things.  And all the Clojure composite data structures are iterable.
So if you have an API that says: I want an iterable whatever, you get
that.

In addition, all of the composite collections in Clojure implement
`java.util.Collection`, the read-only part of that.  The non-read-only
part of `java.util.Collection` is actually defined by the authors of
the Java collection library as being optional.  And so Clojure
completely corresponds to that.  In other words, it opts out of the
write part of the collection API, and fully implements the read part.
So if you are in a situation where you have a Java API that requires a
collection, you can directly use a Clojure vector, for instance,
because it is an implementation of `java.util.Collection`, which
really helps in interoperability.  A lot of APIs take collections, or
iterables.

[Time 0:16:32]
```
nil

nil is a possible value of any data type in Clojure (since primitives
are always boxed). nil has the same value as Java null. The Clojure
conditional system is based around nil and false, with nil and false
representing the values of logical falsity in conditional tests -
anything else is logical truth. In addition, nil is used as the
end-of-sequence sentinel value in the sequence protocol.
```

All right, into the actual meat of it.  The first data structure is
not really a data structure at all.  It is the thing we use to
represent no data structure.  And that is `nil`.  I am going to talk
about it from first principles, and just say: in Clojure, nil means
nothing.  It means the absence of anything.  And you can use nil
pretty much anywhere you need something to show that you do not have
anything.

Because all Clojure numbers are boxed, you can pass nil to any
function that is expecting a number.  It does not mean the function is
going to do something useful with it.  But it is not a distinct,
incompatible type with numbers, for instance, which has a lot of
value.  If you want to make a data structure that might have the
number 42 in it, or it might have no number in it, you could put nil
there, because there is no distinction between primitives.

[Time 0:17:30]

In terms of mapping to Java, nil is the same as Java null.  So if you
get nulls back from Java APIs, they may print as nil.  It is the same
thing.  Nil and null are the same.  I use nil because that is a Lisp
tradition.  It is a little bit shorter, and I think it is a richer
notion than null.

An important thing to know about nil the value is that the Clojure
conditionals, right, `if` and everything built on top of `if`, look
for two things really: nil and false, which I will talk about in a
minute.  If a conditional sees nil or false, it says false, logically
false.  If it sees anything else, it is logically true.

[Time 0:18:31]

Traditionally, in Common Lisp, nil meant the same thing as we would
normally use for false, and it did not have a separate notion.
Clojure has a separate notion of false strictly to ease
interoperability with Java APIs that return booleans.  Because it
ended up that translating them to and from nil is something you can
not do symmetrically.

Anybody have any questions about logical truth?  I bet you have all
stumbled over that.

[Time 0:19:04]

Nil has another key use in Clojure, which is that all of the sequence
functions, which basically iterate through things, need to indicate
when there is nothing more to iterate through.  And they indicate that
by returning nil.

I do not think, given you have not had a lot of Lisp background, that
you would be confused about it.  But in Common Lisp, it is a problem
that nil and the empty list are sort of the same thing.  And people,
especially coming from Scheme for some reason, really get tripped up
by that.  Nil means nothing.  It is not an empty anything.  It is not
anything.  That is a good way to think about it.

[Time 0:19:51]
```
Nums

All Clojure numbers are derived from clojure.lang.Num, which in turn
is derived from java.lang.Number. There are 4 types:

+ FixNum
  Represent integer values that fit in 32 bits. When arithmetic
  involving FixNums exceeds their capacity, they automatically become
  BigNums.
+ BigNum
  Represent integers of arbitrary precision.
+ DoubleNum
  Correspond to Java's double.
+ RatioNum
  Represents a ratio between integers. Division of integers that can't
  be reduced to an integer yields a ratio, i.e. 22/7 = 22/7, rather
  than a floating point value.

Any numeric operation involving DoubleNums yields a DoubleNum.
```

I am going to go through numbers pretty quickly.  Essentially, there
are small and large integers.  The main thing that you want to
understand is that there is a transition from one to the other, and it
is automatic.

[Time 0:20:02]
```
user=> (* 10000 10000)
100000000
user=> (* 10000 100000000)
1000000000000
user=> (* 10000000000000000000 100000000)
1000000000000000000000000000
```

So if I say -- when would I wrap?  How many zeros have I got?  10,000,
10,000.  That is only 10 million.  We need much bigger numbers.

There is no limit to the size an integer can grow.  If you start with
small integers, and you keep multiplying them or manipulating them,
and they eventually transition out of the ability to be represented in
32 bits, there is an automatic transition to using big integer
internally.  Which means that none of your integer math is ever going
to fail.  At least, would fail in terms of the mathematician's notion
of fail, which is to produce some bogus number that is not really the
answer.

[Time 0:21:01]

On the other hand, if you have gotten used to the wrapping nature of
arithmetic in Java or C, or the C-derived languages, you are in for a
surprise, because it does not wrap.  Integer manipulation does not
wrap in Clojure.  It grows arbitrarily large.  And you would be
surprised.  I thought: oh, whoever really needs this?  And I have had
several cases where it saved me, that it just did the right thing,
where it would have silently overflowed and wrapped, particularly if
you are doing big math things.

So there are fixnums, which is sort of an internal detail.  It just
means they are efficiently representing small integers.  And bignums
represent larger integers.

[Time 0:21:47]
```
user=> 1.2
1.2
```

There are double precision floats, and it is sort of the same syntax
you get from Java.  That is a float.

[Time 0:21:57]
```
user=> 22/7
22/7
```

An interesting data type you probably have not seen, other than in
Lisp, is a ratio.  Essentially, what a ratio is is the ratio between
two integers.  We know that we can not represent that number precisely
with floating point.  And what ends up happening in Clojure is that
when you say 22 divided by 7, you get 22 divided by 7.  It is a ratio,
and it maintains those two integers inside it.  So it is a composite
number that knows that.

[Time 0:22:32]
```
user=> 21/7
3
```

If you put in something that is divisible, like 21/7, it will figure
out that it can represent that as an integer, and it will no longer be
a ratio.  It will transmute into being an integer.  But if it can not
be reduced, it remains a ratio, rather than having a reduction in
precision by turning into a float, for instance.

[Audience member: Is it an integer, or is it a rational number?  22
over 7?  Or 3?]

[Audience member: Well, what if you did 20 over 5, or 5 over 20?]

[Time 0:23:10]
```
user=> 5/20
1/4
```

Okay, let us do it.  20 over 5, what do you think is going to happen?
5 over 20.  5 over 20 is going to be what?  Guesses?  All right, we
have 0.4, 0.5, 0.25, 5 over 20, 5 over 20.  So nobody is right yet.

Okay?  It is not the same thing as 0.25, though.  Because once you
have 0.25, you have a floating point number, which means if you
interact with another number, you are going to be contaminated.

[Audience member: So it is going to reduce it to the lowest common
denominator?]

That is correct.

[Audience member: Wow.  So now what if you want to use this with the
floating point number?]

[Time 0:24:03]
```
user=> (* 5/20 4)
1
user=> (* 5/20 4.0)
1.0
```

As soon as you interoperate with the floating point number, you end up
in floating point land.  Okay, so if I say times, let us say 5/20ths,
let us do 4, right?  If I do this, I end up with 1.  If I do that, I
end up with 1.0.

[Audience member: And if you use pi?]

[Time 0:24:32]
```
user=> (* 5/20 (. Math PI))
0.7853981633974483
```

Pi is already a double, right?  So as soon as you interoperate with a
double, you are into doubles.  Everything turns into doubles.  All
your ratios are lost.  On the other hand, if you stay with ratios, you
end up with ratios.

[Time 0:24:59]
```
user=> (* 22/7 3)
66/7
user=> (/ (* 22/7 3) 3)
22/7
```

So if I multiply 22/7 by 3, and then divide it by 3, I do not lose
anything.  Okay?  If I start doing this as floating point, I am going
to start fudging fast.  Even something as simple as 1/3, it is an
infinite number.  Whereas you can use 1/3, it is a perfectly valid
value.  And you can interoperate with 1/3, other ratios, and any
integers, and never lose anything.  It will grow to arbitrary
complexity internally in order to represent the rational number
correctly.  And it will reduce at any point that it can.

It is really cool to be able to do that.

[Audience member: inaudible question]

No, you do not have to do that.

[Audience member: Is that ratio number a Java class?]

No, that is Clojure.

[Audience member: Clojure.]

[Time 0:26:01]

Yeah.  It is very cool.  If you ever needed to really know that you
were using one-third in your program, you can use one-third in your
program, and that is going to do the right thing.

[Audience member: Great.]

As long as you do not interoperate with a double.  As soon as you do
that, as the last sentence here says, you end up with doubles.

[Time 0:26:19]
```
(+ nums*)
Returns the sum of nums. (+) returns 0.

(- num subs*)
If no subs are supplied, returns the negation of num, else subtracts
the subs from num and returns the result.

(* nums*)
Returns the product of nums. (*) returns 1.

(/ numerator denominators*)
If no denominators are supplied, returns 1/numerator, else returns
numerator divided by all of the denominators.
```

I am going to go quickly through numbers, because it is pretty
straightforward.  But there are some interesting things to note.
First of all, things like plus and minus and multiplication and
division, you are typically used to being binary operations.  They are
not in Clojure.  They are n-ary, or variadic, operations.

[Time 0:26:41]
```
user=> (+)
0
user=> (*)
1
```

And they go pretty low.  Like we can say plus nothing, which is zero.
And we can say times nothing, and that is one.  There are good reasons
for those values.

[Time 0:26:54]
```
user=> (* 2)
2
user=> (+ 3)
3
user=> (+ 1 2 3)
6
```

You can also use them in a unary fashion, in which case nothing
particularly interesting happens.  But you can also use them
variadically.  You can take an arbitrary number of arguments, for most
of the math stuff.  So you have to remember that, because it is quite
convenient, and it can yield compact equations.

[Time 0:27:28]
```
(quot numerator denominator)
(rem numerator denominator)
(== nums+)
(< nums+)
(<= nums+)
(> nums+)
(>= nums+)
(min nums+)
(max nums+)
(inc num)
(dec num)
(zero? num)
(pos? num)
(neg? num)
(bit-and x y)
(bit-or x y)
(bit-xor x y)
```

And you have all your typical operations: quotient, remainder,
comparisons.  Also note, these take one or more, more being as many as
you want.

[Time 0:27:41]
```
user=> (< 4 5 6)
true
user=> (< 4 5 3)
false
```

And so, for instance, less than 4 5 6 is true, but less than 4 5 3 is
not.  So we will check for that relationship across the set.  Again,
probably not something you are used to doing.

And there are basic things like `min` and `max`.  Again, they take
more than two arguments.  They take n arguments.  Very convenient,
especially min and max.

[Time 0:28:08]

`inc` and `dec` are just quickie: one greater than what you passed me,
and one less than what you passed me.  They are more efficient than
plus one the number, and minus one the number.  So use them.  Also, I
think they are more descriptive of what you are trying to do.  So you
want to use them in favor of plus one and minus one.

Zero, positive, negative.  Test for zeroness, positiveness, and
negativeness of a number.  Again, zero in particular is faster than
equal zero.  So you want to use it.  And also, again, I think it
documents things better.

There is bit manipulation stuff.  And that is pretty much it for
numbers.

[Time 0:28:50]

In addition, you still have `java.lang.Math`, and all the operations
in it, for manipulating floating point values, and getting sines and
cosines, and all that good kind of stuff.  Those things do not need to
be built into Clojure, and so they are not.

[Time 0:29:09]
```
Strings
Clojure strings are Java Strings.

Characters
Clojure characters are Java Characters.

Keywords
Keywords are symbolic identifiers that evaluate to themselves. They
provide very fast equality tests. Like Symbols, they have names and
optional namespaces, both of which are strings. The leading ':' is not
part of the namespace or name. Keywords implement IFn, for invoke() of
one argument, which they expect to be a map, in which they look
themselves up, i.e. keywords are functions of maps.
```

Strings.  We saw a string is delimited by double quotes, right?
"fred" is a string literal.  Clojure strings are Java strings.  Okay?
Any Java string function works directly.  There is no layer.  There is
nothing in between.  There is no wrapper.  They are of type Java
string.  As such, they are immutable.  Also, all the methods of string
are available on Clojure strings.

Clojure characters are Java characters.  That is the capital C
Character.  That is the object, the boxed version of character.  And
as such, again, they support all the operations of character, you
know, is alpha, and those various character functions.  They are not
the same as the Java char primitive.  But they are boxed, and they are
also efficiently cached.

[Time 0:30:13]

Finally, we have keywords.  And, well, I guess besides ratios, so far
we have not seen any particularly unique types.  But when we get into
symbols and keywords, and the collections, we are going to see types
that are unlike ones you have seen before.

Keywords are symbolic identifiers that evaluate to themselves.  And it
ends up that there is a tremendous amount of utility to having a data
type in a language that just means itself.  An analogy you might make
would be to enumerations in other languages, where an enumerated value
is just a name that is a value.  It is distinct from other values.

[Time 0:30:57]
```
user=> :foo
:foo
user=> :were
:were
```

And in particular, in the case of Clojure, keywords are that.  You
write them by leading with a colon.  You will notice you will never
get an error doing this, in terms of: I can not find it.  Because
there is no it to find.  It means itself.

They are also extremely efficient from a comparison standpoint.  In
particular, any two keywords that have the same spelling, the same
name, are the same object.  Okay, that is a really important thing.
That is different from strings, for instance.  Strings are immutable,
and strings are reference types.  But you could have two strings foo,
and they could be different objects.

[Audience member: Is it like a string intern?]

It is kind of like that.

[Time 0:31:50]
```
user=> (identical? "foo" "foo")
false
user=> (= "foo" "foo")
true
user=> (identical? "foo" "foo")
false
```

Let us just see if we can make this happen.  So there is a Clojure
function called `identical?`, which tests if two things are the same
object.  Okay, so here is two strings that have the same value, right?
If I say equal foo foo -- equal is the equality I just talked about
before, value equality -- that is true.  But identical foo foo is
false.

[Time 0:32:21]
```
user=> (= :foo :foo)
true
user=> (identical? :foo :foo)
true
```

On the other hand, equal the foo keywords, that is true, because they
have the same value.  They mean themselves.  But if I try to do
identical, that is also true.  That is a promise of the keywords, that
any two keywords with the same name are the same object.  That, again,
is an extremely powerful thing.

[Audience member: Is it like a string intern?]

[Time 0:32:56]

It is a little bit.  And in fact, Java guarantees that string literals
that appear in your program, any two instances of the same string
literal, will be interned, and will be the same object.  And you can
write programs that take advantage of that fact, to use those string
literals as extremely fast identity comparison keys.  It ends up very
few applications do that, but it is a clever thing to be able to do.
In Clojure, that whole concept is made first class.  Keywords are for
that purpose.  They exist for that.  They exist as identifiers, and
they exist to be extremely fast comparison keys.

[Time 0:33:37]

The comparison that is used by equal for keywords is identical.  In
other words, it just sees: are they the same reference?  Because you
can not create two keywords that have the same name and are different
objects.  So internally, there is a kind of interning system that goes
on.  It ends up you never need to say identical, because the equals
comparison for keywords is the same.  So it does the fast compare for
keywords.

So they are values that have identity comparison.  They are fast.  And
I recommend their use as keys in maps, for both of those reasons.
They represent themselves, and they support fast comparison.

[Audience member: Now, I can have a map that has foo as its key, and
then something else as its value, correct?]

[Time 0:34:25]

Absolutely.

[Audience member: And that value could be foo string?]

It could be foo string, or it could be foo the keyword.  I mean,
keywords are objects and values just like anything else.  And all
Clojure things can be keys, for instance.

[Audience member: Well, back to the original thing.  I set foo keyword
to foo string.  Now I do identical foo keyword and foo string.  What
do I get as an answer?]

There is no such thing as setting foo the keyword.

[Audience member: In other words, I extract the value that is
associated with the foo keyword.]

You are talking about in a map.

[Audience member: Right, in a map.  I extract that.  Can I then
compare that to the foo string itself, to find out if they are the
same?]

[Time 0:35:08]
```
user=> (def m {:foo "a"})
#<Var: user/m>
user=> m
{:foo "a"}
```

I am trying to figure that out.  So we want to say foo -- let us just
see what we are saying, what you want.  You want to say foo has the
value of the string foo?

[Audience member: Well, yeah.  Make it, I do not care.]

Let us call it a, so it is not too confusing.  And I am going to put
this in something so we can talk about it.  We are going to say: this
is our map m.  Okay?  And we can look at m, and it says that.  And the
question is?

[Audience member: Now what I want to do is extract a from m, and then
compare it to a.]

So you want to see if they are equal?

[Audience member: Yeah.]

Well, any two a strings will be equal.

[Audience member: Well, no, but I want to see it extracted using the
reference foo.]

[Time 0:35:50]
```
user=> (= (:foo m) "a")
true
```

Okay.  So we want to say foo of m.  Keywords are functions of maps.  I
will talk about that more in a minute.  Okay?  So I want to say: is
the value at key foo of m equal to the string a?  That is what that
says.  Okay?  And it is.

[Audience member: Okay.  Thank you.]

[Time 0:36:12]

All right.  So that is keywords.  Again, I guess the most common thing
to think about are enumerators.  But enumerators usually are sort of
dressing on integers, which they are not here.  There is no other
value associated with this.  The name is the value.

[Audience member: Is there a way to extract the name without the
colon?]

[Time 0:36:37]
```
user=> (name :foo)
"foo"
```

Yes, there is.  And that would be `name`.  Okay?  The name of foo is
foo.

[Audience member: With no colon.]

It is itself.  The value of a keyword is itself.  There is nothing in
it.

[Audience member: The value of foo in m then would just be like this.
If I printed just this out, I would get a?]

Yes, you would.  Right?  Because there are two things.  There is the
keyword foo, and a.

[Audience member: Right.  And the key that maps --]

We will talk more about maps in a minute, and hopefully that will
become clearer.

[Time 0:37:13]
```
Symbols

Symbols are identifiers that are normally used to refer to something
else. They can be used in program forms to refer to function
parameters, let bindings, class names and global vars. They have names
and optional namespaces, both of which are strings. Symbols can have
metadata.
```

Symbols are also identifiers, but here, typically symbols are used to
refer to something else.  Again, like I said, the evaluator presumes
that if it finds a symbol, it is going to try to find the associated
value.  But under the hood, symbols are objects.  They have names like
keywords.  And when the reader reads, it reads in things that are
symbol objects.  So if you say foo with no quotes and no colon or
anything else, that is going to be the symbol.  Not a string, not a
keyword, but a symbol.  So it is yet another type of thing.

Usually you name functions with symbols.  You can create local names
inside functions to refer to things, to values that you reuse over and
over.  So local variables can be named with symbols.

[Time 0:38:13]
```
user=> foo/bar
java.lang.Exception: No such namespace: foo
```

I have not shown you on keywords, but both symbols and keywords
support namespaces.  And so essentially, a symbol and a keyword are
really two-part names.  There is the thing before the slash, and the
thing after the slash, if there is a slash.

Oh, that was not --

[Time 0:38:41]
```
user=> w
java.lang.Exception: Unable to resolve symbol: w in this context
user=> 'w
w
```

I should talk about quote.  So we have talked about saying -- well, I
already defined a.  If I say w, which I have not defined, I get this
error.  If I want to suppress the evaluation of w, in other words, I
want the symbol w, I do not want the evaluator to keep looking for
more meaning, you can quote it.

[Time 0:39:02]
```
user=> (quote w)
w
```

So that single quote like that is shorthand for the word quote.  And
when I say that, I get back actually the symbol w, and not any other
meaning.  It is the same as if I said this: `(quote w)`.  Quote is a
special operator in Clojure.  It tells the evaluator: do not evaluate
this thing, just return it.  So in this case, the reader read w, the
symbol, and quote tells the evaluator: just return it, do not try to
figure out what it means.  So when I say quote w, I can get the symbol
w.

[Time 0:39:45]
```
user=> 'foo/bar
foo/bar
```

So now I can talk about foo/bar without getting an exception, which is
to quote it, to say: I want to talk about the symbol foo/bar.  And it
prints the same way, foo/bar.  And what it is is a two-part thing.

[Time 0:40:01]
```
user=> (name 'foo/bar)
"bar"
user=> (namespace 'foo/bar)
"foo"
user=> (namespace 'bar)
nil
```

Also, this `name` function works on symbols.  And the name of this is
bar.  There is also a namespace part, which is foo.  So inside
symbols, there are actually two slots, one for the name, and one for
the namespace.  If you do not use a slash and anything preceding it,
there is no namespace.  So if I just said bar by itself, this is a
different symbol, and has no namespace.

[Audience member: Could you have multiple levels on this?]

No, you can not.  There is a namespace and a name.  You can start
using dashes if you want to get fancier.

[Time 0:40:49]

Anybody have any questions on symbols?  They are definitely different.
But it is a big part of what composes a program.  If we look at
Clojure source code, we see lists of symbols, mostly.  That is a lot
of what a program is from a data structure standpoint.  A lot of what
the compiler sees are lists of symbols, and it figures out what they
mean.  But it also means that because symbols are objects, and we can
create them, and we can create lists and everything else, we can make
programs in Clojure by manipulating data structures.

[Time 0:41:24]
```
(gensym prefix?)
Returns a new symbol with a unique name. If a prefix string is
supplied, the name is prefix__# where # is some unique number. If
prefix is not supplied, the prefix is "G".

user=> (gensym)
G__787
```

Okay.  There is a function for symbols called `gensym`.  It just
returns a new, randomly -- not randomly -- a new generated symbol
with a unique name.  Sometimes you will need this when you are trying
to write code that writes code.  You need: I need a unique name, I
mean a new symbol that no one has used before.  You can call gensym
and get that.

[Time 0:41:49]
```
user=> (gensym "id__")
id__788
```

If you want to give it a prefix that is useful, like it has some
meaning to you, like: I am allocating names to stand for IDs, you can
pass the prefix in, and you will get a symbol whose name begins with
that prefix, and then it has got a number attached to it.  And the
type of this thing is symbol.  The type of the thing it returns is
symbol.

[Above here, the time points are within the Part 1 video.  Below here,
they are within the Part 2 video, which is why they start over again
at time 0:00:00]

[Time 0:00:00]
```
Collections

All of the Clojure collections are immutable and persistent. In
particular, the Clojure collections support efficient creation of
'modified' versions, by utilizing structural sharing, and make all of
their performance bound guarantees for persistent use. The collections
are efficient and inherently thread-safe. Collections are represented
by abstractions, and there may be one or more concrete realizations.
In particular, since 'modification' operations yield new collections,
the new collection might not have the same concrete type as the source
collection, but will have the same logical (interface) type. All the
collections support these functions:
```

All right, now we are on to the good stuff.  The collections.  As I
mentioned before, all the collections are immutable.  That means that
nothing in them can change.  And of course, the first thing, first
pang you usually get when you are faced with that sentence, and you
think about Clojure, is: well, what if I need to change part of it?
Will I have to copy the whole thing?  And the answer there is no.

[Time 0:00:28]

In addition to being immutable, Clojure collections are persistent.
And persistence means that under the hood, they are implemented in a
way such that when you want to create a modified version of a
collection, that can be done, and still meet all of the performance
guarantees of the collection.  In particular, it means that most of
the modifications are constant, or near constant, time for hash maps
and vectors, and logarithmic time for trees.  So it is not a full
copy.  It is not anything remotely near that.

So typically, when we want a collection that is just like another
collection, but slightly changed, we get a new value.  And it shares a
lot of structure with the old value.  And it can do that because
neither of the two values can ever be changed.  So you can share quite
freely.

[Time 0:01:32]

And that is what that whole other paragraph says.  I mean, it allows
the efficient creation of modified versions.  Because everything is
immutable, it is inherently thread safe.  You can freely, without
thinking twice, reference any of the Clojure data structures from
multiple threads, and nothing bad can happen to you.  It simply can
not happen to you, because they can not change.

In addition, it is wickedly efficient to do that, to work that way.
Because a lot of the data structures internally are also not just
promising immutability to the user, but actually are immutable in
their implementation, the Java compiler and the HotSpot runtime can
optimize them quite extensively.  So they are pretty fast.

[Time 0:02:24]

The second big part about the collections, as I started to talk about
before, is that they are represented by abstractions.  That means that
you can not get too attached to the relationship between a particular
collection, as described here, and a particular implementation of it.

For instance, I will talk about maps a lot.  There are a lot of
different kinds of maps in Clojure.  There are tree maps, array maps,
structure maps, hash maps, all of which provide the same interface and
can be manipulated the same way, but have different behavioral
characteristics, mostly in performance or sortability.

So that is a big deal.  It means that when you write code to an
abstraction, either to the list abstraction, the sequence abstraction,
the map abstraction, or the vector abstraction, that code will work
with anything that implements that abstraction.  And if you write code
that works with a tree map, it works with a sorted map without any
change.  And it will work with future maps that I have not thought of,
that you may need to write in order to do something specific for a
particular application.

[Time 0:03:39]

That is a big deal.  That is a big deal, because there is a lot of
syntax built into Clojure that makes it convenient to talk about and
interact with these data structures, that is decoupled from their
particular implementations.

[Time 0:03:58]
```
(count coll)
Returns the number of items in the collection. (count nil) returns 0.

(conj coll item)
Conj[oin]. Returns a new collection with the item 'added'. (conj nil
item) returns (item). The 'addition' may happen at different 'places'
depending on the concrete type.

(seq coll)
Sequence. Returns a new ISeq on the collection. If the collection is
empty, returns nil. (seq nil) returns nil. seq also works on native
Java arrays (of reference types) and any objects that implement
Iterable.
```

All right.  So collections form a hierarchy.  There is a root to all
the Clojure collections.  It is called `IPersistentCollection`.  And
it defines three functions, which are reflected in the three functions
you see here.

Every collection can respond to `count`, which is a count of how many
items are in it.  That number can be zero.  In addition, as you will
see here, count of nil is defined.  In fact, many operations are
defined on nil, as opposed to throwing a null pointer exception.  It
ends up, it might take you a little while to see the utility of that.
You would say: oh, I would prefer to know I had nothing.  But there
are lots of cases where your code can be significantly smaller if you
leverage that value.  And as long as you know how that is going to
behave, you can use it.  So you just have to accept that I have
decided that is a good idea, and know and understand how it works, and
then you can use it.  Or be careful of it, whichever you may consider.
But it is not inherently wrong for count of nil to not fail in some
way.  It has a defined behavior.

[Time 0:05:22]

The next guy is `conj`, C-O-N-J.  If you have not programmed in Lisp,
you will not necessarily recognize the pun associated with that, and
the name Clojure in general, which is a substitution of J for S.  But
it ends up that `cons` is a classic Lisp function, and it meant to add
something to the front end of a list.  And what I have done is created
an abstraction of that.  And I have called it something different so
people would not get confused, conj.  And it does have a word behind
it, which is conjoin.  And that is very much what it means.  It means
to add a thing to something else.

[Time 0:06:09]

The cool thing about defining something like conj at the top level of
this hierarchy means that you have an abstract way to add something to
any kind of collection.  It is the same function, conjoin.  Now, of
course, it does not really add something to a collection, because we
said you can not change any collections.  What it does is it returns a
new version of the collection with the thing added.  Where it goes
depends on the kind of collection.  Lists will conjoin at the front.
Vectors will conjoin at the end.  Maps will conjoin by adding that key
value to the map.

[Time 0:06:54]
```
user=> (a b c)
java.lang.ClassCastException: clojure.lang.FixNum
user=> a
1
```

So why do we not look at that a little bit?  So we have seen how to do
the three kinds of literals.  One of the tricks with literal lists is
they must be quoted.  Because we saw how if we say a b c in a list,
the compiler is going to try to interpret the first thing in the list
as an operation, and to treat the entire list as a call.  So we have
defined a, right?  We have defined it before as 1.  I think it is
still 1.  But 1 still is not a function.  And so this is still not a
valid function call.

[Time 0:07:29]
```
user=> '(a b c)
(a b c)
```

So if we want to talk about a list without evaluating it, without the
compiler treating it as a function call, we have to quote it.  In
general, you will be doing not very much of this.  It used to be the
case in Lisp you had to do a lot of quoted lists, because lists were
your only data structure.  So when you wanted to have a list of values
that was not interpreted, or evaluated, you had to quote it.  Now, I
would prefer vectors in most cases.  But I just want to show you what
conjoin does in these three cases.

So this is a list of -- what is it going to yield when we press enter?

[Audience member: a b c list.]

[Time 0:08:06]

a b c, or 1 2 3?

[Audience member: a b c.]

a b c.  Okay?  Nothing is evaluated.  We are quoting the list.  The
list, when it was read, was a list of three symbols.  So when we quote
it, we get a list of three symbols.  None of the contents of the list
are evaluated.  It is not just a quoted list.  It is not just an
unevaluated list.  In other words, it is not just saying: suppress the
evaluation of the list.  It is saying: suppress the evaluation of the
entire form.

[Time 0:08:36]
```
user=> (conj '(a b c) :x)
(:x a b c)
```

So we have a list of a b c.  So if we conj onto that -- conj always
takes the collection first.  And we are going to put, let us call it
x.  We are going to put a keyword on.

It is saying a couple of things.  First of all, all of the data
structures are heterogeneous.  That means that they can hold a variety
of types.  They are not locked down to a particular type.  So this
list so far only has symbols in it, but I could add numbers to it, or
other objects, or really anything I want.  So we are going to conjoin
the keyword x to this list, and because it is a list, it goes at the
front.

[Time 0:09:23]
```
user=> (def lst '(a b c))
#<Var: user/lst>
user=> lst
(a b c)
user=> (conj lst :x)
(:x a b c)
user=> lst
(a b c)
```

I probably should have put that list in something.  Let us put it in
`lst`.  So now lst is that list of a b c.  And I can easily say
conjoin to list x again.  Should be the same result.  But the big
point here is that nothing has happened to lst in this process.  Okay?
When you say conjoin, you get a new list.  The other list is sitting
around intact.

It ends up lists are implemented as singly linked lists, right?  And
conj conjoins on the front.  So it creates a new node, and has the
rest pointer of that node point to the existing list.  Which means
that the tail of this list is exactly the same list as lst.

[Time 0:10:20]
```
user=> (identical? (rest (conj lst :x)) lst)
true
```

How could we find that out with what you have seen already?  What do
we want to know?  What do we want to know is identical?  We want to
make our call, right?  But we do not want this whole list.  What part
of it do we want?

[Audience member: The rest.]

The rest of the list.  We have not talked about sequences, but we want
the rest of the list, which would be not the first thing, but the
things after it.  So is the rest of this list the same as what?

Now, this is not just the same as: is it the same value?  This is the
same as: is it the same object?  And it ends up it is.  So the tail of
this thing is list.  And it can be, because since neither could be
changed, they can share structure.  So it is not like the whole list
is copied.  In fact, none of the list is copied.  One new node, singly
linked list node, which is a two-slot data structure, is created with
x in it, and the rest of it points to the other.  So that is how
persistence is done for lists.  It is pretty easy to understand, and
that is very traditional Lisp.  And it is a very valuable thing,
sharing structure like that, and having it be persistent.

[Time 0:11:47]
```
user=> (def vec [1 2 3])
#<Var: user/vec>
user=> vec
[1 2 3]
user=> (conj vec 4)
[1 2 3 4]
```

But now let us move to something a little bit more interesting.  Let
us get a vector in play.  So we have our vector, `vec`.  Okay, this is
a vector of three numbers.  Similarly, we can conjoin onto vec, and we
will add 4.  As I said before, that goes at the end.

Unlike lists, where there is a simple way for me to describe how it
works, which is: that is a singly linked list, and the node points to
the rest of the thing, persistent vectors are extremely tricky.  And
it took me a long time to come up with efficient implementations of
persistent vectors and hash tables.  They are extremely rare things.
Like, you will not see them anywhere else.  But they are a very
important part of Clojure working the way it does.  Because once you
have them, you can write programs that do what real programs do, which
is need to look things up in near constant time.  Most programs I have
written have needed hash tables.  I do not see how you can really do
without that.  But having it be persistent is particularly powerful,
which means you can incrementally modify hash tables, make undo and
redo stacks of hash tables and vectors.

[Time 0:13:05]
```
user=> vec
[1 2 3]
```

So this vector is intact, as we see.  We did not change the original.
But there will not be any identical trick with this.  There is shared
structure underneath the hood, but the structure of a persistent
vector is a complex thing we could talk for an hour about just by
itself.  It actually does use a tree under the hood, with a 32-way
branching strategy, based around hash tries.  Trees, they are called.

So you have to take my word for it that it is efficient.  And it is
efficient.  It is not quite constant time.  It is actually log 32 to
the N.  But log 32 is an extremely narrowing factor.  In other words,
log 32 of whatever, a million, is not very much.  And 4 billion is
only 6, right?  Not even 5 and a half.  No, 6.  It is 6.  So as a
branching factor, it is so small you can almost treat it like a
constant factor.

[Time 0:14:18]

So vectors and hash tables have what I call near constant lookup
characteristics.  You can treat them like you treat vectors and hash
tables in languages you are familiar with, except they have this
miraculous property, which is that they are immutable and persistent.
In particular, like changing one thing at the end also has that near
constant time property.

All right, that is vector.  Any question on vectors?

One of the neat things about a vector is, unlike a list -- getting at
the last thing in a list is expensive.  It is a linear time thing to
go all the way through.  And certainly vectors, you have a presumption
that getting at any piece of it is efficient.  And that is the case,
getting at any part, the first, second, third, not just the end.  In
other words, not just at the end you are adding to.  Both ends are
fast.

[Time 0:15:18]
```
user=> (def m {:a 1 :b 2})
#<Var: user/m>
user=> m
{:a 1, :b 2}
user=> (conj m {:c 3 :d 4})
{:c 3, :a 1, :d 4, :b 2}
```

Finally, we have map.  We will put it in something.  Typically with
maps, we do not use conj very much.  We use associate, `assoc`, much
more often, because we usually are talking about the keys and values
independently.  But it ends up that conj is defined on maps, and it is
defined as adding a map to a map.

[Time 0:16:03]

So we can conj onto m another map, just like that.  Again, this is not
something you do that often, but it is there mostly to keep things
uniform.  In addition, you can conj map entries onto maps, and that
will work.  So when you sequence through a map, you get a sequence of
map entries, which are like key value pairs, and those can be conjed
onto a map as well.

[Audience member: And the order that they show up, is that based on
the hash value of the keyword?]

Well, now you are seeing the hash nature of the literal maps.  Okay?
So literal maps are hash maps, which means they do not have
predictable printing or iteration or sequencing order, because they
are hashed internally.

[Audience member: Is there such a thing as a sorted map?]

Sure is.

[Audience member: Rich, you already talked about commas being white
space?]

[Time 0:17:02]
```
user=> ,
2
2
user=> { 1 2 3 4}
{1 2, 3 4}
```

Oh, no, I did not.  Look at that.  There is commas in my map.  I did
not write them when I put it in, did I?  And yet here they are.
Commas are white space.  They do not mean anything.  You can put them
in the middle of your data structures if you like.  If they help you
read them, go for it.  Typically, I find myself not writing them very
much, but appreciating the fact that they print like this.
Especially, you know, key value, key value is pretty straightforward,
but if you had a map that was number, number, number, number, it is
handy in larger lists.  It can be tricky to see how it gets delimited
without them.  But by all means, feel free to use it.  And yes, commas
are white space.

[Time 0:17:53]
```
user=> (def sm (sorted-map :a 1 :b 2))
#<Var: user/sm>
user=> sm
{:a 1, :b 2}
user=> (conj sm {:c 3 :d 4})
{:a 1, :b 2, :c 3, :d 4}
```

So we started to talk about sorted map.  Let us make one.  You have to
use a function call to get a sorted map.  But it takes as arguments
the same key value, key value as the literal does.  Now, the trick
here is that it is going to be sorted by key.  And so that will print
out in order.  Now, m printed out in order too.  So let us go back to
the conj call.  And we will do sm as the target, the same two other
guys, which we saw scramble around in the hash map.  That will not
happen here.  Okay?  The sorted map will maintain sort order.

[Time 0:18:36]

Sorted maps can be created -- by default, they presume the keys
implement `Comparable`, which is a Java interface for things that can
be compared to each other.  But you can supply a sorted map with a
comparator, in which case that will be used to compare the items.  And
that way you can get things sorted by internal keys, or in reverse
order, or whatever.

[Audience member: If you conj onto the map again, with c with a
different value, is it just like a regular approach?]

[Time 0:19:14]
```
user=> (conj sm {:b 5 :c 3 :d 4})
{:a 1, :b 5, :c 3, :d 4}
user=> sm
{:a 1, :b 2}
```

Yes.  So what if the value was already there, is the question.  What
if m already had a b, which it does, and I am going to say b is 5?  It
will replace the value that is already there.  Right?  So conjing onto
a map means associating those keys with those values.  And associate
is a replacing thing.  Of course, nothing has really happened to sm.
b is still 2 there.  But in this new value we created by conjing these
two things together, the value that has been added is the one that
wins.

[Time 0:19:49]

Okay.  All right, we jumped a little bit ahead.  Well, so that is
conjing.  So we saw conjing on lists goes at the front.  Vectors, goes
at the end.  Maps, associates the key and values of the conj thing
into the original guy.

The other big function supported by all collections is `seq`, short
for sequence.  What this does is, based around the collection type, it
returns something that implements the sequence interface.  Okay?  That
is different from the collection itself being a sequence.  Some
collections are sequences, like lists are sequences.  Other
collections, like vectors, are not sequences.  They are sequential,
but they are not the same thing as a sequence.  And maps pretty much
do not even look at all like sequences.  But no matter what kind of
collection you have, you can call seq on it and get something that is
a sequence, that lets you see the contents of the collection in a
sequential manner.

[Time 0:20:55]
```
user=> (seq lst)
(a b c)
user=> (identical? (seq lst) lst)
true
```

So let us just look at that.  We have our three guys now.  If we seq
-- what did I call the first thing?  lst -- we get that.  One of the
interesting things about seq on lists is that lists are their own
sequence.

[Time 0:21:25]
```
user=> (seq vec)
(1 2 3)
user=> vec
[1 2 3]
user=> (seq vec)
(1 2 3)
```

That is not true of the other collection types.  We can get a sequence
of the items in a vector.  And you will notice how these sequences are
printing.  They print like what?  Lists, right?  vec is that, and seq
vec prints that way.  So when you see parenthesis-delimited lists, it
does not mean anything more than it is a sequence, when it prints.

[Time 0:22:00]
```
user=> (seq m)
(<:a 1> <:b 2>)
user=> <:a 1>
java.lang.Exception: ReaderError:(88,1) Invalid token: <:a
java.lang.Exception: ReaderError:(89,1) Invalid number: 1>
user=> m
{:a 1, :b 2}
```

Because sequences -- oh, I want to -- and what is the sequence of the
map?  You see the little pairs in there.  It is a sequence of -- those
things are map entries.  But that syntax you see there is not
readable.  In other words, I can not type in a 1 and have anything
useful happen.  Okay?  That is just a printing thing, and that is an
asymmetry in printing and reading.  But it does not matter, because
usually you print maps like that, which is a readable thing.

[Time 0:22:45]
```
Lists (IPersistentList)

Lists are collections. They implement the ISeq interface directly.
count is O(1). conj puts the item at the front of the list. In
addition, lists support the functions:

(list items*)
Creates a new list containing the items.

(list* items* seq)
Creates a new list containing the items prepended to seq.

(peek list)
Same as first. Returns the first item in the list. If the list is
empty, returns nil.

(pop list)
Returns a new list without the first item. If the list is empty,
throws an exception. Note - not the same as rest.
```

All right, we saw a little bit about lists.  They are collections, as
I showed or proved before.  They implement `ISeq` directly.  In other
words, when we ask for the seq of a list, we got itself, because it
does not need to do any work.  It directly implements the sequencing
interface.

Count is theta of 1.  That is an interesting property.  So a real
list, which you either can create using quote, or by saying `list` and
passing the items, is a data structure that maintains the count
efficiently.  That is not typical of singly linked lists, where
usually you have to go through and count them all.  So usually it is
big O N.  Conj puts it at the front, as we saw.

[Time 0:23:36]
```
user=> (list* 1 2 3 [4 5 6])
(1 2 3 4 5 6)
```

So `list` creates one.  `list*` creates a list given individual items
and another list, and puts those items at the front.  You want to see
that?

Now, it said seq there, did it not?  So I am going to put in a vector
at the end, because a vector can be turned into a seq.  And so it
connects the first guys to the last guy.  The last guy must be a
sequence, or something that can turn into a sequence.

[Audience member: What is the difference between that and apply list?]

[Time 0:24:20]

Apply list.  If I say apply list, 1 2 3, and then 4 5 6.  Not much.

[Audience member: Okay.  I am just curious.]

It is shorter.

[Audience member: Yeah.]

And it is a common operation.

[Audience member: Yeah.  No, okay.]

But we have not talked about `apply`, which is an advanced kind of a
thing.

Peek.  For lists, `peek` is the same as `first`.  But `peek` and `pop`
are part of a stack protocol that is supported by both lists and
vectors, which is kind of really neat.  Let us try it.

[Time 0:25:00]
```
user=> (peek '(1 2 3))
1
user=> (pop '(1 2 3))
(2 3)
```

We peek at 1 2 3, we get the first guy.  We pop, we get the rest.  Of
course, there is `first` and `rest` for this.  But if you were using a
list as a stack, this would be more intuitive to read than using first
and rest that way.  But the cool thing is, these work on vectors.

[Time 0:25:34]
```
user=> (peek [1 2 3])
3
user=> (pop [1 2 3])
[1 2]
```

What do you think this returns?  Come on.

[Audience member: 1?]

[Audience member: 3.]

3.  Why?  Because that is the open end on a vector, right?  That is
what we can push stuff onto.  When we conj stuff on, it goes on the
end.  But also cool is that.

So you can treat lists as stacks on the front end, and vectors as
stacks on the back end.  What is the difference?

[Time 0:26:14]
```
user=> (seq [1 2 3])
(1 2 3)
```

The iteration order of both is the same, right?  We saw seq.  Oh, did
we do seq yet of vectors?  Yeah, we did.  Right?  It does not go 3 2
1, right?  It goes 1 2 3.  So these are different characteristics.
You can take advantage of the fact that you can treat both as stacks.
But vectors have the same, relative to its stack, which is on one end,
it enumerates from the other end.  Whereas a list will push and pop
from the same end it enumerates from.

And the nice thing is you can switch between these two in an algorithm
that uses stacks, and not have to change anything, if you have used
peek and pop.

[Audience member: So if we say first 1 2 3, would it be 1 or 3?]

[Time 0:27:05]

First of what?

[Audience member: Of the vector there.]

Well, we have not talked about first yet, but what do you think?

[Audience member: I think it would be 3.]

[Audience member: I was hoping for 1.]

```
user=> (first [1 2 3])
1
```

I hope it is 1.  I think the first thing in 1 2 3 is 1.  Right?
Because `first` manipulates the sequence of items in the vector.  And
the sequence, as we saw, is 1 2 3.  Okay?  First is about sequences.

[Time 0:27:29]
```
user=> (rest [1 2 3])
(2 3)
user=> (rest [1])
nil
user=> []
[]
```

And we could talk about that.  So let us just skip quickly.  What is a
sequence?  A sequence is something that supports only two functions.
The first is first, which returns the first thing in the sequence.
The second function is rest, which returns the rest of the things in
the sequence.

Really, the only other things to know are the fact that if there is no
more things, rest returns nil.  In particular, it does not return
that.  It does not empty out the collection.  It is a sequence on it,
and when there is no more things, there is no more sequence.  So when
there is nothing more, rest returns nil.

[Time 0:28:14]
```
user=> (first nil)
nil
user=> (rest nil)
nil
```

In addition, first and rest are defined for nil.  What do you think
they return?

[Audience member: Nil.]

The only reasonable thing.  And again, take my word for it, this is
better than them throwing exceptions.

[Time 0:28:33]
```
Vectors (IPersistentVector)

Vectors are collections. They are sequences of values indexed by
contiguous integers. Vectors support O(log32 N) access to items by
index. count is O(1). conj puts the item at the end of the vector.
Vectors also support rseq, which returns the items in reverse order.
Vectors implement IFn, for invoke() of one argument, which they
presume is an index and look up in themselves as if by nth, i.e.
vectors are functions of their indices. In addition, vectors support
the functions:

(vector items*)
Creates a new vector containing the items.

(assoc vector index val)
Assoc[iate]. Returns a new vector that contains val at index. Note -
index must be <= (count vector).

(get vector index)
(nth vector index)
Returns the value at the index. get returns nil if index out of
bounds, nth throws an exception. nth also works for Java arrays, and,
in O(n) time, for sequences.

(peek vector)
Returns the last item in the vector. If the vector is empty, returns
nil.

(pop vector)
Returns a new vector without the last item. If the vector is empty,
throws an exception.

(rseq vector)
Returns a seq of the items in the vector in reverse order.

(subvec vector start end?)
Returns a persistent vector of the items in vector from start
(inclusive) to end (exclusive). If end is not supplied, defaults to
(count vector). This operation is O(1) and very fast, as the resulting
vector shares structure with the original and no trimming is done.
```

Okay, so let us dig into vectors a little bit.  They are collections.
I say that only to imply they support count, seq, and what?  Conj,
right?  All the three main functions.  Count is big O 1.

[Time 0:28:56]
```
user=> (rseq [1 2 3])
(3 2 1)
```

One of the neat things about vectors is they support `rseq`.  What do
you think that does?  Oops.  rseq 1 2 3.  Okay?  It does not reverse
the items in the vector.  The vector is what it was.  But it also can
provide this sequence in a hurry, this reverse order sequence.
Whereas reversing a list takes all the time it takes to touch every
item in the list, getting a reverse version of a sequence of a vector
is constant time.  That is something that you could leverage in your
programs, when you are aware of it.

[Time 0:29:44]

We saw a literal constructor for vectors, with the square brackets.
In addition, there is a function called `vector`.  And there is a
functional way to create all of these things, because you are not
going to create them all from literals.  A lot of times you are going
to have data, or construct data, and then need to make a vector from
it.  And it just takes a list of the items, and makes a vector out of
them.

Here now we start seeing a portion of the interface of associative
things.  It ends up that a vector is associative much the same way a
map is.  Right?  What are the keys of a vector?

The indexes, right?  The indices in a vector are the keys.  And so
because of that, Clojure unifies that, so that you can manipulate
vectors and maps similarly, by treating a vector as a map of numbers
to values.

[Time 0:30:46]
```
user=> (assoc [1 2 3] 1 5)
[1 5 3]
user=> (assoc [1 2 3] 2 5)
[1 2 5]
```

So you can call `assoc` on a vector.  One of the things that is
important is that the index be in bounds.  Right?  assoc takes an
associative thing, and it associates a key with a value.  Okay?  So we
can use it on a vector, because the vector is an associative thing.
We have associated item number 1, which is the second item, because we
count from 0, with 5.  It is a cool property of vectors.

[Time 0:31:27]
```
user=> (assoc [1 2 3] 13 5)
java.lang.IndexOutOfBoundsException
```

And of course, the key has to be in range.  I said we can go 13
here, and boom, index out of bounds.  Right?  We can not create gaps
in our vector.

[Time 0:31:38]
```
user=> (assoc [1 2 3] 3 5)
[1 2 3 5]
```

But we can do one interesting thing, and useful thing, with vectors,
which is: where is 3, index 3, 0-based, in this vector?  Where is it?
It is after.  It is outside.  But it is outside by how much?  One.  It
is just one after.  This is okay.  Okay?  So you can associate to
just at the end of a vector, in order to grow it.

Why would you do this?  Well, again, depending on the algorithm you
are using, you may want to not care whether it is a map or a vector.
And if people know that you are doing that, they know they could grow
it by passing in incrementing numbers.  So it is a powerful and useful
thing to be able to do.  So you can associate with an index that is
equal to the length of the vector, and it will add to the vector by
doing that.  Okay?

[Time 0:32:38]
```
user=> (get [1 2 3] 4)
nil
user=> (get [1 2 3] 1)
2
```

Get.  `get` is the associative call.  It returns the value at the
vector at that index.  But like the associative interface -- the
associative interface says if you call get and the key is not found,
you get nil.  And sure enough, that key is out of range, I get nil.
That key is in range, I get the value.

`nth` is similar.  It takes a vector and an index.  But nth is just
for vectors, and constant time integer indexed things.  It happens to
also work for Java arrays, for instance, and strings.  It even works
on sequences.

[Time 0:33:27]
```
user=> (get [1 2 3] 4)
nil
user=> (nth [1 2 3] 4)
java.lang.IndexOutOfBoundsException
```

But the main point about it here is, there is get, there is nth.  nth
is the guy to use if you want to do index checking, if you would
rather get an exception than nils.  And again, depending on the kind
of algorithm you are using, sometimes you just want to know: is it in
range, yes or no?  In which case returning nil is fine.  Other times
you really want to make sure you do not accidentally go outside, and
get nils by accident.

These are, like I said, near constant time operations.  So vectors are
fast.  Peek and pop we talked about already, right?  They work on the
end of a vector.  Popping an empty vector throws an exception.  That
is important to know.

[Time 0:34:20]
```
user=> (subvec [1 2 3 4 5] 2 4)
[3 4]
```

And the other cool thing about vectors is that they support really
fast subvector operations.  So given a vector, and a start inclusive
and end point exclusive indexes, you will get a subvector.  It shares
structure with the original vector.  This vector could be enormous.
This thing is a constant time, instantaneous operation.  `subvec`
returns a little structure that implements the interface of vector,
but leaves all the data in the original vector.  So it copies nothing.

[Audience member: Would a vector of a string be a bunch of
characters?]

[Time 0:35:14]

A vector of a string?  Well, a string is not a vector.

[Audience member: Well, I am just thinking it would be like a vector
of characters.]

A string?

[Audience member: Yeah.  How could you get that into it, to do
substring operations?  If the first argument of subvec was a string,
what would it return?]

Nothing good.  It is not a vector.  String is not a vector.

[Audience member: Quote S, quote T, quote R, quote I, quote N, quote
G.]

Well, you want a vector of the characters in a string.

[Audience member: Right.  Okay.  So do you call vector on string?]

[Time 0:35:49]
```
user=> (apply vector (seq "fred"))
[\f \r \e \d]
user=> (subvec (apply vector (seq "fred")) 1 2)
[\r]
```

[Audience member: On a vector of characters that basically is a
string.  All right, then you do subvec, acts like substring.]

If you wanted.  Strings have substring, and some other efficient
things.  They already do this efficiently.  So I do not know if there
is a tremendous advantage.  But that is how you do it.

All right.  We have not talked about apply yet.

[Audience member: Do you have to use apply?]

Well, `vector` will put the whole string into the vector as one
element, because a string is a value.  So you first have to take the
string apart into its constituent characters.  Then you are going to
have a list of things.  And apply takes a function, and takes that
list of things, and makes it as if it is the argument list to the
function call.  That is jumping ahead a little bit.

[Time 0:36:50]

So it is an important thing to remember that you have an extremely
fast subvector, and you can take advantage of that.  You can almost
use vectors as if they were, you know -- like, you can do windowing
things extremely quickly, with no copying.  And I would not hesitate
at all to do that.  Like if you had 10 million things, and you needed
a thousand item window, you could subvec and move up by one, by one,
by one, by one, by one.  That would be lightning to do.

And the resulting subvector is a vector.  It implements the complete
interface of vector.  So it is a good example of the fact that it
shares the structure.  But that also implies there is at least two
implementations of vector under the hood, right?  Because there is the
real vector, and the subvector thing is obviously some different type
that does a shared structure, and mapping through to this other thing.
You do not need to know or care.  A subvector is as good as a vector
in every respect.

[Time 0:37:50]
```
Maps (IPersistentMap)

Map keys to values. Two different map types are provided - hashed and
sorted. Hash maps require keys that correctly support hashCode and
equals. Sorted maps require keys that implement Comparable, or an
instance of Comparator. Hash maps provide faster access O(log32 N) vs
O(logN), but sorted maps are, well, sorted. count is O(1). conj
expects another (possibly single entry) map as the item, and returns a
new map which is the old map plus the entries from the new, which may
overwrite entries of the old. seq returns a sequence of map entries,
which are key/value pairs. Sorted map also supports rseq, which
returns the entries in reverse order. Maps implement IFn, for invoke()
of one argument, which they presume is a key and look up in
themselves, i.e. maps are functions of their keys. nil keys and values
are ok.
```

Okay, last, we have maps.  Then we will probably have to wrap it up
for now.

Maps implement this interface, `IPersistentMap`, and there are many
implementations of maps.  There are two -- and I have to fix that,
because there are more than two provided -- but the two main kinds are
hashed maps and sorted maps.  Hash maps are going to call hashCode and
equals on the keys.  hashCode and equals are defined for all the
Clojure types correctly.  You can use other Java types, you know,
subject to the quality of their hashCode and equals.

[Time 0:38:34]

As I said before, sorted maps, you can either have keys that implement
Comparable, which most Java data structures do.  And all the Clojure
primitive things do.  Like strings and keywords and symbols support
Comparable.  Or you can pass in a comparator to `sorted-map-by`.  This
guy here will take a comparator, and then the key values, in which
case the comparator is used.

Hash maps are way faster lookup, log 32 to the N, versus sorted maps,
which are a red black tree, which is balanced but has big O log N
access, which is still very fast.  And there are plenty of functional
languages that only get by with regular red black tree associative
data structures.  But in the real world, I think you simply have to
have hash tables, and Clojure provides them.

Sorted maps are sorted.  Otherwise, they pretty much are identical.
Sorted maps also support rseq, reverse sequencing, which makes no
sense for hash maps, because hash maps do not promise the order of the
keys anyway in sequencing.

[Time 0:39:49]

And so what is a mapping?  Logically, a map is a function of a key
that returns a value, right?  And a map is a storage of those
relationships between keys and values.  You can use nil as a key.  You
can use nil as a value.  Just be careful, in that some of the
functions for getting the values in maps return nil if they are not
found.  So if you are going to put nils in a map, you have to be aware
of that.  And there are ways to interact with the map so that you can
find out whether there is actually something there, or you are getting
the nil that was there, or there was nothing there.  You can
distinguish that.

[Time 0:40:31]
```
(hash-map keyvals*)
(sorted-map keyvals*)
(sorted-map-by comparator keyvals*)
keyval => key val
Returns a new hash/sorted map with supplied mappings.
```

So there are three constructor functions.  Again, we saw that the
curly brace literal, you know, that the reader reads, will return a
hash map, or something that will eventually turn into a hash map.
Very small ones actually have other implementations.  There are lots
of map implementations under the hood.  What you really care about is
whether it is hashed or sorted, because those are the two performance
differences.  `sorted-map` will create a sorted map, as we saw.  And
`sorted-map-by` takes the comparator.

[Time 0:41:04]
```
(assoc map key val)
Assoc[iate]. Returns a new map of the same (hashed/sorted) type, that
contains the mapping of key to val.
```

`assoc` is associate, and it does what we saw already for vectors.  It
is going to take an existing map, and it is going to return a new map
of the same basic type, either hashed or sorted, where that key is
mapped to that value.  If it was already there, this mapping will be
the new mapping in the returned value.  It will not ever affect the
existing map.

[Time 0:41:30]
```
user=> m
{:a 1, :b 2}
user=> (assoc m :c 1 :d 2 :e 3)
{:c 1, :a 1, :d 2, :b 2, :e 3}
user=> m
{:a 1, :b 2}
```

And now, it is not documented here, but assoc takes an arbitrary
number of key value pairs.  So we can try it.  Let us see, do we still
have m?  We have m.  So we can associate with m.  And you can see why
this would be --

[Audience member: When did you add that?  I wanted that.]

I added it when I needed it, like when I add everything.

[Audience member: That is great.]

It is really convenient.  And you can see why this is more commonly
used.

[Audience member: No.  Well, assoc with key and value, but not
arbitrary numbers of keys and values.]

Yeah.  But you can see why this is preferred to conj, because you do
not have to create a map out of the other guys.  And this is the
normal way you add things to maps.

[Time 0:42:25]

And of course, we are not really changing the map.  So every time I
say add or set, I do not really mean it.  I am saying it gives the
effect of that.  But you do have to get used to the fact that you have
to catch the return value of this.  This does not actually change the
thing.  But I did choose conj, assoc, and dissoc for a reason, rather
than put, set, because they do not actually change the thing.  So I am
trying to help encourage you to think about the fact that it does not
really add something to the thing that you are passing.  It gives you
a new value where the thing has been conjoined or associated.  So,
thus the names.  You get used to it pretty quick, I think.

[Time 0:43:06]
```
(dissoc map key)
Dissoc[iate]. Returns a new map of the same (hashed/sorted) type, that
does not contain a mapping for key.

user=> m
{:a 1, :b 2}
user=> (dissoc m :b)
{:a 1}
user=> (dissoc m :e)
{:a 1, :b 2}
```

Associate and dissociate.  Dissociate goes the other way.  It will be
the same map without that key in it.  Right?  So, oops.  So we know m
has a and b still.  Look at that.  It has not changed at all, in all
this mucking around.  And we can take out the b key.  We can also try
to take out something that is not there.  No problem.  This is a map
without e.  Okay, fine.  There is a map without e.  It did not have e,
but it does not have it now.  So that satisfies the requirement.

[Time 0:43:43]
```
user=> (dissoc m :a :b)
{}
user=> m
{:a 1, :b 2}
```

In addition, this now takes multiple values.  So we can empty it out
that way.  I mean, it is still there, but we can get a value with the
others taken out.

[Time 0:43:55]
```
(get map key)
Returns the value mapped to key, or nil if key not present.

(contains? map key)
Returns true if key is present, else false.
```

Same get as before we saw for associative.  You know, arrays are
associative, so they support get.  Maps also support get.  Same rules.
Get the key.  If it is not there, return nil.  Also not in the docs
here is the fact that get takes a third value, which is what to return
if it is not there.

[Time 0:44:16]
```
user=> (def mn {:a 1 :b nil})
#<Var: user/mn>
user=> mn
{:a 1, :b nil}
user=> (get mn :b)
nil
user=> (get mn :c)
nil
```

So let us make a new map, `mn`, which has a nil in it.  So we look at
mn, we see a is 1, b is nil.  Which means if we were to get b from mn
-- well, is it there?  Whoops, sorry about that.  That is the same
result I would have gotten if I said this.  And c is not in there.  So
how do we tell what is going on?

[Time 0:44:59]
```
user=> (contains? mn :c)
false
user=> (contains? mn :b)
true
```

There is a couple of ways.  One is there is a function called
`contains?`, which looks for the key.  No c in there.  b?  Yes.  That
is one way.  So we can just look for the key.  But of course, if we
were trying to get the value, we would have to call contains and then
get, in two steps.

[Time 0:45:22]
```
user=> (get mn :c :not-found)
:not-found
user=> (get mn :b :not-found)
nil
```

So get takes a third argument, which is: return this thing if it is
not there.  So I am saying get from mn c, and if it is not there,
return this value, not found.  So now I have a safe way to get things
that might be null, because I can distinguish this.  See?  Now I get a
nil out.  It was not not found.  It was found, and its value was nil.
So this is a way to interact with maps where you might be storing nil
on purpose, and you can not then use nil as a way to see whether or
not something was there.  You can pass any value you want as the third
value, and that is what will come back.

[Time 0:46:10]

It is also a nice way to do a seed value.  If you are going to start
up with an empty map, and you want the first value to be 1, instead of
having to put it in there in advance, you can say get, where if not
found value is 1.  Which means the first value you get will always be
1, even if there was no entry.  Then you could add something to it, or
multiply it by something, and then put it back in.  No special cases
required.  So that can be useful.

[Time 0:46:42]
```
(find map key)
Returns the map entry for key, or nil if key not present.

(select map keys)
Returns a map containing only those entries in map whose key is in
keys

(key map-entry)
Returns the key of the map entry.

(val map-entry)
Returns the value in the map entry.

(keys map)
Returns a sequence of the map's keys.

(vals map)
Returns a sequence of the map's values.

user=> (find mn :c)
nil
user=> (find mn :b)
<:b null>
```

And then there is a bunch of other functions.  `find` will return the
map entry, so you will get the key value pair out if it is there.
Otherwise, you will get nil.  That is another way to go in looking for
things.  So if I said to find in mn c, I get nil.  There is nothing
there.  But if I try -- I keep hitting that key.  But if I try to find
b, I will get the key value pair b and null.

Oh, that is weird.  That should print nil.  That is a bug.  That is
not a readable thing anyway, but I would like that to print nil.
Okay, so that is find.  Select, I am not going to talk about right
now.

[Time 0:47:25]

Key and val.  If I have one of these map entries, I can get at the
pieces of it using `key` and `val`.  Usually you will end up using
those if you have turned the map into a sequence.  Then the sequence
will be a sequence of map entries, and you can use key and val to get
at the pieces of that map entry that is returned.  Does that make
sense?

[Time 0:47:50]
```
user=> (seq m)
(<:a 1> <:b 2>)
user=> (first (seq m))
<:a 1>
user=> (key (first (seq m)))
:a
user=> (val (first (seq m)))
1
```

So we did seq -- well, let us just do it again.  We did seq of m
before, right?  It had these pairs in it.  So the first of this is a
pair, right?  A key -- it is a map entry.  And if we want to see what
is the key of that thing, we can do that.  Similarly, val will return
the val part of a map entry, like that.  Okay?

[Time 0:48:21]
```
user=> (keys m)
(:a :b)
user=> (vals m)
(1 2)
```

There is also `keys` and `vals`, which returns a sequence of the keys
of a map, or a sequence of the vals in the map.  So we go back to
this, and if we say -- I do not need to say seq any more -- if I say
keys of m, it is a and b.  And if I say vals of m, it is 1 and 2.  And
those are sequences.  They are more efficient than mapping key over
seq of m, or val over seq of m.  So you want to use them when that is
what you want.

[Time 0:48:59]
```
(merge maps+)
Returns a map that consists of the rest of the maps conj-ed onto the
first. If a key occurs in more than one map, the mapping from the
latter (left-to-right) will be the mapping in the result.

user=> (merge {:a 1 :b 2} {:b 4 :c 3} {:a 5})
{:c 3, :a 5, :b 4}
```

`merge` will combine maps, an arbitrary set of maps, into one.  Last
one in wins.  Okay, so it starts with a 1 b 2.  Then it merges in b 4
c 3.  Then it merges in a 5.

[Audience member: What is the difference between conj?]

Conj will only put one thing on.  Conj can also deal with map entries.
Merge takes an arbitrary set of maps, and they all have to be maps.
But they are a little bit similar.  I would definitely say prefer
merge.

[Audience member: To conj?]

[Time 0:50:00]

Conj, yeah.  Conj is for code that really does not want to know it is
manipulating maps.  It wants to manipulate data structures really
generically.  If you are going to be using it on maps, it is probably
because you wrote a data structure you wanted to work with maps and
lists and vectors, without knowing.  You would use conj all the time
for vectors and lists, but not for maps so much.

What?

[Audience member: zipmap is a core function.]

zipmap?  Did I skip over it?  No, it is not here.  That is in
sequences.

[Time 0:50:27]
```
(merge-with f maps+)
Returns a map that consists of the rest of the maps conj-ed onto the
first. If a key occurs in more than one map, the mapping(s) from the
latter (left-to-right) will be combined with the mapping in the result
by calling (f val-in-result val-in-latter).

user=> (merge + {:a 1 :b 2} {:b 4 :c 3} {:a 5})
java.lang.ClassCastException: clojure.fn__122
user=> (merge-with + {:a 1 :b 2} {:b 4 :c 3} {:a 5})
{:c 3, :a 6, :b 6}
```

And finally there is `merge-with`, which takes a function, and it will
be used to arbitrate conflicts.  So as you go through here, now
instead of having b 4 replace b 2, 4 will be added to 2.  Similarly,
rather than have a 5 replace a 1, 5 will be added to 1.  Whoops.  Oh,
merge-with.  Do I not need to say that?  [tbd] still having to type.
I know I should just figure out what I want.  So you can see that is
pretty cool.

[Time 0:51:04]
```
user=> (merge-with list {:a 1 :b 2} {:b 4 :c 3} {:a 5})
{:c 3, :a (1 5), :b (2 4)}
```

And you can do arbitrary functions that way.  Like if you were trying
to combine these, and you wanted a set of each thing, you could merge
with list, and you will get lists at each k.  So that is pretty
powerful, and tiny.

And I think we will wrap it up here.  Any questions about these?
These are like the really core things.
