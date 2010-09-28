I've found myself often writing prerequisites like these:

    (fact 
        (no-exclusions) => { "procedure" []}
        (provided
             (procedures) => [ ...procedure... ]
             (procedure-names [...procedure...]) => ["procedure"])))

That's less clear than I like, so Midje can also do this, as of 0.6.0:

      (provided
         (procedure-names (procedures)) => ["procedure"])

That "folds" together the two earlier prerequisites into one. When a fact is checked, the folded prerequisite becomes two prerequisites that are individually checked. If `no-exclusions` doesn't use `procedures`, you'll get a message about that. If it doesn't apply `procedure-names` to the result of `(procedures)`, you'll get a message about that. The message will say that `procedure-names` was never given the value of the [[metaconstant||Metaconstants]] `...procedures-value-1...`. Both messages would refer to the line number of the folded procedure.

As of 0.6.0, the inner function must be the first argument to its caller. 

## A note on checkers

[[Checkers||Checkers]] can be used as both expected values of assertions and also in the argument lists of prerequisites:

    (fact
      (f 1) => truthy   ; as expected value of assertion
      (provided 
         (g truthy) => 3))   ; as argument of prerequisite

Some checkers, like `exactly` and `in-any-order`, are actually functions that generate checking functions:

    (fact
      (f 1) => (exactly odd?)
      (provided
         (g (in-any-order [1 2 3])) => odd?))

How does Midje know that `in-any-order` is a checker and not part of a folded prerequisite? Checkers are defined with metadata:

    (defn in-any-order
      "Produces matcher that matches sequences without regard to order"
      {:midje/checker true}     ; <<== metadata
      [expected]
      (fn [actual]
        (= (frequencies expected) (frequencies actual))))

If you define your own function-generating checkers, they should define the same metadata.