Then use `midje.sweet` in your namespace:

```clojure
(defn migrate [& args]
  (let [[source given-keys destination] ( (juxt first #(drop 1 (drop-last %)) last) args)
        keys-to-move (remove (set (keys destination)) given-keys)]
    [(apply dissoc source keys-to-move)
     (merge destination (select-keys source keys-to-move))]))
```


```clojure 
(facts migration
  (fact "migration produces two maps with keys (and values) from one moved to the other"
    (migrate {:a 1} :a {}) => [{} {:a 1}])
  (fact "duplicates are not migrated"
    (migrate {:a "not moved"} :a {:a "retained"}) => [{:a "not moved"} {:a "retained"}]))
```


