If you load a file containing midje facts, ones that fail to check out print error messages, but there's no overall summary. To that, you can add a `midje` plugin to leiningen. To do that, place [[this file|http://github.com/marick/Midje/blob/master/leiningen/midje.clj]] in a `leiningen` subdirectory in your project root directory, as shown [[in this example|http://github.com/marick/Midje/tree/master/examples/sweet-examples/leiningen-midje/]].

You can then get this sort of summary:

    $ lein midje leiningen-midje.t-core
    FAIL for (t_core.clj:10)
    You claimed the following was needed, but it was never used:
    (g 1)
    FAIL at (t_core.clj:8)
    Expected: 1
      Actual: nil
    FAILURE: 2 facts were not confirmed. 

(Notice that a single `fact` statement is counted as containing two unconfirmed facts: one that the function-under-test didn't return the right value, and the other that it doesn't use a prerequisite fact you claimed it required.)

If, as I do, you like using facts as annotations in your source code, you'll be happy to know that `lein midje` also checks any facts in the `src` directory. Here's some sample output:

    $ lein midje
    ;; ...as above...
    FAIL at (embedded_facts.clj:10)
    Expected: 2
      Actual: 1
    FAILURE: 3 facts were not confirmed. (But 1 was.)

