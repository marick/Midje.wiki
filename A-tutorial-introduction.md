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
