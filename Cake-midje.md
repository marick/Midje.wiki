To check the facts in one or more namespaces, you can use `cake midje`. 

## Howto

By way of preparation, place [[this file|https://github.com/marick/Midje/raw/master/examples/cake-midje/tasks.clj]] as `tasks.clj` in your project's root directory. (Alternately, use one of the other two methods described in the [[cake documentation|https://github.com/ninjudd/cake]].)

After that, you can type `cake midje` or `cake midje namespace...` to get this kind of output:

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

## Issues

In Cake 0.6.0, it reloads changed source files before running every command. That include `midje cake`. To check facts, `midje cake` requires each file that might contain them (both source and tests). The result is that some files may be loaded twice, and some test failures may be printed twice. The summary counts will still be correct.