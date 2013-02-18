Here is an example of using a prerequisite in the development of a function that combines the `:test-paths` and `:source-paths` keys in a Leiningen project file. We'll pretend there's already a function called `read-project-file`:

```clojure
(unfinished read-project-file)
```

```unfinished``` is similar to Clojure's `declare` in that it can take multiple arguments and define a var for each one of them. Unlike `declare`, it binds the var to a function that blows up if called:

```clojure
user=> (read-project-file)
Error #'read-project-file has no implementation, but it was called like this:
(read-project-file )  midje.util.exceptions/user-error (exceptions.clj:13)
```

Such an error alerts you that the function under test uses the prerequisite but your fact doesn't mention it.

Let's begin with an empty `fetch-project-paths` and write a fact:

```clojure
(defn fetch-project-paths []
  )

(fact "test and source paths are returned, tests first"
  (fetch-project-paths) => ["test1" "test2" "source1"]
  (provided
     (read-project-file) => {:test-paths ["test1" "test2"]
                             :source-paths ["source1"]}))
```

Note the somewhat peculiar syntax. The `provided` form *follows* the prediction; it isn't enclosed in it. A `provided` form can contain several prerequisites. Each of them describes a function call with arguments. When that function is called with matching arguments, it is made to return the right-hand side of the arrow.

Checking this fact will fail because it predicted a triplet but the actual value was `nil`:

```clojure
FAIL "test and source paths are returned, tests first" at (prerequisites__prediction_specific.clj:15)
    Expected: ["test1" "test2" "source1"]
      Actual: nil
false
```

However, it also fails because the prerequisite function was never called:

```clojure
FAIL at (prerequisites__prediction_specific.clj:17)
These calls were not made the right number of times:
    (read-project-file) [expected at least once, actually never called]
```

We've made two predictions, neither one of which came true:
* `fetch-project-paths` will return a certain value.
* In doing so, it will call `read-project-file` in a certain way.

We can now implement `fetch-project-paths`. Just for fun, we'll do it in a silly way:

```clojure
(defn fetch-project-paths []
    (flatten ((juxt :test-paths :source-paths) (read-project-file))))
```

We're not done with the implementation, though. What if the project file doesn't exist? In that case, we want `fetch-project-paths` to return `["test"]`. It might be better to do that in a separate fact, but I'm going to tack it on to the existing one to show how predictions with prerequisites stack up in a fact:

```clojure
(fact "fetch-project-paths"
  (fetch-project-paths) => ["test1" "test2" "source1"]
  (provided
     (read-project-file) => {:test-paths ["test1" "test2"]
                             :source-paths ["source1"]})

  (fetch-project-paths) => ["test"]
  (provided
    (read-project-file) =throws=> (Error. "boom!")))
```

Notice that I've defined something new about the not-yet-implemented `read-project-file`: its behavior when no file exists. Throwing an Error may not be the best choice, but it lets me show the `=throws=>` arrow. See below for more about prerequisite arrows.

When this fact is checked, the result is this:

```clojure
FAIL "fetch-project-paths" at (prerequisites__prediction_specific.clj:20)
    Expected: ["test"]
      Actual: java.lang.Error: boom!
              as_documentation...(prerequisites__prediction_specific.clj:14)
```clojure

Now we can fix the code:

```clojure
(defn fetch-project-paths []
  (try
    (flatten ((juxt :test-paths :source-paths) (read-project-file)))
  (catch Error ex
    ["test"])))
```

The fact will now check out. And here's a prettier version of the test:

```clojure
(facts "about fetch-project-paths"
  (fact "returns the project file's test and source paths, in that order"
    (fetch-project-paths) => ["test1" "test2" "source1"]
    (provided
      (read-project-file) => {:test-paths ["test1" "test2"]
                              :source-paths ["source1"]}))
  (fact "returns [\"test\"] if there is no project file."
    (fetch-project-paths) => ["test"]
    (provided
      (read-project-file) =throws=> (Error. "boom!"))))
```

## Metaconstants

Generally, I don't like constants like `"test1"` and the like in my facts. In the fact above, they're harmless, but sometimes when you read them, you wonder: "Is this just a randomly-chosen value, or is there something special about it? something that matters to what the function under test does?" 

To avoid such questions, Midje has *metaconstants*. A metaconstant explicitly has no properties except identity and whatever properties you give to it in a prerequisite. Here's an alternative to the first of the two facts above:

```clojure
(fact "fetch-project-paths returns the project file's test and source paths, in that order"
  (fetch-project-paths) => [..test1.. ..test2.. ..source..]
  (provided
    (read-project-file) => {:test-paths [..test1.. ..test2..]
                            :source-paths [..source..]}))
```

This leaves no doubt that the actual names have nothing to do with `fetch-project-paths`: all that can matter is the contents of two vectors.

