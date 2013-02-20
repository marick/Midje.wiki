Suppose I have a feature I want to implement someday:

```clojure
     (fact "users can make functions that return before/after/around descriptions"
       (against-background (x-is-available-with-value-1))
       x => 1)
```

I don't want to see that test fail every time I run the test suite, and it might be weeks until I get around to implementing it. So instead of using `fact`, I use `future-fact`:

```clojure
     (future-fact "users can make functions that return before/after/around descriptions"
       (against-background (x-is-available-with-value-1))
       x => 1)
```

The body of `future-fact` is ignored. I don't want to forget the mini-feature, though, so I'd like some reminder printed when the file is checked:

      WORK TO DO: users can make functions that return before/after/around descriptions (t_setup_teardown.clj:83)

The string description after `future-fact` is not required. If it's not present, you just get a line number.

In a `fact` that does multiple checks, you can mark some of them as future:

```clojure
       (facts "about perl extensions to Clojure"
         (+ 1 1) => 2
         (+ 1 "1") =future=> "2")
```
