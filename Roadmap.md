# 0.9

* Regexps can be usefully placed on the right-hand-side of an expectation:

        (f) => #"a+"

* [[Checkers for collection-like structures|Better-checkers-for-collections-and-strings]], as in: 
        [3 2 1] => (contains [1])
        #{1 2 3} => (contains 1)
        "abc" => (contains #"bc")

* throws and other checkers become "checker-aware", so that you can say:
       (f) => (throws Error (contains #"part of a message"))

# 1.0.0

* Allow, where unambiguous, collection checkers to have multiple element arguments:

      (just 1 2 3) ;; same as...
      (just [1 2 3])

* Caught exceptions contain some guess about where they came from, rather than just
      {"this Throwable was captured by midje:" #<Error java.lang.Error: If {:a 1} is a map, [{:a 1}] should be too.>}

* `lein midje` runs clojure.test `deftests` and integrates the results into the summary.

* `cake midje` 

# 1.1

* Some notation that eliminates this:

         ( (checker arg) (value-generator)) => falsey

  I'm leaning toward 

        (value-generator) =deny=> (checker arg)

* A [[=streams=>|using stateful functions]] notation

* [[Folded prerequisites]] that work on more than one argument (but still only on one).

# Unscheduled

* Doc strings

* A thoroughgoing effort to provide good error messages for syntax (etc.) errors.