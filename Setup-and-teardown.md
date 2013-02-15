Testing code that works with mutable state often requires that you change that state before or after a fact or individual prediction. Midje's mechanism for doing that is too baroque, and it will be changed in the future. It's best if you use only features that will translate easily to the (likely) new mechanism. That will save you trouble when the current mechanism is deprecated. To that end, only such features are described here. If you want all the details, the [[old documentation|setup, teardown, and state]] is still available. 

Midje can execute code before facts, after facts, and around facts. 

## Before facts

We'll just use an atom to represent state:

```clojure
(def state (atom nil))
```

Here is an expression that sets the atom to 0 before every fact:

```clojure
(background (before :facts (reset! state 0)))
```

There was thought behind my choice of the word "background", but it was not good thought, so you might as well consider it an arbitrary token. `before` can take arguments other than `:facts`, but I recommend you not use them, and they're not documented here.

Where should that form appear? As either the first or last form in a fact:

```clojure
(fact "altering the state of an atom"
  (background (before :facts (reset! state 0)))

  (fact "use a function to update the current value"
    (swap! state inc)
    @state => 1)

  (fact "that function can take additional args"
    (swap! state - 33)
    @state => -33)

  (fact "swap returns the new value"
    (swap! state inc) => 1))
```


## After facts

## Around facts

## Ordering

## Against-background as a wrapper