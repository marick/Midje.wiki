For a tutorial introduction to, and examples of, many concepts, see the [[tutorial|a tutorial introduction]] and [[clojure.test tutorial|a tutorial introduction for clojure.test users]]. 


* **Autotest**: rechecking as source or test code changes
    * [[Use|autotest]] (from both lein-midje and the compendium)
* **Checkables**: a machine-checkable claim
    * The [[main description|Facts v2]] 
    * Use of [[extended equality]]
    * The different [[checkable arrows]]
    * [[About private functions|private functions]]
* **Checkers**: Functions used on the right-hand side of a checkable
    * [[Simple checkers|Checkers]]
    * [[Checking sequential collections]]
    * [[Checking maps and records]]
    * [[Collection checkers and strings]] (extended equality is usually more useful)
    * [[Checking sets]]
    * [[Combining checkers]] to create new ones
    * Making checkers [[provide more information|chatty checkers]] about failures
    * Defining checkers to work with [[prerequisite arguments|defining checkers for use in prerequisites]] the way Midje's built-in checkers do.
* **Compendium**: Where facts are stored in a running image
    * [[Description and tools|the compendium]]
    * [[Production mode]]: preventing Midje forms in production code from being compiled
* **Configuration**
    * [[Specifying a configuration file with lein-midje|configuration files]]
    * [[Adjusting the configuration in the repl|configuration files]]
    * [[Configuration options|configuration files]]
* **Emacs**
    * [[Midje mode]]
    * [[clojure-jump-to-file]]
* **Extended equality**: special treatment of the right-hand-side of a *checkable* arrow
    * [[Rules|Extended equality]]
    * [[Use with contents of sequential collections|Checking sequential collections]] and [[with maps|Checking maps and records]] and [[with sets|Checking sets]]
    * [[Using it directly|extended-equality]] rather than via a checkable's arrow
* **Facts**: a grouping of *checkables*
    * The [[main description|Facts V2]], including tabular facts and future facts
    * Examples of [[nesting and lexical scope|Facts V2]]
    * A [[formal-ish description of syntax|syntax and a little semantics]]
    * How facts are [[handled at runtime|the compendium]]
    * Preventing facts from being [[checked at load time|configuration files]]
    * [[Fact groups|metadata]] allow top-level facts to share *metadata*.
* **Future facts**: facts that act as "todo" notes
    * [[Example|Facts V2]]
    * [[:visible-future configuration option|configuration files]]
* **Leiningen**
    * How Midje works with [[lein test|a tutorial introduction for clojure.test users]]
    * [[Lein-midje basics]]
    * Lein-midje and [[filtering facts|using metadata to filter facts]]
* **Metaconstants**: Constant data with no properties except those explicitly given
    * [[Motivation|the idea behind top-down development]]
    * [[Syntax and semantics|syntax and a little semantics]]
    * [[Tolerance to typos|syntax and a little semantics]]
    * [[As containers of key/value pairs|data prerequisites]]
* **Metadata** (on facts)
    * [[Syntax|metadata]]
    * [[Automatically defined metadata|metadata]]
    * [[Filtering facts|using metadata to filter facts]]
    * [[Repl functions to fetch fact metadata|The Compendium]]
    * [[Fact groups|metadata]] allow top-level facts to share metadata.
* **Output**
    * Verbosity [[print levels]]
    * [[Colorizing]]
    * [[Customizing reporting]]
    * Including the [[namespace in failure output|configuration files]]
    * Suppressing [[deprecation warnings|configuration files]]
    * Suppressing [[future facts]]
* **Prerequisites**: how facts can describe relationships between functions
    * [[Motivation|the idea behind top-down development]]
    * [[Extended discussion, with examples|Describing one checkable's prerequisites]]. The discussion encompasses:
        * the role of [[metaconstants]]
        * how prerequisites use a slight variant of [[extended equality]]
        * specifying how often a prerequisite will be called
        * how to claim that a function will never be called
        * how nested calls to functions are handled
        * argument arity
    * [[Syntax|syntax and a little semantics]]
    * [[Prerequisites that apply to a fact and all subfacts|establishing fact-wide prerequisites]], rather than just one checkable
    * [[Variant prerequisite arrows]]
    * [[Prerequisites that fall through to the real function|partial prerequisites]]
    * [[Prerequisites and protocols]]
    * [[Using private functions in prerequisites]]
* **Records**
    * [[Applying extended equality|Checking maps and records]] to tests of their values
    * [[Use maps on the right-hand side of checkables|extended equality]] if you care about content, not type
    * [[Prerequisites and protocols]]
* **Regular expressions**
    * Treatment in [[extended equality]]
    * Treatment in the [[`has` checker|checking sequential collections]]`
    * Treatment in [[`every-checker` and `some-checker|combining checkers]]`
* **Repl tools**
    * [[Introduction|repl tools]]
    * [[Features common to the tools|the compendium]]
        * Focusing on a "working set" of facts
        * Changing output verbosity
        * Fetching fact metadata
        * Redefining facts such that old versions are replaced
    * [[Autotest]]
    * [[Filtering facts|using metadata to filter facts]]
* **State**: setup and teardown
    * [[The simple form|setup and teardown]]
    * [[The baroque form|deprecated setup and teardown]]
* **Tabular Facts**
    * [[Main description|tabular facts]]
    * Somewhat more [[formal explanation|syntax and a little semantics]]