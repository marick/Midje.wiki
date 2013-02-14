You can use `just` to apply Midje's notion of [[extended equality]] to an entire set:

```clojure
(fact "`just` provides extended equality to set equality"
  #{3 8 1} => (just odd? 3 even?))
```


