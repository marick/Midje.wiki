Using a map on the right-hand side of a prediction means you care about contents, not type:

```clojure
(defrecord R [x y])

(fact "using a map implies that you care about contents, not type"
    (R. 1 2) => {:x 1, :y 2}
    ;; same comparision logic as a map comparison:
    {:x 1, :y 2} => {:x 1, :y 2})
```

When testing code that generates records, you may require that the result be one of those records, not, say, some random map:

```clojure
(fact "using a record implies that you care about both contents and type"
  {:x 1, :y 1} =not=> (R. 1 2)
  (NotR. 1 2)  =not=> (R. 1 2)
  (R. 1 2)     =>     (R. 1 2)))
```







  (fact "using a record implies that you care about both contents and type"
    {:x 1, :y 1} =not=> (R. 1 2)
    (NotR. 1 2)  =not=> (R. 1 2)
    (R. 1 2)     =>     (R. 1 2)))


