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

Midje's core construct is a *fact*. In an idealistic sense, a fact represents a claim about some world, typically the world of your program. Before we get to an example of that, here's a claim about arithmetic:

```clojure
(fact "There exist numbers such that (+ n n) is equal to (* n n).")
```

Midje can't actually do anything with that claim, since (1) it can't read English, and (2) even if it could, it has no mechanism for searching through numbers until it finds a confirming example. Instead, you have to provide the example. Here are three of them:

```clojure
(fact "There exist numbers such that (+ n n) is equal to (* n n)."
  (+ 0 0) => (* 0 0)
  (+ 2 2) => (* 2 2)
  (+ 4 4) => (* 4 4))
```

These are three simpler claims because (1) they're written in Clojure, and (2) the two sides of the arrows can be calculated and compared. Midje calls that *checking*. Let's use `lein-midje` to check the three claims:

![A lein-midje failure](https://raw.github.com/marick/midje-clojure-test-tutorial/master/images/plain/arithmetic-failure.jpg)

(I'll be using screen shots to show how Midje uses terminal colors. You can turn [[colorization]] off if you like.)

As you may have noticed, the third claim is wrong. (In this user manual, we'll normally say "the check on line 8 failed" or "Line 8 didn't check out".) We'll fix that, but let me show you how to avoid the slow startup due to having to load the JVM, Clojure, and Midje for each `lein midje`.

### Autotest

Many testing tools provide [[autotest]], where the tool initially runs all the tests in the normal way. But it doesn't exit then: instead it watches the source and test directories for changes and reloads both changed files and files that depend on them. (In Midje's case, the dependencies are those documented in each file's `ns` expression.)

Lein-midje can start up autotesting from the command line like this:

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

In the examples you've seen, the actual result (the result of evaluating the left-hand side of the arrow) is compared to the expected result (the result of evaluating the right-hand side). Midje doesn't do that comparison using `=` but rather its own [[extended equality]]. There are various small and two large differences between `=` and extended equality.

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

Notice that the failure message is phrased differently.

Midje comes prepackaged with useful functions called [[checkers]]. Probably the two most common checkers are `truthy` and `falsey`. Consider this expression:

```clojure
(some even? [1 5])
```

The result of that expression is `nil`, so we could write a fact to check it like this:

```clojure
(fact
  (some even? [1 5]) => nil)
```

That works, but it does a poor job of expressing intent. We don't care specifically that the result is `nil` -- we care that the result counts as false. So this is better:

```clojure
(fact
  (some even? [1 5]) => falsey)
```

Note: you can also negate the arrow to force a check for inequality:

```clojure
(fact
  (some even? [1 5]) =not=> truthy)
```

One disadvantage of `truthy` and `falsey` is that checks using them often do not read clearly because they don't match the way we'd speak the claim aloud. Consider `[1 3 5 8]`. Most people would be more likely to say "The array has some even element" than "A search for some even element would yield a truthy value." We can use extended equality to match the way people speak:

```clojure
(fact
  [1 3 5 8] => #(some even? %)
  [1 3 5 8] => (partial some even?))
```

Like many such constructs, the right-hand sides require deciphering more than reading (until you've become really fluent at higher-order functions), so Midje provides a checker that looks nicer:

```clojure
(fact
  [1 3 5 8] => (contains even?))
```

As you've seen, `contains` interprets its arguments using extended equality (so that functions are given actual results as arguments). However, it and other [[compound checkers]] are probably most often used with specific values. Here are two examples. I've made them fail so you can see what failure output looks like:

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

### Prerequisites



### A note on the syntax