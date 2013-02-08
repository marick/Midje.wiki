To do the equivalent in Midje, you need to add Midje to your `project.clj` file:

```clojure
  :dependencies ...             ;; typically, :dev dependencies
                [midje "1.5.0"]
                ... 
```

Then use `midje.sweet` in your namespace:

```clojure
  (:use clojure.test
        midje.sweet       ;; <<<<  
        migration.core))
```

Then you can write Midje code that looks structurally very like the `clojure.test` tests, except for different jargon:

```clojure 
(facts migration
  (fact "migration produces two maps with keys (and values) from one moved to the other"
    (migrate {:a 1} :a {}) => [{} {:a 1}])
  (fact "duplicates are not migrated"
    (migrate {:a "not moved"} :a {:a "retained"}) => [{:a "not moved"} {:a "retained"}]))
```

The most obvious difference is that the `is` expressions have been replaced by ones modeled after the way everyone writes examples in documentation: source on the left, some sort of delimiter (like an arrow or newline or comment symbol or repl prompt) to separate the source from the result, and then the result. Flip open a book on Clojure, and I expect you'll see examples like that. The delimiters make them easier to read, and they follow the conventions readers of left-to-right languages expect (particularly that time flows from left to right and top to bottom). 

A lot of the structure you see above is optional. For example, here's a minimalist version:

```clojure
(fact
  (migrate {:a 1} :a {}) => [{} {:a 1}]
  (migrate {:a "not moved"} :a {:a "retained"}) => [{:a "not moved"} {:a "retained"}])
```

