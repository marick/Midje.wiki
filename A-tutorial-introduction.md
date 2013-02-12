Add this to your `.lein/profiles.clj` file: 

```clojure
{:user {:plugins [[lein-midje "3.0-beta1"]]}}
```

Then find the temporary directory of your choice and type this:

```bash
% lein new midje quux
```

Lein-midje will produce a pretty conventional directory structure containing sample test and source files:

![Test and source directories](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/lein-midje-directory.png)

Midje lets you intermingle tests and source in the same file, but we'll stick with the conventional separation in this tutorial.

The project.clj file contains Midje itself as a development dependency:

```clojure
(defproject quux "0.0.1-SNAPSHOT"
  :description "Cool new project to do things and stuff"
  :dependencies [[org.clojure/clojure "1.4.0"]]
  :profiles {:dev {:dependencies [[midje "1.5-beta1"]]}})  ;; <<==
```

For historical reasons, the main namespace for Midje is oddly named:

```clojure
(ns quux.t-core
  (:use midje.sweet)               ;; <<==
  (:require [quux.core :as core]))
```

### Facts

Midje's core construct is a *fact*. In an idealistic sense, a fact represents a claim about some world, typically the world of your program. Clojure itself is a program, so here's a claim about its implementation of arithmetic (and, as it happens, any correct implementation of arithmetic):

```clojure
(fact "There exist numbers such that (+ n n) is equal to (* n n).")
```

Midje can't actually do anything with that claim, since (1) it can't read English, and (2) even if it could, it has no mechanism for searching through numbers until it finds a confirming example. Instead, you have to provide the example. Here are three of them. Two are good (true) examples, and one is bad (false):

```clojure
(fact "There exist numbers such that (+ n n) is equal to (* n n)."
  (+ 0 0) => (* 0 0)
  (+ 2 2) => (* 2 2)
  (+ 4 4) => (* 4 4))
```

Read those as "zero plus zero *is* zero times zero". Midje's syntax follows that used in most books that provide examples of what code does: there's the code in question, then some delimiter (most often some kind of arrow or a newline), then what you'd expect to see if you typed that code.

Midje uses the term *prediction* for such arrow-containing syntactic forms. I don't use "example", because in real life, not all facts contain particularly good examples of anything much (but rather just some test code that helped someone get some product code working). I like "prediction" because it implies that, at some point, the prediction is either going to come true or not come true. For Midje predictions, that point is when Midje is run. 

Let's use `lein-midje` to check the three predictions:

![A lein-midje failure](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/arithmetic-failure.jpg)

