## [[A tutorial introduction for clojure.test users]]


## [[A tutorial introduction]]


## Core functions and ideas
* [[Facts|Facts V2]]: Midje's equivalent of a test.
* [[Predictions]]: Midje's equivalent of an assertion.
* [[Checkers]]: Prepackaged functions that perform common checks.
* [[Using Midje at the repl]]
* [[Using Midje at the command line]]


------------------------
------------------------



## Screencasts and tutorials
* [[An introduction to Midje for clojure.test users|http://www.youtube.com/watch?v=a7YtkcIiLGI]]
* An [[example|http://www.vimeo.com/19404746]] showing [[top-down testing]] using [[metaconstants]] ([[alternate download|https://github.com/marick/Midje-videos/raw/master/robozzle.mov]])
* [[An Emacs minor mode for Midje|http://www.youtube.com/watch?v=HK2HG9U3anA]]
* [[Emacs code to jump to a particular location in a Clojure file|http://www.youtube.com/watch?v=EA7zjWNoB0I]]

## Beyond the basics
* [[Setup, teardown, and state]]: Executing code before, after, and around multiple facts or individual checks.
* More about facts
     * [[Negating arrows]]: A convenient way to describe what's *not* true. 
     * [[Future facts]]: "Commenting out" facts in a way that prevents you from forgetting about them.
     * [[Tabular facts]]: Shorthand for checking multiple sets of values
     * [[Macros]]: Checking macroexpansions.
* [[Metaconstants]]: A notation that avoids confusion between what's essential about data and what's accidental.
* Using Midje with Emacs
    * [[Midje-mode]]: Emacs mode for using Midje with a REPL.
    * [[clojure-jump-to-file]]: Jump to a line of Clojure code from any Emacs buffer (usually a shell buffer).

## Bending Midje to your will
* [[Colorizing]]: Highlight failing and future facts.
* [[Print levels]]: Control verbosity.
* [[Configuration files]]: Control everything.
* [[Customizing reporting]]: Making Midje speak such that your continuous build server (for example) understands.
* [[Production mode]]: Preventing Midje code from being compiled into production code.


## Top-down development
* [[Top-down testing]]: "Programming by wishful thinking"
* [[Prerequisites]]
    * [[Checkers within prerequisites]] They're treated slightly differently than the normal case.
* More about prerequisites
    * [[Folded prerequisites]]: Allowing [[prerequisites|facts]] like `(f (g 1)) => 2`.
    * [[Background prerequisites]]: [[Prerequisites|facts]] that apply to more than one fact.
    * [[Partial prerequisites]]: Undescribed function calls can go to the real function.
    * [[Streaming prerequisites]]: Each call to a prerequisite returns a different value.
    * [[Prerequisites that throw exceptions]]: The `=throws=>` arrow.
    * [[Specifying call counts]]: Saying the function-under-test calls another function N times.
    * [[Checkers within prerequisites]]: They're treated slightly differently than the normal case.
    * [[Prerequisites and protocols]]: Extra work is required to override protocol functions in facts.
* [[Metaconstants as partial packets of values|data prerequisites]]




## Advanced topics
* [[Extended equality]]: `=` extended for regular expressions, functions, etc.
* [[Writing your own checkers]]: It's simple.
* [[Chatty checkers]]: Checkers that explain more about a failure.
* [[AOT-compiling metaconstants]]: It should usually work, but here's what to do if it doesn't.
* [[Testing private functions and their use|Private functions]]

## Compatible libraries
* [[Cascalog functions|https://github.com/sritchie/midje-cascalog]]


## Reference
* [[Lein midje]]: Details beyond those given in [[Command Line tools]].
* [[Command line tools]]: Checking facts from the command line: `lein midje` or `lein test`
* Checkers
    * [[Checkers for collections and strings]]: Containment checking that allows gaps, arbitrary ordering, nested checkers, etc.
       * [[A note on checkers and deeply nested collections.|Nested checkers]]
    * [[Compound checkers]]: Checkers that combine other checkers.
* [[Metadata]]: Add information to facts
* Working in the repl
    * [[Repl tools]]
    * [[The compendium]]: Working with loaded facts
    * [[Autotesting|Autotest]]: Tracking file changes and reloading facts. 
* [[Midje jargon defined]]

## About the project
* [[Why is it called "Midje"?|Why Midje]]
* [[Syntax errors that will not be fixed]]

## Tips and tidbits
* [[Caching]]: Checking memoization and caching.



Old stuff: * [[How Midje looks at the world]]
