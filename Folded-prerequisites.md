I've found myself often writing prerequisites like these:

```clojure
    (fact 
        (no-exclusions) => { "procedure" []}
        (provided
             (procedures) => [ ...procedure... ]
             (procedure-names [...procedure...]) => ["procedure"])))
```

That's less clear than I like, so Midje can also do this:

```clojure
      (provided
         (procedure-names (procedures)) => ["procedure"])
```

That "folds" together the two earlier prerequisites into one. When a fact is checked, the folded prerequisite becomes two prerequisites that are individually checked. If `no-exclusions` doesn't use `procedures`, you'll get a message about that. If it doesn't apply `procedure-names` to the result of `(procedures)`, you'll get a message about that. The message will say that `procedure-names` was never given the value of the [[metaconstant||Metaconstants]] `...procedures-value-1...`. Both messages would refer to the line number of the folded procedure.

Currently, the inner function must be the first argument to its caller. 

## A note on checkers

[[Checkers||Checkers]] can be used as both expected values of assertions and also in the argument lists of prerequisites:

```clojure
    (fact
      (f 1) => truthy   ; as expected value of assertion
      (provided 
         (g truthy) => 3))   ; as argument of prerequisite
```

Some checkers, like `roughly`, are actually functions that generate checking functions:

```clojure
    (fact
      (f 1) => (exactly odd?)
      (provided
         (g (roughly 3.0)) => 800.0))
```

How does Midje know that `(g (roughly ...))` is a checker, not a prerequisite to be folded? It is defined specially: 

```clojure
     (defchecker roughly
       "With two arguments, accepts a value within delta of the
        expected value. With one argument, the delta is 1/1000th
        of the expected value."
       ([expected delta]
         (checker [actual]  ; <<= Checker tags the generated function as a checker.
           (and (>= expected (- actual delta))
                (<= expected (+ actual delta)))))
       ([expected]
         (roughly expected (* 0.001 expected))))
```

If you define your own function-generating checkers, they should use similar macros. See [[Checkers within prerequisites]].