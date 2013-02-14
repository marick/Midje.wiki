The checkers relevant to sequential collections are `just`, `contains`, `has-prefix`, `has-suffix`, `has` and `n-of`.  They apply to strings, too, but the details are more helpfully explained [[separately|checking strings]].

A sequential collection on the right-hand side of a prediction is checked using equality. As is typical for Clojure, that means that lists and vectors and lazy sequences can all be equal to one another:

```clojure
(fact 
  '(1 2 3) => [1 2 3]
  [1 '(2) 3] => '(1 [2] 3)
  (map inc (range 0 3)) => [1 2 3])
```

## `just` - the actual and expected results must have the same number of elements.

If you want a comparison that uses [[extended equality]] instead of equality, you can use `just`:

```clojure
(fact
  [1 2 3] => (just [odd? even? odd?])
  ["a" "aa" "aaa"] (just [#"a+" #"a+" #"a+"]))
```

As a side note, the second prediction can be more economically written like this:

```clojure
(fact ["a" "aa" "aaa"] => (three-of #"a+"))
```

`three-of` (more generally, `n-of`, is covered below.)

Since `just` always takes a collection, wrapping the expected collection in brackets or quoted parentheses is redundant. So they can be omitted.

```clojure
(fact "when `just` takes no options, you can omit brackets"
  [1 2 3] => (just odd? even? odd?))
```

Whether you do that is very much a matter of taste.

`just` isn't as convenient for trees as it is for flat lists because extended equality in `just` is not recursive. The following will fail:

```clojure
(fact [[[1]]] => (just [[[odd?]]]))
```
If you want extended equality to apply to embedded structures, you have to use `just` (or other checkers) at each level:

```clojure
(fact "you have to do this"
  [[[1]]] => (just (just (just odd?))))
```

At some point, I hope to see checkers tailored to make terse expected results for tree structures, but they don't exist yet.

### order and gaps

It's sometimes the case that you care about the *contents* of the sequence, but not the *order*. You can do that by using a set in `just`:

```clojure
(fact [2 1 3] => (just #{1 2 3}))
```
... but it's perhaps better to be explicit with the `:in-any-order` flag:

```clojure
(fact "you can specify that order is irrelevant"
  [2 1 3] => (just [1 2 3] :in-any-order))
```

(Note: you can leave out the brackets in this case as well, but that looks creepy to me.)


## `contains` - the actual result may have extra elements

`contains` searches for a matching subsequence of the actual results:

```clojure
(fact "contains requires only a subset to match"
  [1 2 3] => (contains even? odd?))
```

(Note that `contains`, like `just`, allows you to omit brackets.)

`contains` searches for a *contiguous* sequence of matches. That is, the following will fail:

```clojure
(fact [1 2 3] => (contains odd? odd?))
```

If you want to relax that requirement, use `:gaps-ok`:

```clojure
(fact [1 2 3] => (contains [odd? odd?] :gaps-ok))
```

`contains`, like `just`, supports `:in-any-order`. Here's an example that uses both it and `:gaps-ok`. 

```clojure
(fact [5 1 4 2] => (contains [1 2 5] :gaps-ok :in-any-order))
```

You can also use a set if you want to be more terse:

```clojure
(fact [5 1 4 2] => (contains #{1 2 5} :gaps-ok))
```

Note: the algorithm used for this complicated case is inefficient and also won't work on longer sequences. I keep hoping someone will replace it.

## `has-prefix` and `has-suffix` for anchored subsequences

Whereas `contains` finds matches anywhere within the sequence, `has-prefix` forces the match to be at the beginning:

```clojure
(fact "has-prefix is anchored to the left"
    [1 2 3] =not=> (has-prefix [2 3])     ; it's not a prefix
    [1 2 3] =>     (has-prefix [1 2])     
    [1 2 3] =not=> (has-prefix [2 1])     ; order matters
    [1 2 3] =>     (has-prefix [2 1] :in-any-order)
    [1 2 3] =>     (has-prefix #{2 1}))
```

`has-suffix` is like `has-prefix`, except the match has to be at the very end.

## `has` applies extended equality to all sequence elements


### has

You can apply Clojure's quantification functions (`every?`, `some`, and so on) to all the values of sequence:

```clojure
(fact 
  [2 3 4] =>     (has some odd?)
  [2 4 6] =not=> (has some odd?))
```

`has` is a bit silly (for sequences), in that you can do the same with `partial`:

```clojure
(fact 
  [2 3 4] =>     (partial some odd?)
  [2 4 6] =not=> (partial some odd?))
```

... but perhaps the intent is more instantly obvious.