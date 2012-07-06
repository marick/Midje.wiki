Suppose you want a [[checker|checkers]] that checks integers to see if they're not only primes, but specifically [[Mersenne primes|http://en.wikipedia.org/wiki/Mersenne_prime]]. Such a checker might look like this:

```clojure
(defn mersenne-prime [actual]
  (and (= prime? actual)
       (mersenne-number? actual)))
```

Here's a false `fact` and its failure report:

```clojure
(fact 131071 => mersenne-prime)
```
```
FAIL at (t_bug.clj:27)
Actual result did not agree with the checking function.
        Actual result: 131071
    Checking function: mersenne-prime
```

That's not hugely helpful. Did it fail because it's not prime or because it's not Mersenne? You really want to see the results of each condition in the `and` expression. That's done like this:

```clojure
(def mersenne-prime
     (chatty-checker [actual]
       (and (= prime? actual)
            (mersenne-number? actual))))
```

With such a checker, the result has additional information:

```
FAIL at (t_bug.clj:32)
Actual result did not agree with the checking function.
        Actual result: 131071
    Checking function: mersenne-prime
    During checking, these intermediate values were seen:        <<<=== additional information
       (= prime? actual) => false
       (mersenne-number? actual) => true
```

Notice that all the `and`-conditions are printed out. That's because chatty-checkers are a general-purpose mechanism<sup><a href="#footnote_1">1</a></sup>. They work with any top-level form and print out the values of its "interesting" direct descendants. For example, consider this checker:

```clojure
(defn my-checker [expected]
     (chatty-checker [actual]
       (multicompare 3
                     expected
                     (f actual)
                     (g (h actual)))))
```
A failure might look like this:
```
FAIL at (t_bug.clj:26)
Actual result did not agree with the checking function.
        Actual result: {:types [:vector :number], :base 3}
    Checking function: (my-checker 3)
    During checking, these intermediate values were seen:
       (f actual) => [1 2 3]
       (g (h actual)) => nil
```

* The number `3` isn't printed because you would be bored to read that the value of `3` is 3.

* The value of `expected` isn't printed because you already know that value from looking at the description of the checking function<sup><a href="#footnote_2">2</a></sup>. 

* The value of `(h actual)` isn't printed because it's too deeply nested.

These rules are intended to balance the annoyance of too much output against the annoyance of not having the information you need.

## An ever-so-slightly-better way to define chatty checkers

It's marginally useful to [[define checkers|writing your own checkers]] in a way that tells Midje that a checker is not just any old function. `chatty-checker` automatically does that when you use it like this:

```clojure
(def my-checker (chatty-checker [actual] ...)
```

When defining a checker that takes arguments, use `defchecker` as well as `chatty-checker`:

```clojure
(defchecker my-checker [expected]
     (chatty-checker [actual] ...))
```

-----

<sup><a name="footnote_1">1</a></sup> It would be better to special-case `and` and `or` so that they short-circuit in chatty checkers the same way they do in ordinary Clojure code. An [[issue|https://github.com/marick/Midje/issues/128]] has been filed.

<sup><a name="footnote_2">2</a></sup> If a base symbol refers to a dynamically-bound var, the value might not be obvious. I could be talked into making symbols (perhaps only those with \*earmuffs\*?) "interesting".
