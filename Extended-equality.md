Midje checks the right-hand side of a `=>` using *extended equality*. That adds some special cases onto Clojure's `=`:

* When the right-hand-side is a function, it's applied to the actual result:
```clojure
         1 => even?
```
  See [[Checkers]] for a prepackaged set of useful functions.

* When the left-hand-side is a string and the right-hand-side is a regular expression, the behavior is that of `re-find`:
```clojure
         "the entire string need not match" => #"ne*d"
```
   If you want the entire string to match, you can either write the regular expression with `^` and `$`, or you can use one of the prepackaged [[collection checkers|Checkers-for-collections-and-strings]]:
```clojure
         "the entire string need not match" => (just #"ne*d")  ; fails
```
* "Classic" maps can be compared to records. Using a record on the right-hand side means you want the left-hand side's value to have the same type as well as the same key-value pairs. Using a map means you care only about key-value pairs. Examples:
```clojure
        (defrecord AB [a b])
        (fact (AB. 1 2) => (AB. 1 2))     ; true
        (fact {:a 1, :b 2} => (AB. 1 2))  ; false, as with normal Clojure equality
        (fact (AB. 1 2) => {:a 1, :b 2})  ; true: all that matters is keys and values.
```
* Unlike with Clojure's `=`, two regular expressions formed from `=` strings are counted as equal. 

* If a comparison would normally blow up, it returns false:
```clojure
        "five" => odd? ; false instead of a java.lang.ClassCastException
```
It's common for checkers to apply extended equality recursively. Here, for example, is how you say that a list of numbers must be exactly two even numbers followed by two odd:
```clojure
        [2 4 1 3] => (just [even? even? odd? odd?])
```
If you want to use extended equality in your own checkers, include this in your namespace declaration:
```clojure
        (:use [midje.util.checkers [extended-=]])
```