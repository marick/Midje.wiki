_This is an experimental feature in Midje 1.3-alpha1 and after._

##Short version

[[Metaconstants]] can be assigned values that are accessed in the normal way for a map or record:

```clojure
(fact 
  (:a ..m..) => 1
  (provided ..m.. =contains=> {:a 1}))
```

You can also use these *data prerequisites* with [[against-background|background prerequisites]]:

```clojure
(fact "`keys`, `values`, and `contains?` work on metaconstants"
  (against-background ..m.. =contains=> {:a 3, :b 4})
  (keys ..m..) => [:a :b]
  (vals ..m..) => [3 4]
  (contains? ..m.. :a) => truthy
  (contains? ..m.. :c) => falsey)
```

##The longer version

_Later_

##Details

Metaconstants do not behave entirely the same as either maps or records. You need to know how when writing a function that uses their values, a function like `fullname`, described by this fact:

```clojure
(fact
  (fullname ...person...) => "Brian Marick"
  (provided
    ...person... =contains=> {:given "Brian", :family "Marick"}))
```

* When metaconstants print (via `str` or `pr-str`), they print as their name, something like `...thing...`.

* Equality works, but... metaconstant values are supposed to be _partial_ descriptions of the real structure. That's why the arrow you use to create them is called `=contains=>`. It seems dubious to use equality of partial structures when, in production, the comparison will be between full structures.

* Equality on metaconstants has been defined so that a data-full metaconstant can be compared to a symbol and compare equal if the names are the same. That frees you from most worries about quoting:

```clojure
(fact
   (f ...thing...) => '(1 2 ...thing...)
   (provided
      ...thing... =contains=> {:a 1, :b 2}))
```

* `assoc` and `merge` work, but they produce maps as their output, rather than a new instance of the metaconstant with the same name. (It seems creepy for one name to refer to different values.)

* `keys`, `values`, `contains?`, `map`, and `reduce` all work in the normal way.