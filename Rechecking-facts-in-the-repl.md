## Facts

Every fact gets arbitrary metadata. It's described within the fact, near where the doc string is now. Here are examples:

```clojure
;; A doc string is the :midje/description *AND* :midje/name of the fact.
(fact "doc string" ...)

;; A symbol can also be used as a :midje/name. To allow all names to be 
;; searched with regular expressions, the symbol is converted to a string.
(fact cons ...)
;; If both doc strings and symbols are given, 
;; the symbol takes precedence.

;; A map can be given:
(fact {:group :core, :speed :slow} ...)

;; Isolated keywords are taken to be metadata keys whose value is true:
(fact :integration ...)
```

There should be some scoping mechanism that allows default metadata to be declared:

```clojure
(fact-group :integration
  (fact ...)
  (fact {:speed :slow} ...)
)
```

The fact's definition should be stored in its metadata.

Note: I'm thinking that the metadata will be taken as literal (auto-quoted). That is, this:

```clojure
(fact cons {:tokens [foo bar]} ...)
```

... rather than:

```clojure
(fact 'cons {:tokens '[foo bar]} ...)
```

That means you can't play cute games with binding symbols in a scope around the `fact`. That doesn't exactly seem like a problem to me.

## Stashing facts

When a fact is declared, it is turned into a zero-argument function and immediately applied.
It's also stored away in a global "registry". Facts can be looked up by:
* namespace
* name (exact and regexp match)
* any other metadata (such as "all integration tests")
* any predicate you care to apply.

We'll want to make the common lookups easy to type and remember.

Note: only named facts will be stashed. (Otherwise you couldn't know when a fact has been redefined and the old version should be removed.) 

*Could editors (e.g., emacs) give names (filename+guids?) to unnamed facts (or even named ones)? That would both allow all facts to be stashed and provide a convenient way to link a failing fact back to its source. (Allowing emacs `next-error` behavior, or the current midje-mode annotation of failing facts with the failure output.)*

## Checking facts based on history

Would it be useful to have a shorthand way to recheck the last fact checked? The last N facts checked? (Note that emacs midje-mode remembers the last fact checked in support of a "send a function redefinition to the repl and recheck it" keystroke.)

What about a way to check the last (or last N) facts *defined*?