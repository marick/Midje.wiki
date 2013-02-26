For a tutorial introduction to, and examples of, many concepts, see the [[tutorial|a tutorial introduction]] and [[clojure.test tutorial|a tutorial introduction for clojure.test users]]. 


* **Autotest**: rechecking as source or test code changes.
    * [[Use|autotest]] (from both lein-midje and the compendium).
* **Checkables**: a machine-checkable claim.
    * The [[main description|Facts v2]]. 
    * Use of [[extended equality]].
    * The different [[checkable arrows]].
* **Checkers**: Prepackaged functions that perform common checks.
    * [[Simple checkers|Checkers]].
    * [[Checking sequential collections]].
    * [[Checking maps and records]].
    * [[Checking sets]].
    * [[Combining checkers]] to create new ones.
* **Compendium**: Where facts are stored in a running image.
    * [[Description and tools|the compendium]].
* **Extended equality**: special treatment of the right-hand-side of a *checkable* arrow.
    * [[Rules|Extended equality]].
    * [[Use with contents of sequential collections|Checking sequential collections]] and [[maps|Checking maps and records]] and [[sets|Checking sets]].
* **Facts**: a grouping of *checkables*. 
    * The [[main description|Facts V2]], including tabular facts and future facts.
    * Examples of [[nesting and lexical scope|Facts V2]].
    * A [[formal-ish description of syntax|syntax and a little semantics]]. 
    * How facts are [[handled at runtime|the compendium]].
* **Future facts**: facts that act as "todo" notes.
    * [[Example|Facts V2]].
* **Leiningen**
    * How Midje works with [[lein test|a tutorial introduction for clojure.test users]].
    * [[Lein-midje basics]]
    * Lein-midje and [[filtering facts|using metadata to filter facts]]
* **Metadata** (on facts)
    * [[Syntax|syntax and a little semantics]]
    * [[Filtering facts|using metadata to filter facts]]
* **Records**
    * [[Applying extended equality|Checking maps and records]] to tests of their values.
    * [[Use maps on the right-hand side of checkables|extended equality]] if you care about content, not type.
* **Regular expressions**
    * Treatment in [[extended equality]].
    * Treatment in the [[`has` checker|checking sequential collections]]`.
    * Treatment in [[`every-checker` and `some-checker|combining checkers]]`.
* **Repl tools**
    * [[Introduction|repl tools]]
    * [[Details|the compendium]]
    * [[Autotest]]
    * [[Filtering facts|using metadata to filter facts]]
* **Tabular Facts**
    * [[Explanation|Facts V2]] with an example
    * Somewhat more [[formal explanation|syntax and a little semantics]]