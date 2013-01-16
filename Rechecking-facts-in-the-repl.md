## check-matching

*Note: `check-matching` provides the most general-purpose way to match metadata. In response to real use, I'll add other, special-case, check-matching functions.*

`check-matching` takes a function argument. Each stashed fact's metadata is passed to the function. If the function returns a value that counts as true, the fact is checked. Here are examples:

```clojure

;; Check all integration facts 
(check-matching-facts :integration)

;; Check all facts named "simple-fact"
(check-matching-facts #(-> % :midje/name (= "simple-fact")))

;; Note that the above would match this fact, named with a symbol:

(fact simple-fact ...)
```

## Loading facts

**(load-facts)**     
This loads all the facts in all the namespaces in the project's `test` directory.

**(load-facts "fast-tests/dir1" "slow-tests")**     
Load all the Clojure source below "fast-tests/dir1" and "slow-tests". The source is loaded with `require`, so the files must be in the classpath and follow the usual Clojure naming convention for namespaces.
Even though `require` is used in the end, the arguments are partial filesystem pathnames, not namespace names. That is, `(load-facts "midje.ideas")` is incorrect. 

**(load-facts ... :prefix "slow-tests.circular")**     
Loads only files whose namespace names begin with a given string. Note that the argument *does* use namespace dot notation, not filesystem pathname notation.

Note: `load-facts` will reload namespaces if they've previously been `required`. However, it will *not* reload namespaces those first-order namespaces depend on. (It uses `:reload`, not `:reload-all`.) When there's more than one namespace to be loaded, I see no way to load shared dependencies only once. Reloading what is most likely the whole codebase for each fact namespace is not acceptable.

## Other functions

**last-fact-checked**    
Return the last fact checked. A fact is stored as a function with metadata.

**source-of-last-fact-checked**    
The same as (:midje/source (last-fact-checked))

**fetch-matching-facts**    
Just like `check-matching-facts`, except that the facts are returned rather than checked.








When Midje can tell that a fact is being redefined (see below), the old version is replaced with the new one. Otherwise, the old version stays around, and `check-facts` will check it. When that's undesirable, you can use `forget-facts` to forget all the facts from the current namespace. It's useful to put `forget-facts` just after a namespace's `ns` expression. You can also give one or more namespaces (or symbols) to forget facts in other namespaces. The keyword `:all` causes all facts in all namespaces to be forgotten.
