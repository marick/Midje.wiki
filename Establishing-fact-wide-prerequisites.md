It's often the case that you have prerequisites that you want to apply to many predictions. As a simple example, consider this:


```clojure
(fact
  (function-under-test 1 1) => 3
  (provided
    (x-handler 1) => 1                ;; same topic
    (y-handler 1) => 2)               ;; duplicate

  (function-under-test 8 1) => 1
  (provided
    (x-handler 8) => -1               ;; same topic
    (y-handler 1) => 2))              ;; duplicate
```

Look first at the lines marked "duplicate". They're identical. As such, they distract from what's special about each prediction. So let's "extract" them so that they apply to all predictions in the fact:

```clojure
(fact
  (prerequisite (y-handler 1) => 2)     ;; <<== new

  (function-under-test 1 1) => 3
  (provided
    (x-handler 1) => 1)
    
  (function-under-test 8 1) => 1
  (provided
    (x-handler 8) => -1))
```

That helps make it clear that all the predictions in this fact depend on a particular property of `y-handler`.

There's something more that can be done. This fact is about how `function-under-test` depends on both `x-handler` and `y-handler`. As such, it might be helpful to group the different `y-handler` prerequisites together so that, when we code `y-handler`, its properties (and their regularities) are presented to us as a checklist we have to implement. That could look like this:

```clojure
(fact
  (prerequisites (y-handler 1) => 2
                 (x-handler 1) => 1     ;; <<== new
                 (x-handler 8) => -1)   ;; <<== new

  (function-under-test 1 1) => 3
  (function-under-test 8 1) => 1)
```

(Note that you can use either `prerequisite` or `prerequisites`. We at [MidjeCo|http://exampler.com/contact.html] are very respectful of [grammatical number](http://en.wikipedia.org/wiki/Grammatical_number). 

## Details

Precedence in the `prerequisites` list. Overriding. The bug that overrides don't always work right.