(I'll be using screen shots to show how Midje uses terminal colors. You can turn [[colorization]] off if you like.)

The third prediction failed. We'll fix that, but let me show you how to avoid the slow startup due to having to load the JVM, Clojure, and Midje for each `lein midje`.

### Autotest

Many testing tools provide [[autotest]], where the tool starts with one test run that checks everything. But, instead of exiting, the tool then watches the source and test directories for changes. When it sees one, it reloads both the changed file and any files that depend on it, either directly or indirectly. (In Midje's case, the dependencies are those documented in each file's `ns` expression.)

Lein-midje can start up autotesting from the command line:

```bash
690 $ lein midje :autotest
```

However, I usually find it more useful to use the [[repl tools]] to start autotesting. 

### Autotesting in the repl

Do this:

![Using the repl tools](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/lein-repl-pure-tutorial.jpg)

I'll let you explore Midje's in-repl documentation on your own. For now, type the following:

![Autotest in the repl](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/arithmetic-in-autotest.jpg)

Notice that you still have the repl prompt, so you can combine autotesting with the normal sort of interactive repl development. For example, you can double-check the results:

![Using the repl tools](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/in-repl.jpg)

If you now delete the incorrect claim from `t_core.clj`, you'll see this when you save the file:

![Using the repl tools](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/fixed.jpg)

### Extended equality and checkers

Midje doesn't use `=` to compare the left-hand to right-hand sides, but rather its own [[extended equality]]. There are various small – and two large – differences between `=` and extended equality.

The first of the large differences is the handling of regular expressions. Equality is a pretty useless concept for them, since regular expressions aren't even equal to non-identical copies:

```clojure
user=> (= #"a.b" #"a.b")
false
```

In a Midje check, a regular expression causes a check for a partial match:

```clojure
user=> (fact "O wad    some pow'r" => #"wad\s+some")
true
```

That is, the checking is done with `re-find`.

The larger of the two large differences is the handling of functions on the right-hand side. Under extended equality, the actual result isn't compared to the function. Instead it is *passed to* the function and the result is checked for "truthiness" (that is, any value other than `nil` or `false`). Here's a simple example:

```
user=> (fact (+ 1 2) => even?)

FAIL at (NO_SOURCE_PATH:1)
Actual result did not agree with the checking function.
        Actual result: 3
    Checking function: even?
false
```

Midje comes prepackaged with useful functions, called [[checkers]]. Probably the two most common checkers are `truthy` and `falsey`. Consider this expression:

```clojure
(some even? [1 5])
```

The result of that expression is `nil`, so we could write this fact:

```clojure
(fact
  (some even? [1 5]) => nil)
```

That works, but it does a poor job of expressing intent. We don't care specifically that the result is `nil` — we care that the result counts as false. So this is better:

```clojure
(fact
  (some even? [1 5]) => falsey)
```

Note: you can also negate the arrow to force a check for inequality:

```clojure
(fact
  (some even? [1 5]) =not=> truthy)
```

One disadvantage of `truthy` and `falsey` is that predictions using them often do not read clearly because they don't match the way we normally speak or write. Consider `[1 3 5 8]`. Most people would be more likely to say "The array has some even element" than "A search for some even element would yield a truthy value." We can use extended equality to match the way people speak:

```clojure
(fact
  [1 3 5 8] => #(some even? %)
  [1 3 5 8] => (partial some even?))
```

Unless you're a huge fan of higher-order functions and can grasp their meaning immediately, that looks kind of awkward. Midje provides a checker that looks nicer:

```clojure
(fact
  [1 3 5 8] => (contains even?))
```

This works because `contains` interprets its arguments using extended equality (so that functions are given actual results as arguments). However, it and other [[compound checkers]] are probably most often used with non-function values. Here are two examples. I've made them fail so you can see what failure output looks like:

```
user=> (fact {:a 1, :b 2} => (just {:a 1, :CCC 333}))

FAIL at (NO_SOURCE_PATH:1)
Actual result did not agree with the checking function.
        Actual result: {:a 1, :b 2}
    Checking function: (just {:CCC 333, :a 1})
    The checker said this about the reason:
        Best match found: {:a 1}
false
```

```
user=> (fact [1 2 3 4 5] => (contains [1 2 4]))

FAIL at (NO_SOURCE_PATH:1)
Actual result did not agree with the checking function.
        Actual result: [1 2 3 4 5]
    Checking function: (contains [1 2 4])
    The checker said this about the reason:
        Best match found: [1 2]
false
```

The second example fails because `contains` by default looks for a contiguous subsequence. That can be overridden:

```clojure
user=> (fact [1 2 3 4 5] => (contains [1 2 4] :gaps-ok))
true
```

### Top-down development and the logical structure of programs

One way of coding is what Abelson and Sussman have called "programming by wishful thinking". You begin to write some tough function. Partway through, you see a piece of the problem that could nicely be solved by another function. Instead of writing it, you just assume that someone *must* have written that function before you. You'll solve your problem in terms of it, then go find it. When it turns out you *can't* find it, you write it. In the process, you might wishfully think that a third function *must* be available. 

And so on – until all the functions you need actually have already been written.

An awkwardness with this kind of coding is that you can't actually run the original function until all the work has been done. For some of us, that's a long time to work without seeing concrete forward progress.

Midje supports this top-down style with [[prerequisites]]. A prerequisite documents the relationship between one function and another (which may not be written yet). As an example, suppose that your job is to read old-style LED numbers represented like this:

```clojure
(fact
  (account-number ["    _  _     _  _  _  _  _ "
                   "  | _| _||_||_ |_   ||_||_|"
                   "  ||_  _|  | _||_|  ||_| _|"])
  => "123456789")
```

Call that input a "parcel". (I'm thinking of it as something like a two-dimensional parcel of land on a map.) You might reason that you can solve the problem by getting the digit for each character, then putting them all together into a string. That could look like this:

```clojure
(unfinished digit-parcels digit)

(fact "an account number is constructed from character parcels"
  (account-number ..parcel..) => "01"
  (provided
    (digit-parcels ..parcel..) => [..0-parcel.. ..1-parcel..]
    (digit ..0-parcel..) => 0
    (digit ..1-parcel..) => 1))
```

There are a couple of interesting things here. First, the relationship between `account-number` and two helper functions is laid out before the helpers are defined. We've broken a larger problem into three smaller problems, one of which (how results are assembled) can be coded and checked immediately.

The other interesting thing is that we've abstracted away from a concrete data representation by using [[metaconstants]]. This fact documents that `account-number` doesn't actually depend on the "shape" of the data at all: it hands that issue off to `digit-parcels`. When coding in this style, you can often go quite a way before having to commit to specific data structures.

Stepping up a level of abstraction, I find that using prerequisites lets me (but does not require me to!) think of a program as a *logical structure*. It is a collection of functions annotated with checkable facts. Moreover, those functions are connected by "uses" relations documented with facts about how one function uses another:

![Interrelationships](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/fact-graph.png) 

### In summary

With Midje, I've aimed to support bottom-up design, top-down design, and (most importantly) a smooth alternation between the two. I also aim to combine the ease of repl-based development with the long-term value you get by putting tests in files. To see how well I've met my goal, you'll have to read on and put Midje to use.
