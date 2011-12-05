h3. Core features 

* [[Facts and prerequisites|facts]]: How you describe claims about your code.
* [[Extended equality]]: `=` extended for regular expressions, functions, etc.
* [[Checkers]]: Prepackaged functions that perform common checks.

h3. Other features

* More about facts
    ** [[Negating arrows]]: A convenient way to describe what's *not* true. 
    ** [[Future facts]]: "Commenting out" facts in a way that prevents you from forgetting about them.
    ** [[Tabular facts]]: Shorthand for checking multiple sets of values
    ** [[Macros]]: Checking macroexpansions.
* More about checkers
    ** [[Checkers for collections and strings]]: Containment checking that allows gaps, arbitrary ordering, nested checkers, etc.
    ** [[Chatty checkers]]: Checkers that explain more about a failure.
    ** [[Checkers within prerequisites]] They're treated slightly differently than the normal case.
* [[Metaconstants]]: A notation that avoids confusion between what's essential about data and what's accidental.
    ** [[Metaconstants as partial packets of values|data prerequisites]]
* More about prerequisites
    ** [[Folded prerequisites]]: Allowing [[prerequisites|facts]] like `(f (g 1)) => 2`.
    ** [[Background prerequisites]]: [[Prerequisites|facts]] that apply to more than one fact.
    ** [[Partial prerequisites]]: Undescribed function calls can go to the real function.
    ** [[Using stateful functions as prerequisites]]
    ** [[Specifying call counts]]: Saying the function-under-test calls another function N times.
    ** [[Checkers within prerequisites]]: They're treated slightly differently than the normal case.
    ** [[Prerequisites and protocols]]: Extra work is required to override protocol functions in facts.
* [[Setup, teardown, and state]]: Executing code before, after, and around multiple facts or individual checks.
* [[Production mode]]: Preventing Midje code from being compiled into production code.

h3. Integration and migration
* [[Migrating from clojure.test]]
* [[lein test]]: It works with Midje.
* [[lein midje]]: It works better.
* [[cake midje|cake-midje]]: There's a [[Cake|https://github.com/ninjudd/cake#readme]] task for Midje.
* [[Colorizing]]: Highlight failing and future facts.
* [[Midje-mode]]: Emacs mode for using Midje with a REPL.
* [[clojure-jump-to-file]]: Jump to a line of Clojure code from any Emacs buffer (usually a shell buffer).

* [[Cascalog functions|https://github.com/sritchie/midje-cascalog]]

h3. Videos
* [[An introduction to Midje for clojure.test users|http://www.youtube.com/watch?v=a7YtkcIiLGI]]
* An [[example|http://www.vimeo.com/19404746]] showing [[top-down testing]] using [[metaconstants]] ([[alternate download|https://github.com/marick/Midje-videos/raw/master/robozzle.mov]])
* [[An Emacs minor mode for Midje|http://www.youtube.com/watch?v=HK2HG9U3anA]]
* [[Emacs code to jump to a particular location in a Clojure file|http://www.youtube.com/watch?v=EA7zjWNoB0I]]

h3. Project
* [[Roadmap]]
* [[Help wanted]]
* [[Error message improvements]]
* [[Why is it called "Midje"?|Why Midje]]

h3. Tips
* [[Caching]]: Checking memoization and caching.
* [[Top-down testing]]: "Programming by wishful thinking"
* [[More than one check per checker|Compound Checkers]]
* [[Line numbers in helper functions]]

h3. Future features
* [[Recursive functions, multiple arglists, and multimethods]]
* [[Testing inner functions]]

h3. Variants
* [[midje.semi-sweet|Semi-sweet-mode]]: Less syntactic sugar.
* [[midje.unprocessed]]: No syntactic sugar.

