To check the facts in one or more namespaces, you can use `cake midje` or `cake midje namespace...`:

    6976 $ cake midje
    
    +++ The following shows how 'cake midje' checks facts in test files.
    +++ The failure is intentional.
    
    FAIL at (t_core.clj:13)
        Expected: "I am a test file fact"
          Actual: 3
    
    +++ The following shows how 'cake midje' checks facts in source files.
    +++ The failure is intentional.
    
    FAIL at (core.clj:7)
        Expected: "I am a source-file fact."
          Actual: 3
    FAILURE: 2 facts were not confirmed. 

If your files have both Midje and clojure.test tests, both will be run:

    6985 $ cake midje
    
    FAIL at (t_core.clj:13)
        Expected: "I am a test file fact"
          Actual: 3
    
    >>> Output from clojure.test tests:
    
    FAIL in (a-clojure-test-test) (t_core.clj:8)
    expected: (= 1 "I am a deftest expected result.")
      actual: (not (= 1 "I am a deftest expected result."))
    
    >>> clojure.test summary:
    Ran 1 tests containing 1 assertions.
    1 failures, 0 errors.
    >>> Midje summary:
    FAILURE: 1 fact was not confirmed. 

The `clojure.test` summary is separate from the Midje summary because the two tools count different things and count them differently.

## Setup

Place [[this file|https://github.com/marick/Midje/raw/master/examples/cake-midje/tasks.clj]] as `tasks.clj` in your project's root directory. (Alternately, use one of the other two methods described in the [[cake documentation|https://github.com/ninjudd/cake]].)

## Issues

Cake 0.6 reloads changed source files before running any command. So far, so good. However...

To check facts, `midje cake` loads all the `src` and `test` files in the project, *including any that have changed*. So...

Some files may be loaded twice, and some test failures may be printed twice. The summary counts will still be correct.