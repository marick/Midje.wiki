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