If you want to make more than one check per [[checker|Checkers]], use one of the two *combining checkers*. The first, `every-checker`, passes only if all of its constituent checkers pass:

```clojure
(fact
  4 => (every-checker odd? (roughly 3)))
```

That fact will fail like this:

```
FAIL at (t_combining.clj:103)
Actual result did not agree with the checking function.
        Actual result: 4
    Checking function: (every-checker odd? (roughly 3))
    During checking, these intermediate values were seen:
       odd? => false
```

Notice that `every-checker` prints which of the checkers failed. `every-checker` stops checking after the first checker fails.

`every-checker` can also take regular expressions, which are treated as with [[extended equality]]:

```clojure
user=> (fact "aaab" => (every-checker #"a+b" #(= 4 (count %))))
true
```

The second function, `some-checker`, fails only if all of its constituent checkers fail. If any succeeds, `some-checker` stops checking and succeeds itself.

```clojure
(fact
  4 => (some-checker odd? (roughly 3)))
```