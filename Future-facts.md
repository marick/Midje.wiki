## Motivation and syntax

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

## Trivia

You can use these synonyms for `future-fact`: `pending-fact`, `[[incipient-fact|http://amzn.to/2yOqqx]]`, and (at the insistence of 
[[Wilkes Joiner|http://twitter.com/wilkesj]]), `antiterminologicaldisintactitudinarian-fact`. You can also use the plural form of any of these.

There are times when the line number of a future-fact can't be found even though that of a plain fact could be. In those cases, the line number will be printed like this:

      WORK TO DO: (t_setup_teardown.clj:0 (no line info))

The 0 allows [[clojure-jump-to-file|Clojure jump to file]] to get you to the file, if not the correct line.
