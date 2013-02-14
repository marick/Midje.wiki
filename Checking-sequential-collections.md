The checkers relevant to sequential collections are `just`, `contains`, `has-prefix`, `has-suffix`, `has` and `n-of`.  They apply to strings, too, but the details are more helpfully explained [[separately|checking strings]].

A sequential collection on the right-hand side of a prediction is checked using equality. As is typical for Clojure, that means that lists and vectors and lazy sequences can all be equal to one another:

```clojure
(fact 
  '(1 2 3) => [1 2 3]
  [1 '(2) 3] => '(1 [2] 3)
  (map inc (range 0 3)) => [1 2 3])
```

### just - the actual and expected results must have the same number of elements.

If you want a comparison that uses [[extended equality]] instead of equality, you can use `just`:

```clojure
(fact
  [1 2 3] => (just [odd? even? odd?])
  ["a" "aa" "aaa"] (just [#"a+" #"a+" #"a+"]))
```

As a side note, the second prediction can be more economically written like this:

```clojure
(fact
  ["a" "aa" "aaa"] => (three-of #"a+"))
```

`three-of` (more generally, `n-of`, is covered below.)

Since `just` always takes a collection, wrapping the expected collection in brackets or quoted parentheses is redundant. So they can be omitted.

```clojure
(fact "when `just` takes no options, you can omit brackets"
  [1 2 3] => (just odd? even? odd?))
```

Whether you do that is very much a matter of taste.

It's sometimes the case that you care about the *contents* of the sequence, but not the *order*. You could use sets to represent that:

```clojure
(fact
  (set [1 2 3]) => #{1 2 3})
```

... but that obscures the type of the actual value (when the source is a function call rather than a literal array). It's clearer to write this:

```clojure
(fact "you can specify that order is irrelevant"
  [1 2 3] => (just [1 2 3] :in-any-order))
```

(Note: you can leave out the brackets in this case as well, but that looks creepy to me.)

Unfortunately, extended equality in `just` is not recursive. The following will fail:

```clojure
(fact
  [[[1]]] => (just [[[odd?]]]))
```
If you want extended equality to apply to embedded structures, you have to use `just` (or other checkers) at each level:

```clojure
(fact "you have to do this"
  [[[1]]] => (just (just (just odd?))))
```

At some point, I hope to see checkers tailored to make terse expected results for tree structures, but they don't exist yet.

### contains - the actual result may have extra elements

`contains` searches for a matching subsequence of the actual results:

```clojure
(fact "contains requires only a subset to match"
  [1 2 3] => (contains even? odd?))
```




