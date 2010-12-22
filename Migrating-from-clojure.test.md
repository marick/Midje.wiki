I'm going to assume your test file looks like this:

```clojure
     (ns my.test.ns
       (:use clojure.test))

     (deftest some-test ...)
     (deftest some-test ...)
```

The easiest way to migrate from clojure.test to Midje is just to add new `deftests` that contain `facts`:


```clojure
     (ns my.test.ns
       (:use clojure.test)
       (:use midje.sweet))

     (deftest some-test ...)
     (deftest some-test ...)

     (deftest my-midje-test
        (fact (+ 1 1) => even?))
```

You can then run the tests however you like. For example, `lein test` works as [[shown here||lein-test]].

You can use midje's [[background prerequisites]] and [[setup/teardown|setup, teardown, and state]] around `deftests`. In fact, you should. That was nontrivial to implement.

You can also dispense with deftests for new tests. For example, the output from this code:

```clojure
     (ns midje.util.m
       (:use [clojure.test])
       (:use [midje.sweet]))

     (deftest my-test
       (is (= 3 (+ 1 1))))

     (fact "addition doesn't work on this planet"
       (+ 1 1) => 3)
```

... will contain failures from both:

     % lein test midje.util.m
     FAIL at (m.clj:9)
     Expected: 3
       Actual: 2
     Testing midje.util.m
     FAIL in (my-test) (m.clj:6)
      expected: (= 3 (+ 1 1))
        actual: (not (= 3 2))
     Ran 1 tests containing 1 assertions.
     1 failures, 0 errors.

Notice, though, that Midje failures (and successes) don't contribute to lein-test's summary line. So if you have a script that checks for "0 failures", it'll be misled. It should check for FAIL instead.

The [[midje|midje-test]] leiningen plugin counts Midje results correctly, but it doesn't run clojure.test tests. Making it do so is on the [[roadmap]].