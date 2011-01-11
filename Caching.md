Suppose that you want to check whether a function is properly memoized, such that it doesn't execute the second time it's called. As of 1.0, you have to use the `expect` and [[not-called]] forms that are part of [[semi-sweet mode|https://github.com/marick/Midje/wiki/Semi-sweet-mode]]. Here's one way:

```clojure
      (unfinished called-function)
      
      (def myfun (memoize (fn [n] (+ 500 (called-function n)))))
      
      (fact "First use causes calculation"
        (myfun 3) => 503
        (provided (called-function 3) => 3))
      
      (fact "Second use uses cache"
        (expect (myfun 3) => 503
                (not-called +)
                (not-called called-function)))

```

This is annoyingly indirect: you're checking that the function is not being called by checking that it in turn doesn't call what it otherwise would. If you're willing to use two names for the function and an atypical memoization, you could instead do this:


```clojure
     (defn myfun-uncached [n] (+ 300 n))
     (def myfun (memoize #'myfun-uncached))  ; <= important
     
     (fact "First use causes calculation"
       (myfun 3) => 503
       (provided (myfun-uncached 3) => 503))
     
     (fact "Second use uses cache"
       (expect (myfun 3) => 503
               (not-called myfun-uncached)))
```

The line marked `important` highlights that you need to memoize the *var* you call through, not the functional value itself. If you just wrote `(memoize myfun-uncached)`, Midje wouldn't be able to intercept the call.