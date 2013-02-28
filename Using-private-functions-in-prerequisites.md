[Executable examples](https://github.com/marick/Midje/blob/master/test/as_documentation/about_privates/how_to_refer_to_privates_in_facts.clj)

[[Earlier|Private functions]], you saw three ways of using private functions in [[checkables]]: referring to them via their var, `testable-privates`, and `expose-testables`. Only the first way works when you want use a private function as a prerequisite:

```clojure
    (fact
      (counter 4) => 8
      (provided
        (#'scratch.core/super-secret-function 4) => 4))
```

### Why don't the other ways work?

`testable-privates` and `expose-testables` create new vars in the current namespace. They have the same names as the private vars, and they point at the same function, but they're different objects. 

Prerequisites work by temporarily pointing vars at new functions. Therefore, in this code:

```clojure
    (ns scratch.core-tests)
    (testable-privates scratch.core super-secret-function)
    (fact
      (counter 4) => 8
      (provided
        (super-secret-function 4) => 4))
```

... the prerequisite overrides the *test* namespace's var (`#'scratch.core-tests/super-secret-function`) while leaving the original var pointing to the original function. Since the code for `counter` is in the source namespace, its call to `super-secret-function` uses the un-overridden var (`#'scratch.core/super-secret-function`).