0.7 release:

To prevent Midje `fact`s and `expect`s from being compiled into your code, set `midje.semi-sweet/*include-midje-checks*` to `false`. 

Midje also obeys clojure.test's `*load-tests*`. 