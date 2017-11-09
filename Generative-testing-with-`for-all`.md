Generative testing is a very useful and quick way to test code behavior. 

[`clojure.test.check`](https://github.com/clojure/test.check) provides great generative testing tools that can be used with Midje:

```clojure
(require
  '[clojure.test.check :as tc]
  '[clojure.test.check.properties :as prop]
  '[clojure.test.check.generators :as gen])
(use 'midje.repl)

(tc/quick-check
  10
  (prop/for-all*
    [gen/s-pos-int gen/int]
    (fn [positive-num int]
      (fact (+ positive-num int) => pos?))))
```

This unfortunately requires importing several namespaces, making specific api calls, and doesn't show failure messages for shrunken data.

So to make it easier to write generative tests in Midje, the `for-all` was included as of `1.9.0-alpha11`:

```clojure
(require  '[clojure.test.check.generators :as gen])
(use 'midje.repl)
```

```clojure
(for-all
  [positive-num gen/s-pos-int
   int          gen/int]
  (fact (+ positive-num int) => pos?))
```
```
FAIL at (example.clj:4)
Actual result did not agree with the checking function.
Actual result:
0
Checking function: pos?

quick-check seed:
1510234310986

quick-check shrunken failing values:
{int -1 positive-num 1}
```