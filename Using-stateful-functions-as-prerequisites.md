Suppose you're writing a function, `two-hops`, that describes where you'd end up if you moved to one random location and then another. It gets the location by calling `random-location`. Problem: how do you say "if `random-location` returns [1 2] and then [5 10], `two-hops` should return [6 12]"?

Like this:
``` clojure
     (fact
      (two-hops) => [6 12]
      (provided
        (random-location) =streams=> [ [1 2] [5 10] ] ))
```

Note that it's safe to use lazy functions on the right-hand side of `=streams=>`. The following streams as many non-negative integers as needed by a caller of `provider`:


``` clojure
     (fact
      ...
      (provided
        (provider) =streams=> (range) ))
```
