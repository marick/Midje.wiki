## [[A tutorial introduction]]
## [[A tutorial introduction for clojure.test users]]
## The core
* [[Facts|Facts V2]]: Midje's equivalent of a test.
* [[Predictions]]: Midje's equivalent of an assertion.
* [[Checkers]]: Prepackaged functions that perform common checks.
    * [[Checking sequential collections]]
    * [[Checking maps and records]]
    * [[Checking sets]]
    * [[Combining checkers]]
* [[Repl tools]]: A quick introduction.
* [[Using Midje at the command line]]

## Bending Midje to your will
* [[Using metadata to filter facts]]
* [[Print levels]]: Control verbosity.
* [[Configuration files]]: Control everything.
* [[Colorizing]]: Highlight failing and future facts.
* [[Customizing reporting]]: Making Midje speak such that your continuous build server (for example) understands.
* [[Production mode]]: Preventing Midje code from being compiled into production code.

## Beyond the basics
* [[Setup and teardown]]
* [[Writing your own checkers]]: It's simple.
* [[Chatty checkers]]: Checkers that explain more about a failure.
* [[Testing private functions and their use|Private functions]]
* [[Mixing facts and source code]]

## Top-down development
* [[The idea|The idea behind top-down development]]
* [[A video introduction|http://www.vimeo.com/19404746]]
* [[Describing one prediction's prerequisites]]
    * [[Variant prerequisite arrows]]
* [[Establishing fact-wide prerequisites]]

## Integration
* [[Midje-mode]]: Emacs mode for using Midje with a REPL.
* [[clojure-jump-to-file]]: Jump to a line of Clojure code from any Emacs buffer (usually a shell buffer)
* [[Cascalog functions|https://github.com/sritchie/midje-cascalog]]


## Videos
* [[An introduction to Midje for clojure.test users|http://www.youtube.com/watch?v=a7YtkcIiLGI]]
* An [[example|http://www.vimeo.com/19404746]] showing [[top-down testing]] using [[metaconstants]] ([[alternate download|https://github.com/marick/Midje-videos/raw/master/robozzle.mov]])
* [[An Emacs minor mode for Midje|http://www.youtube.com/watch?v=HK2HG9U3anA]]
* [[Emacs code to jump to a particular location in a Clojure file|http://www.youtube.com/watch?v=EA7zjWNoB0I]]

## Miscellany
* [[Why is it called "Midje"?|Why Midje]]
* [[Syntax errors that will not be fixed]]
* [[Collection checkers and strings]]
* [[AOT-compiling metaconstants]]: It should usually work, but here's what to do if it doesn't.
* [[Caching]]: Checking memoization and caching.




## Reference
* [[Midje jargon defined]]
* [[Extended equality]]
* Fact syntax
    * [[Metadata syntax and semantics]]
* Prediction syntax
    * Prediction arrows
* Prerequisite syntax
    * Prerequisite arrows
    * [[Checkers within prerequisites]]: They're treated slightly differently than the normal case.
    * [[Prerequisites and protocols]]: Extra work is required to override protocol functions in facts.
* against-background
* Metaconstants
* [[Lein midje]] 


------------------------
------------------------




## Top-down development
* [[Top-down testing]]: "Programming by wishful thinking"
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


     * [[Negating arrows]]: A convenient way to describe what's *not* true. 
     * [[Future facts]]: "Commenting out" facts in a way that prevents you from forgetting about them.
     * [[Tabular facts]]: Shorthand for checking multiple sets of values
     * [[Macros]]: Checking macroexpansions.



## Reference
* [[Command line tools]]: Checking facts from the command line: `lein midje` or `lein test`
* Checkers
       * [[A note on checkers and deeply nested collections.|Nested checkers]]
* Working in the repl
    * [[Repl tools]]
    * [[The compendium]]: Working with loaded facts
    * [[Autotesting|Autotest]]: Tracking file changes and reloading facts. 

## About the project

## Tips and tidbits



Old stuff: * [[How Midje looks at the world]]