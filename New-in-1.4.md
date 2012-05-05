### The hard-to-quantify
* Compatible with Clojure 1.4. Still compatible with Clojure 1.2.0, 1.2.1, and 1.3.0.
* Better reporting of test failures.
* Better error reporting for many common test-writing mistakes.
* Everything has doc strings.

### A breaking change (obscure)

* When a function-under-test makes a call to a prerequisite function and the given arguments don't match, Midje once again reports an error even if there's an implementation of the prerequisite function that it could call. The [[partial prerequisites]] behavior can still be enabled.

    Sorry, [[semver|http://semver.org]] fans.

### Facts
* Facts now report their doc strings. Nested facts report nested descriptions.

```clojure
          (facts "about arithmetic"
            (fact "addition"
              (+ 0 1) => 0))
            ;; FAIL "about arithmetic - addition" at (core.clj:18)
```

* [[Tabular facts]] no longer require variable names to begin with "?".

### Checkers
* The `throws` checker is [[much more flexible|https://github.com/marick/Midje/wiki/Checkers#wiki-throws]].

```clojure
       (fact
         (/ 1 0) => (throws Exception #"Divide.+zero"))

```

* `every-checker` and `some-checker` can be used to [[combine other checkers|compound checkers]] while still getting helpful failure messages.

```clojure
        (fact 19 => (every-checker odd? (roughly 23)))
        ;; FAIL at (core.clj:15)
        ;; Actual result did not agree with the checking function.
        ;;         Actual result: 19
        ;;     Checking function: (every-checker odd? (roughly 23))
        ;;     During checking, these intermediate values were seen:
        ;;        (roughly 23) => false

```

* [[Checker|Checkers]] synonyms: `FALSEY`, `TRUTHY`, and `irrelevant` (for `anything`).
* [[Chatty checkers]] can destructure their single argument.

### Prerequisites
* [[The =throws=> arrow|Prerequisites that throw exceptions]] can be used to throw exceptions.

* You can use vars as well as symbols in prerequisites. This supports the Clojure idiom of using vars to reach functions declared private:

```clojure
        (fact
          (counter 4) => 8
          (provided
            (#'scratch.core2/super-secret-function 4) => 4))
```

### Other
* `expose-testables` is another way to [[test private functions|Private functions]].
* There are hooks for tool writers. Contact the authors for details.