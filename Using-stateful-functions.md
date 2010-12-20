Suppose you're writing a function, `two-hops`, that describes where you'd end up if you moved to one random location and then another. It gets the location by calling `random-location`. Problem: how do you say "if `random-location` returns [1 2] and then [5 10], `two-hops` should return [6 12]"?

Like this:
``` clojure
     (unfinished random-location)

     ;; Model the sequence of locations as a mutable stream:
     (def value-stream (atom 'uninitialized))  ;; I'd rather initialize this in the test, for clarity
     (defn next-value []
      (let [retval (first @value-stream)]
        (swap! value-stream rest)
        retval))
     
     (defn two-hops []
       (map + (random-location) (random-location)))

     (fact
      (reset! value-stream [ [1 2] [5 10] ])
      (two-hops) => [6 12]
      (provided
        (random-location) => (next-value)))
```

At some point, I wouldn't mind seeing some shorthand for this:
``` clojure
     (fact
      (two-hops) => [6 12]
      (provided
        (random-location) =streams=> [ [1 2] [5 10] ] ))
```