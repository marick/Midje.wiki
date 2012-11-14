*This feature is available as of Midje 1.5-alpha2.*

Facts are checked as they are read. They are also stored in the repl so that you can recheck them after you make changes. You can do the following without any setup:

* **load-facts**: Load all the namespaces in the `test` directory and check facts.

* **recheck-fact**: Again checks the last fact checked.

* **check-facts**: 
With no arguments, checks all the facts again. Can take one or more namespace arguments to restrict checking to those namespaces. You can use symbols that name namespaces instead of true namespaces.

* **forget-facts**: When Midje can tell that a fact is being redefined (see below), the old version is replaced with the new one. Otherwise, the old version stays around, and `check-facts` will check it. When that's undesirable, you can use `forget-facts` to forget all the facts from the current namespace. It's useful to put `forget-facts` just after a namespace's `ns` expression. You can also give one or more namespaces (or symbols) to forget facts in other namespaces. The keyword `:all` causes all facts in all namespaces to be forgotten.

Another function, **check-matching**, works on fact metadata, which is described next.

## Fact metadata

Every fact can be assigned arbitrary metadata, as described below. All facts also get some predefined metadata: 

**:midje/description**    
The fact's outermost doc-string, if given. It is the description that is printed when a fact fails.

**:midje/name**     
The name of the fact. If a symbol is given in the metadata position, the string name of that symbol becomes the `name`. Otherwise, if a doc string is given, it becomes the name. Otherwise, there is no name. (In that case, Midje can't tell when a fact is redefined.)

**:midje/file**, **:midje/line**, **midje/namespace**:     
These identify the source of the fact. The line number is that of the beginning of the fact. The namespace is the symbol name of the enclosing namespace, not the namespace itself.

**:midje/source**: The original source of the fact.

**:midje/true-name**: A symbol that's a unique identifier.

Here are examples of `:midje/description` and `:midje/name`:

```clojure
;; "doc string" is both the name and the description.
(fact "doc string" ...)

;; The string "cons" is the name. There is no description.
(fact cons ...)

;; The string "cons" is the name. "Cons tests" is the description.
(fact "Cons tests" cons 
  ...)
```

There are two ways to define metadata:

```clojure
;; A map can be given:
(fact "My favorite fact"
  {:group core, :speed slow} 
  ...)

;; Isolated keywords are taken to be metadata keys whose value is `true`:
(fact :integration ...)
```

Note that metadata is auto-quoted. In the first fact above, the metadata didn't need to be quoted. The same is true of symbols that name facts.

### Nesting

With the exception of the `:midje/description` (which is used to compose failure messages), metadata in nested facts is ignored. You cannot, for example, choose to run only one sub-fact of an outer fact.

You might want a number of tests that are all integration tests. You might not want to put `:integration` metadata on each one. You can avoid that in two ways. First, you could wrap all the facts in an outermost fact:

```clojure
(fact :integration
  (fact ...)
  (fact ...)
  ...)
```

That's a good solution if you only ever want to check all the integration facts together. It's not if you want to check individual facts. In such cases, use `fact-group`: 

```clojure
(fact-group :integration
  (fact ...)
  (fact {:speed :slow} ...)
)
```

The `fact-group` metadata is merged with the individual facts' metadata.

### Tabular facts

Tabular facts can take metadata. It can be placed either after the `tabular` token or the enclosed `fact` token. That is, the following two constructs mean the same thing:

```clojure
(tabular "arithmetic" :foundation
  (fact 
     (+ ?a ?b) => ?c)
     ?a     ?b    ?c
     1      2     3
     2      2     4)

(tabular 
  (fact "arithmetic" :foundation
     (+ ?a ?b) => ?c)
     ?a     ?b    ?c
     1      2     3
     2      2     4)
```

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